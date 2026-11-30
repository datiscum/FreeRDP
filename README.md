# FreeRDP: A Remote Desktop Protocol Implementation

## What's New in This Fork

### Dynamic Mode Switching Support

The FreeRDP RDPGFX client, including `xfreerdp`, supports server-driven switching between regular
desktop updates and video updates in the same session. The shared graphics pipeline handles each
update according to its codec, without a reconnect. The server decides when to switch. The client
must negotiate support for the codecs in use, but there is no separate X11 or `xfreerdp` toggle
for switching.

To observe the updates on the client, use `/log-level:DEBUG` and look for `Got GFX RDPGFX_CODECID_...`
in the RDPGFX log.

### AV1 Decoding

AV1 requires a server that negotiates the FreeRDP AV1 extension for RDPGFX (`FRDP_1`). These
`xfreerdp` options control which AV1 profiles the client advertises:

| Client option | AV1 profile |
| --- | --- |
| `/gfx:av1:on` or `/gfx:av1:i420` | 4:2:0 (profile 0), the default when AV1 is enabled |
| `/gfx:av1:i444` | Also allows 4:4:4 (profile 1) |
| `/gfx:av1:off` | Disables AV1 |

With `WITH_LIBVA_AV1_DECODE=ON`, FreeRDP can decode supported 8-bit 4:2:0 AV1 streams using VA-API.
If hardware decoding is unavailable or unsupported, it falls back to the software decoder built
into the client (libaom or dav1d). The I444 software path includes a corrected SIMD colour
conversion. Current VA-API AV1 decoding still transfers the decoded image back to system memory;
it does not use the AVC420 VPP path below.

FreeRDP uses the region rectangles carried with incoming AV1 updates to mark the affected parts of
the surface for redraw. Encoding those updates and detecting changes during capture are server-side
responsibilities.

### X11 AVC420 Acceleration

For eligible AVC420 updates in `xfreerdp`, the optimized path is:

```text
H.264/AVC420 -> VAAPI Decode -> VAAPI VPP -> USER_PTR RGB32 -> GDI/XShm -> XShmPutImage
```

This avoids the usual decoded YUV download and CPU colour conversion for eligible AVC420 updates.
FreeRDP still manages surfaces, dirty regions, and X11 output; this is not direct window rendering
via `vaPutSurface`, EGL, or DMA-BUF.

Use `/gfx:avc420 /gdi:hw /bpp:32` to try the optimized AVC420 path. SmartSizing,
MultiTouchGestures, and RemoteApp are not eligible for that path. Unsupported updates use the
normal FreeRDP graphics path. Software GDI remains supported without accessing X11 VA-API surface
fields during repaint.

### Audio Playback

The native audio path uses libopus for Opus and FAAD2 for AAC playback when built with
`WITH_DSP_FFMPEG=OFF`, `WITH_OPUS=ON`, and `WITH_FAAD2=ON`. Codec state is reset on format changes,
and mono AAC is delivered as mono even when FAAD2 expands it to stereo. The playback queue avoids
dropping blocks at up to 150 ms of projected backlog, drops only quiet blocks above 150 ms and up
to 400 ms, and can drop any block above 400 ms to limit accumulated audio delay.

Use `/sound:sys:pulse,format:0x704F,rate:48000` for Opus or `/sound:sys:pulse,format:0xA106` for
AAC_MS. The server must offer the selected audio format.

### X11 Build Options

Relevant options for a client build with both accelerated graphics paths:

```sh
cmake -S . -B build -DWITH_X11=ON -DWITH_XSHM=ON \
  -DWITH_FFMPEG=ON -DWITH_VIDEO_FFMPEG=ON -DWITH_FFMPEG_HWACCEL=ON -DWITH_VAAPI=ON \
  -DWITH_GFX_AV1=ON -DWITH_LIBVA_AV1_DECODE=ON -DWITH_AOM=ON
```

The optimized AVC420 path also needs `libva-x11` at build time. XShm requires MIT-SHM support in
the X11 headers at build time and in the X server at runtime. `WITH_LIBVA_AV1_DECODE` enables
decoding, not AV1 encoding. Use `xfreerdp /buildconfig` to check the resulting build.

