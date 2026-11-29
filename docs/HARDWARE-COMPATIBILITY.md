# Hardware Compatibility & Verification Matrix (`gc550.ko`)

This document details hardware device support, HDMI input compatibility, verified lab test environments, and compliance results for the **AVerMedia Live Gamer Extreme (GC550)** Linux kernel module.

---

## 1. Supported Capture Devices

| Device Model | USB ID (`VID:PID`) | Driver Status | Hardware Architecture & Notes |
|---|---|---|---|
| **AVerMedia Live Gamer Extreme (GC550 / LGX)** | `07ca:4710` | **Supported & Bare-Metal Verified** | Primary GC550 hardware revision (`bcdDevice 2.07`). Features Cypress FX3 USB 3.0 controller, Analog Devices ADV7604 (HDMI RX) and ADV7511 (HDMI TX), Lattice ECP3 FPGA, TI TLV320AIC3x audio codec, and PCA9539A GPIO expander. Verified over 3.6+ hours continuous 1080p60 capture (776,295 frames, 0 desyncs) + 48 kHz ALSA audio. |
| **AVerMedia Live Gamer Extreme (GC550 / LGX)** | `07ca:0550` | **Supported (Alias Included)** | Alternate USB Product ID documented for GC550 hardware. Uses identical USB endpoints, firmware bootstrap, and I2C address map. |
| **AVerMedia Live Gamer Extreme 2 (GC551 / LGX2)** | `07ca:0551` | **Not Supported in `gc550.ko`** | Features an ITE IT6664 HDMI 2.0 4K front-end splitter (`0x2C`/`0x58`) with different initialization sequences. Use upstream [**`ChrisAJS/lgx2userspace`**](https://github.com/ChrisAJS/lgx2userspace) for GC551 support. |
| **AVerMedia Live Gamer Ultra (GC553)** | `07ca:0553` | **N/A (Standard UVC)** | Uses standard USB Video Class (UVC). Supported natively by the in-tree Linux `uvcvideo` driver. |

---

## 2. HDMI Input Source Compatibility

The GC550 internal receiver is an **Analog Devices ADV7604** (HDMI 1.4a SDR).

| Source Signal Type | Status | Technical Details |
|---|---|---|
| **1920×1080p @ 60/59.94 Hz (SDR)** | **Supported & Verified** | Uncompressed `YUYV` 4:2:2 (Rec. 709 limited range). Full 30-minute and 3.6-hour continuous captures verified with 0 frame desyncs. |
| **1280×720p @ 60/59.94 Hz (SDR)** | **Supported & Verified** | Uncompressed `YUYV` 4:2:2. Functional smoke test verified with Raspberry Pi 3B HDMI generator. |
| **720×576p @ 50 Hz (PAL SDR)** | **Supported & Verified** | Uncompressed `YUYV` 4:2:2. Functional capture verified; observed at ~50 fps with 0 desyncs. |
| **720×480p @ 60/59.94 Hz (NTSC SDR)** | **Supported & Verified** | Uncompressed `YUYV` 4:2:2. Functional capture verified with Raspberry Pi 3B. |
| **640×480p @ 60 Hz (VGA SDR)** | **Supported & Verified** | Uncompressed `YUYV` 4:2:2. Functional smoke test verified. |
| **RGB & YCbCr 4:4:4 / 4:2:2 (SDR)** | **Supported** | `ADV7604 IO[0x02]` bits `7:4` are automatically set to `0xF` (`(IO[0x02] & 0x0F) | 0xF0`, automatic color-space selection from HDMI AVI InfoFrame). |
| **HDR10 / HLG / Dolby Vision (BT.2020)** | **Unsupported (Hardware Limit)** | The ADV7604 does not support HDMI 2.0a HDR metadata or 10-bit colorimetry. Turn **HDR OFF** on your source console or PC. |
| **HDCP-Protected HDMI Sources** | **Unsupported (By Design)** | Encrypted HDCP streams (e.g. PS4/PS5 with HDCP enabled, MacBooks, streaming apps) cannot be captured. Disable HDCP in console system settings. |

---

## 3. Host USB Controller Requirements

- **USB 3.0 SuperSpeed (5 Gbps) Required:** Uncompressed 1080p60 YUYV video requires ~250 MB/s continuous USB transfer bandwidth. Connecting the card to a USB 2.0 port or using a USB 2.0 cable (`480M`) will cause `gc550.ko` to log a warning in `dmesg` during probe (`Streaming 1080p60 requires USB 3.0`); USB 2.0 bandwidth cannot sustain uncompressed capture.
- **Supported Host Controllers:** Tested extensively on AMD Promontory / X570 xHCI host controllers and Intel Sunrise Point-LP / Tiger Lake xHCI controllers.

---

## 4. Verified Baseline & Hardware Test Environments

Hardware validation was conducted across two distinct bare-metal environments and a virtualized QEMU/KVM reference setup:

### 4.1 Primary Test Platform (`Titan`)
- **CPU:** AMD Ryzen 9 5900X (12 cores / 24 threads @ 3.7 GHz base, 4.8 GHz boost)
- **GPU:** AMD Radeon RX 9070 XT
- **RAM:** 32 GB DDR4-3600 CL16
- **OS:** CachyOS x86_64 (Arch Linux derived)
- **Kernel:** `7.3.3-1-cachyos` / `7.3.4-1-cachyos` / `7.3.5-2-cachyos` / `7.3.6-3-cachyos` (x86_64)
- **Toolchain:** Clang / LLVM 19.x & 23.x (`CONFIG_CC_IS_CLANG=y`)
- **Audio Stack:** PipeWire 1.2.x + WirePlumber

### 4.2 Secondary Test Platform (`Niri`)
- **CPU:** Intel Core i7 (mobile x86_64)
- **GPU:** Intel Iris Plus Graphics
- **OS:** CachyOS x86_64
- **Kernel:** `7.3.1-1-cachyos` (x86_64)
- **Display Server:** Wayland / KWin

### 4.3 Reference HDMI Sources
- **Raspberry Pi 3B / 4B:** Programmable HDMI generator outputting clean 1080p60, 720p60, 576p50, 480p60, and custom patterns via `vc4-kms-v3d`.
- **Nintendo Switch:** 1080p60 SDR gaming output.
- **PC Secondary Output:** NVIDIA / AMD HDMI output.

---

## 5. Test Results & Compliance Attestation

### 5.1 V4L2 Compliance Suite (`v4l2-compliance 1.32.0` — Historical E1.5.2.2 Baseline)
Tested against `/dev/avermedia-gc550` on Titan (`7.3.3-1-cachyos`, pre-U2-B02 E1.5.2.2 baseline):
- **Non-streaming tests:** **48 passed**, 0 failed.
- **Streaming tests (MMAP, USERPTR, REQBUFS, CREATE_BUFS):** **57 passed**, 0 failed, 0 warnings.
- **Monotonic Timestamps:** Verified via `ktime_get_ns()` across all buffers.
- **Sequence Numbering:** Monotonically increasing across both `DONE` and `ERROR` buffers.
- **SAV Alignment:** Buffer reservation locked strictly to SAV boundaries (`video_pos == 0`).
- **DMABUF Export:** Unverified (requires `--expbuf-device`).
- *(Historical E1.5.2.2 baseline; see **Sections 5.7 & 5.8** below for the current **S7-E** baseline and **S8 `v4l2-compliance 1.32.0` (`57/57` passed, `0` failed, `1` warning)** re-run on the unified DV-timings + S6-B tree.)*

### 5.2 Phase E1.6 Hardware Test Summary (Titan — Historical Baseline)
- **30-Minute Endurance Capture (TE-01):** **108,000 frames dequeued**, 108,001 driver-observed, **0 dropped**, **0 mid-stream desyncs** over 1,799.985 s at 60.001 fps (345,598,308 audio bytes parsed).
- **Multi-Resolution Functional Checks (TR-01..TR-05):** Short smoke tests across 1080p60 (300 frames), 720p60 (62 frames), 576p50 (51 frames), 480p60 (60 frames), and 640×480p60 (62 frames). All captured with 0 desyncs and correct pixel dimensions.
- **Simultaneous Video & Audio Capture (TS-01):** 1,800 video frames and 5,750,784 PCM bytes over 30.0 s, demonstrating **99.84% audio/video duration correspondence**.
- **Physical Hot-Unplug / Reconnect:** Tested via software unbind/bind and confirmed clean device destruction via `struct kref`; physical cable unplug under active streaming was validated on Niri (`29,629` frames captured before disconnect without kernel fault).

### 5.3 U2-B01-S3 Gate 2 Hardware Validation (Titan, `7.3.5-2-cachyos` — S3 Artifact)
Tested on Titan with the compacted U2-B01-S3 artifact (`srcversion: F322D907D7325C1D83A468C`, `subdev_mode=1`, 27 stages / 2,615 commands / 20,082-byte `gc550_init_blob`):
- **Cold Bootstrap:** Completed in `1,146.62 ms` with `0` USB/I2C errors.
- **Multi-Resolution Gates (C1–C5):** `1920x1080p60`, `1280x720p60`, `720x576p50`, `720x480p59.94`, and `640x480p60` all passed native `1:1` `mpv` visual gates and 120-frame MMAP telemetry (`0` dropped frames, `0` desyncs, `swap_mode=0`, $Y \in [16, 235]$).
- **5-Minute 1080p60 + 48 kHz Audio Stress Test (Phase D):** `33,503` video frames (`60.00 fps`), `107,204,980 B` demuxed audio, `0` ALSA XRUNs, `0` desyncs, `swap_mode=0`.

### 5.4 U2-B02-S3 Gate 2 Hardware Validation (Titan, `7.3.5-2-cachyos` — Unified Architecture Artifact, Phases B–E PASS)
Tested on Titan with the unified U2-B02-S1/S2 artifact (`srcversion: 89F85911AAB5DAEF764B8EF`, loaded **without module parameters**):
- **Phase B — Unified Architecture Bootstrap (`PASS`):** Loaded without parameters (`/sys/module/gc550/parameters` absent; `subdev_mode` removed). `adv7604 13-0020` and `adv7511-v4l2 13-003d` registered unconditionally; `VIDIOC_LOG_STATUS` confirmed `adv7511-v4l2 13-003d: power on` (post-probe `s_power(1)` restoration verified).
- **Phase C — Media Controller Topology (`PASS`):** `media-ctl -d /dev/media1 -p` confirmed 3 entities, 0 orphan entities, and both `[ENABLED,IMMUTABLE]` links from `"adv7604 13-0020":6` to `"AVerMedia GC550":0` (`/dev/video2`) and `"adv7511-v4l2 13-003d":0`.
- **Phase D — Read-Only V4L2 Validation (`PASS`):** Verified live HDMI lock (`1920x1080p60`, VIC 16), `VIDIOC_ENUM_DV_TIMINGS` / `VIDIOC_DV_TIMINGS_CAP` pad validation (`pad = 0` accepted; `pad = 1`, `2`, `0xffffffff` rejected with `-EINVAL`), format restoration to `1920x1080 YUYV`, and empirical confirmation of `REM-B02-002` (`73` enumerated timings; `15` accepted and `58` rejected with `-EINVAL` by `VIDIOC_S_DV_TIMINGS`).
- **Phase E — Single Controlled `1920x1080p60 YUYV` Video Capture & Visual Gate (`PASS`):** Native `1:1` `mpv --video-unscaled=yes --no-audio` presentation (`Video scale: 1.000000/1.000000`) approved by operator (`"Looks perfect"`). Kernel stream teardown logged `frames=6685, audio_bytes=21391700, desyncs=0, swap_mode=0` with `0` USB, I2C, V4L2, or parser errors.
- **Explicitly Not Tested Under U2-B02-S3 Gate 2 Phases B–E:** Additional capture resolutions (`720p`, `576p`, `480p`, `640x480`), ALSA audio capture, combined A/V validation, OBS capture, multi-minute stress testing, and `v4l2-compliance` re-execution on the unified U2-B02 artifact remain **not tested** (detailed execution records are preserved externally under `~/Projects/AGY Documentation/`).

### 5.5 U2-B03-S3 Gate 2 Hardware Validation (Titan, `7.3.5-2-cachyos` — `GC550_DIAG` Removed, Verdict: `ACCEPTED`)
Tested on Titan with the U2-B03-S1 artifact (`srcversion: 2CC7B9DF54D327C29B960DF`, `SHA-256: 45a00af8181b3c9bb22ced6ba08993ae03a98aca7205c7c64e154f48651e48e3`, loaded **without module parameters**; independently audited in U2-B03-S2 with verdict `ACCEPTED WITH FINDINGS` — `0` BLOCKER/HIGH/MEDIUM, `2` deferred LOW findings):
- **Parameter-Free Probe & Footprint (`PASS`):** Loaded without parameters (`/sys/module/gc550/parameters` absent, in-memory `coresize: 94,208 B` vs. `118,784 B` prior to `GC550_DIAG` removal; `20.00 MiB` probe-time ring allocation eliminated). Warm board-state detection confirmed `ADV7513 Main[0x41]=0x10` and reused existing hardware state cleanly.
- **Media Controller Topology (`PASS`):** `media-ctl -d /dev/media1 -p` confirmed 3 entities (`adv7604 13-0020`, `adv7511-v4l2 13-003d`, `AVerMedia GC550`), both `[ENABLED,IMMUTABLE]` fan-out links from `"adv7604 13-0020":6`, and `0` orphan entities.
- **`VIDIOC_LOG_STATUS` (`PASS`):** Confirmed native GC550 stream summary (`Stream: active=0, fmt=1920x1080, frames=0, audio_bytes=0, desyncs=0, swap=0`) alongside locked `1920x1080p60` `adv7604` and `adv7511-v4l2: power on`.
- **Controlled `1920x1080p60 YUYV` Video-Only Capture & Visual Gate (`PASS`):** Exercised the direct `urb->context = dev` path in one video-only native `1:1` `mpv --video-unscaled=yes --no-audio` session (`Video scale: 1.000000/1.000000`, `~62.4 s`). Operator visual checkpoint approved (`"looking good"`). Clean teardown logged `Stream stopped: frames=3743, audio_bytes=11977432, desyncs=0, swap_mode=0` with `0` USB, V4L2, parser, or `mpv` errors; module `refcnt` returned to `1` and ALSA capture PCM remained `closed`.
- **Explicitly Not Tested Under U2-B03-S3:** Audio capture, combined A/V validation, multi-resolution capture (`720p`/`576p`/`480p`/`640x480`), stress testing, cold USB power-cycle bootstrap replay under S1, `v4l2-compliance`, and other kernels or hardware remain **not tested** under U2-B03-S3.

### 5.6 U2 / E1.9-S6-B Parser Synchronization Build, Offline Replay & Hardware Validation (Titan, `7.3.6-3-cachyos`)

- **Build & Static Verification (`[BUILD-VERIFIED]`):**
  - Compiled [`kernel/gc550.h`](../kernel/gc550.h) and [`kernel/gc550-video.c`](../kernel/gc550-video.c) (implementing the consolidated S6-A.2 parser synchronization architecture alongside retained E1.9-S1 passive telemetry) against `Linux 7.3.6-3-cachyos` (`clang 23.1.5`, ThinLTO, `make V=1 W=1`).
  - Result: **`0` errors, `0` warnings**; `scripts/checkpatch.pl --no-tree --strict` on the S6-B-only patch reported **`0` code warnings and `0` code errors** (`1` error / `1` warning solely for missing commit description/`Signed-off-by` on an uncommitted patch).
  - Validated `gc550.ko` artifact identity: `version: 0.6.0`, `srcversion: 8D343CEB7AB71312AEAF3AB`, `vermagic: 7.3.6-3-cachyos SMP preempt mod_unload`, `0` module parameters, `size`: `text=70103, data=4200, bss=0, total=74303`, `SHA-256: 21041e271645b49cf0e86ecee9062dfd2141e1ce28d90f4f93daa1b5d1c0aa23`, live in-memory `coresize: 102,400 B`.
- **Deterministic Offline Replay Validation (`[REPLAY-VERIFIED]` — Distinct from Hardware Testing):**
  - Standalone userspace harness compiling verbatim `gc550.h` / `gc550-video.c` parser and dispatcher logic (`clang -std=gnu11 -O2 -Wall -Wextra -Werror -fsanitize=address,undefined -lcrypto`) across 14 synthetic `1080p60` (`YUYV` + `48 kHz` PCM) scenarios (`RV-01`..`RV-12`, including `RV-08A/B` and `RV-09A/B`):
  - **S6-B Result:** **`14 PASS, 0 FAIL`** (`0` frame content mismatches against golden per-frame SHA-256 digests, `0` corrupt/out-of-order PCM bytes, `0` ASan/UBSan findings) vs. **`6 PASS, 8 FAIL`** on the pre-S6-B E1.9-S1 baseline.
  - Verified synthetic coverage includes odd-`16 KiB` swap locking (`RV-04`: `18/18` DONE, `anchor=16384`), mid-URB `NORMAL -> SWAPPED` (`RV-05`) and `SWAPPED -> NORMAL` exit discarding Half 0 (`RV-06`: `exits=1`, `21` DONE), SAV/EAV boundary straddling (`RV-07`), `16K`-multiple and non-`16K` short URBs (`RV-08A`/`RV-08B`: `anchor=22768`), `-EPROTO` gap resets (`RV-09A`/`RV-09B`: `anchors 16384 -> 4143`), `STREAMOFF/ON` phase flip (`RV-10`), `sav_b0` wrap `0xfe->0xff->0x01` (`RV-11`), and sub-`16 KiB` `r=1,024` discontinuity (`RV-12`: `anchor=15360`, `exits=1`).
- **Controlled Titan Hardware Verification (`[HARDWARE-VERIFIED]` — Cycles 1–3, `1920x1080p60 YUYV`):**
  - Executed `v4l2-ctl -d /dev/video2 --stream-mmap=4 --stream-count=120 --stream-no-query` with locked `1920x1080p60` (`VIC 16`, `148500000 Hz`) HDMI input (`Bus 002 Device 002`, `07ca:4710`):
    - **Cycle 1 (Cold Start):** `60.03 fps`, `frames=121, audio_bytes=387192, desyncs=0, swap_mode=0`, `urbs=958` (`502,267,904 B`), `evts=241`, first `SAV` at `log_off=2,867,200 B` (`175 × 16 KiB`, odd).
    - **Cycle 2 (Warm Restart, `+550 ms`):** `59.93 fps`, `frames=121, audio_bytes=387196, desyncs=0, swap_mode=0`, `urbs=961` (`503,840,768 B`), `evts=241`, first `SAV` at `log_off=4,112,384 B` (`251 × 16 KiB`, odd).
    - **Cycle 3 (Rapid Warm Restart, `+50 ms`):** `60.03 fps`, `frames=121, audio_bytes=387192, desyncs=0, swap_mode=0`, `urbs=960` (`503,316,480 B`), `evts=241`, first `SAV` at `log_off=3,735,552 B` (`228 × 16 KiB`, even).
  - **Post-Cycle 3 Status & Teardown:** `VIDIOC_LOG_STATUS` reported `Stream: active=0, fmt=1920x1080, frames=121, audio_bytes=387192, desyncs=0, swap=0` alongside locked `adv7604` (`VIC 16`) and `adv7511-v4l2: power on`; module remained cleanly loaded (`refcnt=1`, ALSA `card2` `closed`, `0` kernel warnings/oopses).
- **Explicit Test Limitations (`[UNKNOWN]` / Untested on Physical Hardware):**
  - Spontaneous FX3 hardware swap (`swap_mode=1`) did not occur during Titan Cycles 1–3, so physical swapped-mode entry/exit on live hardware remains unverified outside deterministic offline replay (`RV-03`..`RV-12`).
  - Non-`1080p` resolutions (`720p60`, `576p50`, `480p`, `640x480`) under FX3 swap, live ALSA `arecord` audio capture under S6-B, physical USB error / non-`16 KiB` `status == 0` URB injection, long-duration soak testing, and `v4l2-compliance` re-execution were **not** part of S6-B testing *(see Section 5.7 for cleaned S7 build, `1080p60`, concurrent A/V, and `v4l2-compliance` execution)*.

### 5.7 U2 / E1.9-S7 Pre-Release Cleanup & Extended Hardware Validation (Titan, `7.3.6-3-cachyos`)

- **S7-A Instrumentation Removal & S7-B Clean Build (`[BUILD-VERIFIED]`):**
  - Removed all temporary E1.9-S1 passive telemetry types, fields, and hooks from [`kernel/gc550.h`](../kernel/gc550.h) (`9eac3ea0d6b289d3fb97c88fa6ff73c93ddeb6f05b04a893dea572907f663b80`) and [`kernel/gc550-video.c`](../kernel/gc550-video.c) (`65c3a07885be809dcfd6dfc8a72401aae565b6bedf5e46cd67e3de15d1042aba`), preserving `100%` of S6-B parser synchronization logic (`RV-01`..`RV-12` re-verified at **`14 PASS, 0 FAIL`** on cleaned source).
  - Clean Kbuild (`make clean && make V=1 W=1` on `Linux 7.3.6-3-cachyos`, `clang 23.1.5` ThinLTO): **`0` errors, `0` warnings**.
  - `checkpatch.pl --no-tree --strict` on the clean S6-B diff (`497` lines checked): **`total: 0 errors, 0 warnings, 0 checks`**.
  - Validated cleaned `gc550.ko`: `version: 0.6.0`, `srcversion: 1990034AFABF5C45A619332`, `vermagic: 7.3.6-3-cachyos SMP preempt mod_unload`, `0` module parameters, `size`: `text=65621, data=4160, bss=0, dec=69781`, valid `.BTF`/`.BTF.base` ELF sections, `SHA-256: 4a789aa6334360f3e17fa1d60b843d28f870b120d5a634c996b467e063d7fbd9`, live `coresize: 98,304 B` (`refcnt=1`, ALSA `card2`).
- **S7-C Multiresolution Hardware Validation (`[HARDWARE-VERIFIED]`):**
  - **`1920x1080p60` (`148.5 MHz`, CTA-861 VIC 16, `YUYV` `4,147,200 B`):** Explicitly applied via `--set-dv-bt-timings query` and `--set-fmt-video`, confirmed `Configured adv7604 pad 6 format: code=0x2011 1920x1080`, and completed `2` controlled cycles (`120` frames each, `--stream-mmap=4 --stream-count=120 --stream-no-query`): Cycle 1 (`60.02 fps`, `frames=120, audio_bytes=387192, desyncs=0, swap_mode=0`), Cycle 2 (`+550 ms`, `60.02 fps`, `frames=122, audio_bytes=387192, desyncs=0, swap_mode=0`), zero `E1.9-S1` logs, zero errors.
  - **`1280x720`, `720x576`, `720x480`, `640x480`:** Advertised by `VIDIOC_ENUM_FRAMESIZES` on `/dev/video2`, but **external HDMI source timing unavailable during S7-C** (input HDMI source remained locked at `1920x1080p60`; modes were not forced).
- **S7-D Concurrent V4L2 Video + ALSA Audio Validation (`[HARDWARE-VERIFIED]`):**
  - Simultaneous `v4l2-ctl -d /dev/video2 --stream-mmap=4 --stream-count=300 --stream-no-query` (`300` frames at `59.99–60.03 fps`, exit `0`) and `arecord -D hw:GC550Audio,0 -f S16_LE -c 2 -r 48000 -d 3` (`576,000 B` PCM = `144,000` stereo frames = `3.000000 s` at `48,000 Hz`, exit `0`, zero XRUNs).
  - Kernel logged clean termination (`Stream stopped: frames=301, audio_bytes=963188, desyncs=0, swap_mode=0`) with `refcnt=1` and ALSA `closed`. *(Note: Connected HDMI input carried digital silence [`peak=0`] during S7-D, verifying concurrent demux/transport operation without active-program A/V lip-sync measurement.)*
- **S7-E `v4l2-compliance 1.32.0` Validation (`[HARDWARE-VERIFIED]`):**
  - Command: `v4l2-compliance -d /dev/video2 -s 60` $\rightarrow$ **`Total: 57, Succeeded: 46, Failed: 11, Warnings: 1`** (`test DMABUF: Cannot test, specify --expbuf-device`).
  - Failed items trace directly to pre-existing U2-B02 DV-timing and V4L2 event/control integration items outside S6-B/S7 scope:
    1. `VIDIOC_ENUM/G/S/QUERY_DV_TIMINGS` (`FAIL`): pre-existing **`REM-B02-002`** (`73` timings enumerated vs. `gc550_frame_sizes[]`-restricted `S_DV_TIMINGS`).
    2. `VIDIOC_(UN)SUBSCRIBE_EVENT/DQEVENT` (`FAIL`, plus `V4L2_CID_DV_RX_POWER_PRESENT` warning): control/event subscription ioctls not wired in `gc550_v4l2_ioctl_ops`.
    3. `VIDIOC_REQBUFS/CREATE_BUFS/QUERYBUF` + `8` cascading MMAP/USERPTR streaming tests (`FAIL`): `testCanSetSameTimings(node)` invokes `VIDIOC_S_DV_TIMINGS` with the active timing while `vb2_is_busy()` is true, and `gc550_vidioc_s_dv_timings()` returns `-EBUSY` before checking identical-timing no-op equality.
  - Post-compliance `VIDIOC_S_DV_TIMINGS` + `S_FMT` restore and 60-frame capture completed cleanly (`60` frames, `desyncs=0, swap_mode=0`).

### 5.8 U2 / E1.9-S8 Targeted V4L2 Compliance Remediation & Retest (Titan, `7.3.6-3-cachyos`)

- **Build, Static Analysis & Replay Continuity (`[BUILD-VERIFIED]` + `[REPLAY-VERIFIED]`):**
  - Narrowly scoped remediations applied strictly in [`kernel/gc550-video.c`](../kernel/gc550-video.c) (`e046554287b77ce4a0fde4a24ac95d0da812b74d2e8c1fd868ce5162caed215c`, [`kernel/gc550.h`](../kernel/gc550.h) unchanged):
    1. **`REM-B02-002`:** Added `gc550_check_dv_timings()` and `gc550_get_dv_timings_cap()`, filtering `adv7604`'s enumerated DV timings in `gc550_vidioc_enum_dv_timings()` so `/dev/video2` advertises only the `15` progressive timings (`indices 0..14`) mutually accepted by both `adv7604` (excluding `1280x720p30`) and `gc550_frame_sizes[]`.
    2. **`COMP-S7E-001`:** Reordered `gc550_vidioc_s_dv_timings()` to validate timing bounds/geometry first (`v4l2_valid_dv_timings()` $\rightarrow$ `-EINVAL` even when busy), return `0` immediately for identical-timing + matching-`pix_fmt` no-ops second, and enforce `vb2_is_busy()` (`-EBUSY`) third; initialized `adv7604` `1920x1080p60` timings in `gc550_subdevs_register()`.
    3. **`COMP-S7E-002`:** Wired `.vidioc_subscribe_event = v4l2_src_change_event_subscribe` and `.vidioc_unsubscribe_event = v4l2_event_unsubscribe` in `gc550_ioctl_ops` (`V4L2_CID_DV_RX_POWER_PRESENT` left intentionally unwired because `gc550` keeps subdevice control handlers separate from `/dev/videoX` and disables `ADV7604 INT1`).
  - Clean `make V=1 W=1` build (`0` warnings, `0` errors, `srcversion: DEACE31ECDCB51A2F174817`, `size`: `text=67179, data=4176, bss=0, dec=71355`, `SHA-256: 47a8c4ec682045c8722882c3d6042a697d5c20c31294f3b8157647a5bb384e57`), `checkpatch.pl --strict` (`0` errors, `0` warnings, `0` checks on `654`-line cumulative diff), and offline replay (`RV-01`..`RV-12`, **`14 PASS, 0 FAIL`**).
- **`v4l2-compliance 1.32.0` Post-Remediation Validation (`[HARDWARE-VERIFIED]`):**
  - Command: `v4l2-compliance -d /dev/video2 -s 60` $\rightarrow$ **`Total: 57, Succeeded: 57, Failed: 0, Warnings: 1`** (exit `0`; `test DMABUF: Cannot test, specify --expbuf-device`).
  - All `11` prior S7-E failures now pass cleanly (`VIDIOC_ENUM/G/S/QUERY_DV_TIMINGS: OK`, `VIDIOC_(UN)SUBSCRIBE_EVENT/DQEVENT: OK (Not Supported)`, `VIDIOC_REQBUFS/CREATE_BUFS/QUERYBUF: OK`, all `6` MMAP `REQBUFS`/`CREATE_BUFS` poll variants `OK`, both USERPTR variants `OK`).
  - Remaining intentional warning: `warn: v4l2-test-controls.cpp(1159): V4L2_CID_DV_RX_POWER_PRESENT not found for input 0`.
  - Post-compliance `1920x1080p60 YUYV` restore and `120`-frame sanity capture completed cleanly (`59.92 fps`, `frames=121, audio_bytes=387196, desyncs=0, swap=0`, `refcnt=1`, ALSA `closed`).
  - **Release `0.7.0` Packaging Update:** Following the S9 Release Candidate review, `GC550_DRIVER_VERSION` in [`kernel/gc550.h`](../kernel/gc550.h) (and DKMS/`PKGBUILD` metadata) was bumped from `0.6.0` to **`0.7.0`** cleanly without altering the S8-validated functional implementation. *(Known open hardware limits remain unchanged: live spontaneous FX3 swap, lower-resolution swap parity, `07ca:0550` silicon, DMABUF `--expbuf-device`, USB suspend/resume, and active-audio lip-sync measurement.)*