### Verifying Hardware Acceleration

Look for these log messages during a session:

```text
XShm runtime: enabled
VAAPI VPP v41: ready source NV12/VAAPI -> USER_PTR RGB32
Using VAAPI for accelerated AV1 decoding
```

The XShm message confirms that a shared-memory X11 image was created, not that hardware decoding
is active. The VPP message indicates that the AVC420 target was prepared. The AV1 message announces
decoder initialization; check for subsequent fallback messages before concluding that AV1 is
running in hardware.

## Historical AVC420 Benchmark (`new111`)

The following 30-second `pidstat` measurements were taken on an Intel N100 (four logical CPUs) at
`3440x1600`. They compare the original AVC420 X11 path with the optimized one in `xfreerdp_111`;
they are not an AV1 or Dynamic Mode Switching benchmark. See the
[original test report](https://github.com/FreeRDP/FreeRDP/issues/12841).

| Build | Average process CPU |
| --- | ---: |
| Before optimization | 137.69% |
| After optimization | 34.02% |

That is about 75% less CPU for the measured workload. Here, 100% represents one logical CPU.

<details>
<summary>Test command and raw measurements</summary>

```sh
xfreerdp /f +clipboard +grab-keyboard +async-channels +compression /compression-level:5 /multitransport /bpp:32 /gfx:avc420 /gdi:hw /sound:sys:pulse,format:0x704F,rate:48000
```

Note: The following `pidstat` output was generated on a system using a German locale.
`Durchschn.` means `average`.

Optimized build, `xfreerdp_111`:

```text
pidstat -u -t -p 5334 1 30
Durchschn.:   999      5334         -   28,76    5,26    0,00    0,00   34,02     -  xfreerdp_111
Durchschn.:   999         -      5334    0,00    0,00    0,00    0,00    0,00     -  |__xfreerdp_111
Durchschn.:   999         -      5335    0,00    0,00    0,00    0,00    0,00     -  |__xfreerdp_111
Durchschn.:   999         -      5336    4,60    3,27    0,00    0,23    7,86     -  |__xfreerdp_111
Durchschn.:   999         -      5337    1,30    0,23    0,00    0,07    1,53     -  |__xfreerdp_111
Durchschn.:   999         -      5338    0,00    0,00    0,00    0,00    0,00     -  |__xfreerdp_111
Durchschn.:   999         -      5342    0,00    0,00    0,00    0,00    0,00     -  |__xfreerdp_111
Durchschn.:   999         -      5343    0,27    0,60    0,00    0,13    0,87     -  |__threaded-ml
Durchschn.:   999         -      5344    0,00    0,00    0,00    0,00    0,00     -  |__xfreerdp_111
Durchschn.:   999         -      5345    0,00    0,00    0,00    0,00    0,00     -  |__xfreerdp_111
Durchschn.:   999         -      5346   22,36    1,43    0,00    0,13   23,79     -  |__xfreerdp_111
```

Unoptimized comparison build, `xfreerdp`:

```text
pidstat -u -t -p 6463 1 30
Durchschn.:   999      6463         -  101,63   36,05    0,00    0,00  137,69     -  xfreerdp
Durchschn.:   999         -      6463    0,00    0,00    0,00    0,00    0,00     -  |__xfreerdp
Durchschn.:   999         -      6464    0,00    0,00    0,00    0,00    0,00     -  |__xfreerdp
Durchschn.:   999         -      6465    3,10    1,73    0,00    1,77    4,83     -  |__xfreerdp
Durchschn.:   999         -      6466    0,93    0,13    0,00    0,37    1,07     -  |__xfreerdp
Durchschn.:   999         -      6467    0,00    0,00    0,00    0,00    0,00     -  |__xfreerdp
Durchschn.:   999         -      6471    0,00    0,00    0,00    0,00    0,00     -  |__xfreerdp
Durchschn.:   999         -      6472    0,20    0,33    0,00    0,70    0,53     -  |__threaded-ml
Durchschn.:   999         -      6473    0,00    0,00    0,00    0,00    0,00     -  |__xfreerdp
Durchschn.:   999         -      6474    0,00    0,00    0,00    0,00    0,00     -  |__xfreerdp
Durchschn.:   999         -      6475   19,49   21,39    0,00    6,13   40,89     -  |__xfreerdp
Durchschn.:   999         -      6476   19,29    3,20    0,00    5,26   22,49     -  |__xfreerdp
Durchschn.:   999         -      6477   19,46    3,20    0,00    5,16   22,66     -  |__xfreerdp
Durchschn.:   999         -      6478   19,23    3,30    0,00    5,26   22,53     -  |__xfreerdp
Durchschn.:   999         -      6479   19,46    3,23    0,00    5,06   22,69     -  |__xfreerdp
```

</details>

[Download the historical Debian 13 test build `xfreerdp_111`](https://datiscum.de/MyPubDownload/xfreerdp_111).

## About FreeRDP

FreeRDP is a free implementation of the Remote Desktop Protocol (RDP), released under the Apache license.
Enjoy the freedom of using your software wherever you want, the way you want it, in a world where
interoperability can finally liberate your computing experience.

## Code Quality Status

[![abi-checker](https://github.com/FreeRDP/FreeRDP/actions/workflows/abi-checker.yml/badge.svg)](https://github.com/FreeRDP/FreeRDP/actions/workflows/abi-checker.yml)
[![clang-tidy-review](https://github.com/FreeRDP/FreeRDP/actions/workflows/clang-tidy.yml/badge.svg?event=pull_request_target)](https://github.com/FreeRDP/FreeRDP/actions/workflows/clang-tidy.yml)
[![CodeQL](https://github.com/FreeRDP/FreeRDP/actions/workflows/codeql-analysis.yml/badge.svg?branch=master)](https://github.com/FreeRDP/FreeRDP/actions/workflows/codeql-analysis.yml)
[![mingw-builder](https://github.com/FreeRDP/FreeRDP/actions/workflows/mingw.yml/badge.svg)](https://github.com/FreeRDP/FreeRDP/actions/workflows/mingw.yml)
[![macos-builder](https://github.com/FreeRDP/FreeRDP/actions/workflows/macos.yml/badge.svg)](https://github.com/FreeRDP/FreeRDP/actions/workflows/macos.yml)
[![[arm,ppc,ricsv] architecture builds](https://github.com/FreeRDP/FreeRDP/actions/workflows/alt-architectures.yml/badge.svg)](https://github.com/FreeRDP/FreeRDP/actions/workflows/alt-architectures.yml)
[![[freebsd] architecture builds](https://github.com/FreeRDP/FreeRDP/actions/workflows/freebsd.yml/badge.svg)](https://github.com/FreeRDP/FreeRDP/actions/workflows/freebsd.yml)
[![coverity](https://scan.coverity.com/projects/616/badge.svg)](https://scan.coverity.com/projects/freerdp)

## Resources

Project website: https://www.freerdp.com/

Issue tracker: https://github.com/FreeRDP/FreeRDP/issues

Sources: https://github.com/FreeRDP/FreeRDP/

Downloads: https://pub.freerdp.com/releases/

Wiki: https://github.com/FreeRDP/FreeRDP/wiki

API documentation: https://pub.freerdp.com/api/

Security policy: https://github.com/FreeRDP/FreeRDP/security/policy

FAQ: https://github.com/FreeRDP/FreeRDP/wiki/FAQ

### Contact

* Matrix room : `#FreeRDP:matrix.org` (main)
  * IRC channel : `#freerdp @ irc.oftc.net` (bridged)
* Mailing list: https://lists.sourceforge.net/lists/listinfo/freerdp-devel

## Microsoft Open Specifications

Information regarding the Microsoft Open Specifications can be found at:
https://www.microsoft.com/openspecifications/

A list of reference documentation is maintained here:
https://github.com/FreeRDP/FreeRDP/wiki/Reference-Documentation

## Compilation

Instructions on how to get started compiling FreeRDP can be found on the wiki:
https://github.com/FreeRDP/FreeRDP/wiki/Compilation
