# Changelog

All notable changes to the **AVerMedia Live Gamer Extreme (GC550) Linux Kernel Module (`gc550.ko`)** are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

---

## [0.7.0] - 2026-11-29

### Changed
- **Release Milestone `0.7.0` (SAV-Anchored Synchronization + `57/57` V4L2 Compliance — Upstream-Preparation Baseline):**
  - Promoted `GC550_DRIVER_VERSION`, `dkms.conf`, `PKGBUILD`, and `uninstall.sh` fallback metadata from `0.6.0` to `0.7.0`.
- **SAV-Anchored Stream Parser Synchronization Architecture (U2 / E1.9-S6-B, cleaned in S7-A):**
  - Replaced binary `swap_mode` toggling and URB-origin `32 KiB` pairing in `kernel/gc550.h` and `kernel/gc550-video.c` with a 3-state synchronization machine (`GC550_SYNC_ACQUIRE`, `GC550_SYNC_NORMAL`, `GC550_SYNC_SWAPPED`).
  - Added pass-through `16 KiB` logical slicing (`slice_rem = 16384 - (raw_stream_pos & 0x3FFF)`), `gc550_sav_raw_anchor()` (`mod 32 KiB` SAV phase capture accepting all `0..32,767` offsets without `(sav_raw_start & 0x3FFF) == 0` rejection gating), two-vote agreement confirmation with tentative vote contradiction replacement, anchor-relative `rel_32k` pairing with entry alignment-tail discard, and mandatory mid-pair `sync_state` re-check discarding Half 0 cleanly on exit.
  - Added asymmetric swap-mode exit (`bad_frame_streak >= 2` across `EAV_SPAN_ERR`, short swap-span, `SAV_CSUM_ERR`, `EAV_CSUM_ERR`, and `UNCLOSED_ABORT`, preserving continuous `raw_stream_pos` epoch) and full epoch resets (`STREAMON`, `STREAMOFF`, non-cancel `urb->status != 0`, non-`16 KiB` `status == 0` URBs, `VIDIOC_S_FMT`, `VIDIOC_S_DV_TIMINGS`).
  - Updated `gc550_vidioc_log_status()` and parser counter updates (`frame_sequence`, `audio_bytes`, `desync_count`, `sync_state`) to use `READ_ONCE()` / `WRITE_ONCE()`.
  - **S7-A Cleanup:** Removed all temporary E1.9-S1 passive restart telemetry types, fields, and hooks cleanly (`0` remaining `e19` symbols; `-4,482 B` `.text`).
- **Targeted V4L2 Compliance Remediations (U2 / E1.9-S8):**
  - **`REM-B02-002` (`VIDIOC_ENUM_DV_TIMINGS` Filtering):** Added `gc550_check_dv_timings()` and `gc550_get_dv_timings_cap()` in `kernel/gc550-video.c`, filtering `adv7604`'s enumerated DV timings against the `5` supported `gc550_frame_sizes[]` geometries while preserving subdevice exclusions (such as `1280x720p30`), yielding `15` mutually valid progressive timings (`indices 0..14`).
  - **`COMP-S7E-001` (`VIDIOC_S_DV_TIMINGS` Ordering & Probe Sync):** Reordered `gc550_vidioc_s_dv_timings()` to validate timing bounds/geometry first (`v4l2_valid_dv_timings()` $\rightarrow$ `-EINVAL` even when busy), return `0` immediately on an identical-timing + matching-`pix_fmt` no-op, and enforce `vb2_is_busy()` (`-EBUSY`) only before actual timing/format changes; synchronized initial `adv7604` `s_dv_timings` to `1920x1080p60` in `gc550_subdevs_register()`.
  - **`COMP-S7E-002` (V4L2 Source-Change Event Subscriptions):** Wired `.vidioc_subscribe_event = v4l2_src_change_event_subscribe` and `.vidioc_unsubscribe_event = v4l2_event_unsubscribe` in `gc550_ioctl_ops` (`V4L2_CID_DV_RX_POWER_PRESENT` left intentionally unwired because `gc550` keeps subdevice control handlers separate from `/dev/videoX` and disables `ADV7604 INT1`).
- **Release Candidate Audit, Installer & Documentation Fixes (U2 / E1.9-S9):**
  - Removed obsolete `subdev_mode=1` / `subdev_mode=0` module-loading instructions from `install.sh`.
  - Documented `kernel/gc550-i2c.c` and `uninstall.sh` in `LICENSES.md`, corrected `ADV7604 IO[0x02]` bitmask and USB 2.0 probe-warning wording in `docs/HARDWARE-COMPATIBILITY.md`, and added explicit live-hardware vs. offline-replay verification scope in `README.md`.

### Verified
- **Clean Target Build & Static Analysis (`S7-B` & `S8`, Titan `7.3.6-3-cachyos`, `clang 23.1.5` ThinLTO):**
  - `S8` clean `make V=1 W=1` exited `0` with `0` warnings and `0` errors (`srcversion: DEACE31ECDCB51A2F174817`, `size`: `text=67179, data=4176, bss=0`, valid `.BTF` ELF sections, `SHA-256: 47a8c4ec682045c8722882c3d6042a697d5c20c31294f3b8157647a5bb384e57`); `checkpatch.pl --strict` on the cumulative S8 diff (`654` lines) passed with **`0` errors, `0` warnings, `0` checks**. *(Prior `S7-B` baseline: `srcversion: 1990034AFABF5C45A619332`, `SHA-256: 4a789aa6334360f3e17fa1d60b843d28f870b120d5a634c996b467e063d7fbd9`.)*
- **Deterministic Offline Replay (`RV-01`..`RV-12`, 14 sub-vectors, ASan/UBSan):**
  - Passed **`14 PASS, 0 FAIL`** (`0` frame mismatches, `0` corrupt/out-of-order PCM bytes, byte-exact golden SHA-256 verification) on both cleaned S7-A and S8 parser code (matching S6-B `14/14` vs. **`6 PASS, 8 FAIL`** on pre-S6-B E1.9-S1 baseline).
- **Controlled Titan Hardware Verification (`S6-B`, `S7-C/D/E` & `S8`):**
  - **S6-B (with S1 telemetry, `srcversion: 8D343CEB7AB71312AEAF3AB`):** Cycles 1–3 (`1080p60`, `120` frames each) passed (`60.03`/`59.93`/`60.03 fps`, `desyncs=0, swap_mode=0`, first SAVs `175 / 251 / 228 × 16 KiB`).
  - **S7-C (`1080p60`, cleaned module `1990034AFABF5C45A619332`):** Explicitly set `S_DV_TIMINGS` + `S_FMT`; `2` cycles (`120` frames each, `60.02 fps`, `desyncs=0, swap_mode=0`); lower enumerated modes (`720p`, `576p`, `480p`, `640x480`) unavailable on fixed `1080p60` HDMI source.
  - **S7-D Concurrent V4L2 + ALSA:** `300` video frames (`59.99–60.03 fps`) alongside `3.000 s` `48 kHz S16_LE` stereo ALSA capture (`576,000 B` PCM, `0` XRUNs, `desyncs=0`; silent HDMI audio input / A/V lip-sync offset unmeasured).
  - **S7-E $\rightarrow$ S8 `v4l2-compliance 1.32.0` (`-s 60`):** Improved from `S7-E` (`46/57` passed, `11` failed, `1` warning) to **`S8` (`srcversion: DEACE31ECDCB51A2F174817`): `57/57` Succeeded, `0` Failed, `1` Warning (`V4L2_CID_DV_RX_POWER_PRESENT not found for input 0`)**, with all `8` MMAP/USERPTR streaming tests, `VIDIOC_ENUM/G/S/QUERY_DV_TIMINGS`, `VIDIOC_REQBUFS/CREATE_BUFS/QUERYBUF`, and `VIDIOC_(UN)SUBSCRIBE_EVENT` passing (`test DMABUF` untested without `--expbuf-device`), followed by `1920x1080p60 YUYV` restore and `120`-frame sanity capture (`59.92 fps`, `desyncs=0, swap=0`). *(Limitations: Live physical FX3 swap, non-`1080p` swap parity, and live non-`16 KiB` URBs remain offline-replay-verified only.)*

---

## [0.6.0] - 2026-11-22

### Changed
- **Hardware Bootstrap Modularization & Compaction (U2-B01):**
  - Modularized the 2,615-operation hardware bootstrap into 27 explicit stages combining symbolic Class 1 board register definitions (PCA9539A, TLV320AIC3x, ECP3 FPGA) and compacted `gc550_init_blob[]` slices (`21,458 B` $\rightarrow$ `20,082 B`, `-1,376 B` dead board operations excised) with verified wire-sequence equivalence.
- **Unified Unconditional Subdevice & Media Controller Architecture (U2-B02):**
  - Removed the legacy `subdev_mode` module parameter and standalone `subdev_mode=0` code paths; the driver now loads with zero module parameters and binds `adv7604` and `adv7511-v4l2` unconditionally during USB probe.
  - Added ADV7511 post-probe `s_power(1)` power restoration (`Main[0x41] = 0x10`) to restore transmitter power-on state after `adv7511_probe()`.
  - Completed the Media Controller fan-out graph by linking `adv7604` Pad 6 (`SOURCE`) via `[ENABLED,IMMUTABLE]` links to both `AVerMedia GC550` Pad 0 (`/dev/videoX`) and `adv7511-v4l2` Pad 0 (`0` orphan entities).
  - Added V4L2 pad validation (`pad == 0` required; non-zero pads return `-EINVAL`) to `VIDIOC_ENUM_DV_TIMINGS` and `VIDIOC_DV_TIMINGS_CAP`.
- **Direct Capture-Path Wiring & Packaging Alignment (U2-B03):**
  - Simplified 5 internal stream parser functions to single unified signatures and wired Bulk IN `0x83` `urb->context` directly to `struct gc550_dev *`.
  - Updated `Kbuild`, `install.sh`, and `PKGBUILD` to the 10-file strict DKMS source manifest and removed the out-of-tree `-DCONFIG_GC550_DIAG=1` flag injection.

### Removed
- **Custom `GC550_DIAG` Diagnostic Subsystem (U2-B03, Remediates `REM-B03-001`):**
  - Deleted `kernel/gc550-diag.c` and `kernel/gc550-diag.h` (`-1,441` lines), removing the custom 20.00 MiB probe-time `vzalloc()` ring buffer, custom debugfs interface, 45 `#ifdef CONFIG_GC550_DIAG` conditional blocks, and per-URB diagnostic atomics.
  - Reduced compiled module ELF `.text` by `23.6%` (`83,145 B` $\rightarrow$ `63,495 B`), `.bss` to `0 B`, and in-memory module `coresize` from `118,784 B` to `94,208 B`.

### Added
- **Minimal Native Kernel Diagnostics (U2-B03):**
  - Added 6 targeted `dev_dbg_ratelimited()` (`dynamic_debug`) sites for parser anomalies (unclosed-frame aborts, FX3 DMA swap votes, rejected invalid spans, SAV/EAV checksum mismatches, and EAV sequence mismatches).
  - Added a 1-line GC550 stream/parser summary (`active`, `fmt`, `frames`, `audio_bytes`, `desyncs`, `swap`) to `VIDIOC_LOG_STATUS` alongside subdevice status output.

### Verified
- **U2-B01-S3 Gate 2 (Titan, `7.3.5-2-cachyos`, `srcversion: F322D907D7325C1D83A468C`):** Cold bootstrap (`1,146.62 ms`), 5 resolution gates (`1080p60`, `720p60`, `576p50`, `480p59.94`, `640x480p60`), and 5-minute `1080p60` + 48 kHz ALSA audio stress test passed.
- **U2-B02-S3 Gate 2 Phases B–E (Titan, `7.3.5-2-cachyos`, `srcversion: 89F85911AAB5DAEF764B8EF`):** Parameter-free probe, `adv7511-v4l2: power on`, 3-entity / 2-link `[ENABLED,IMMUTABLE]` Media Controller graph, DV timing pad validation, and controlled `1920x1080p60 YUYV` native `1:1` `mpv` capture (`6,685` frames, `0` desyncs, `0` errors) passed.
- **U2-B03-S2 Independent Audit & U2-B03-S3 Gate 2 (Titan, `7.3.5-2-cachyos`, `srcversion: 2CC7B9DF54D327C29B960DF`):** Independent audit verdict `ACCEPTED WITH FINDINGS` (`0` BLOCKER/HIGH/MEDIUM, `2` deferred LOW findings: `AUD-U2-B03-S2-001`, `AUD-U2-B03-S2-002`). Gate 2 hardware validation verdict `ACCEPTED` for parameter-free probe (warm reuse `Main[0x41]=0x10`), Media Controller graph, `VIDIOC_LOG_STATUS` stream summary, and controlled `1920x1080p60 YUYV` video-only capture (`~62.4 s`, `3,743` frames, `desyncs=0`, `swap_mode=0`, `0` errors, operator visual confirmation `"looking good"`, clean teardown `refcnt=1`). *(Note: Audio capture, multi-resolution capture, stress testing, and `v4l2-compliance` were not re-run under U2-B03-S3; the `0.6.0` version bump was applied after U2-B03-S3 without rebuilding `gc550.ko`.)*

---

## [0.5.0] - 2026-11-17

### Added
- **Optimized Hardware Bootstrap (Phase 2C6D & 2C6E)**:
  - Implemented audited Option 2 conservative register table optimization in `kernel/gc550-regtables.h`, reducing bootstrap operations from 6,576 to 2,615 (-60.23%) and blob footprint from 53,146 to 21,458 bytes (-59.62%).
  - Reduced in-memory driver core size from 147,456 bytes to 118,784 bytes (-19.44%).
  - Accelerated cold bootstrap startup latency to 1,145.65 ms (~1.15 s), an indicative ~65% speedup over historical ~3.3 s baseline.
  - Verified physical 1080p60 YUYV capture on bare-metal Linux (`7.3.4-1-cachyos`, LLVM/Clang): 120 consecutive frames, 0 dropped frames, 0 URB errors, 0 desyncs, and native 1:1 visual verification.
  - Verified physical 48 kHz stereo ALSA audio capture (`hw:GC550Audio,0`, 10.0 s, 480,000 frames, 0 XRUNs).
  - Documented exhaustive audit and reconciliation in [`docs/PHASE2C6E-FINAL-REPORT.md`](docs/PHASE2C6E-FINAL-REPORT.md).
- **Documentation Restructuring & Deep-Dive Modularization**:
  - Streamlined front-page `README.md` to prioritize fast installation, quick verification, and end-user onboarding.
  - Relocated in-depth technical analysis into dedicated modular documents:
    - [`docs/HARDWARE-COMPATIBILITY.md`](docs/HARDWARE-COMPATIBILITY.md) (hardware compatibility, tested HDMI sources, and lab testbed specifications).
    - [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) (kernel subsystem design, stream parser, safe AT88SC crypto isolation, and Media Controller topology).
    - [`docs/PERFORMANCE.md`](docs/PERFORMANCE.md) (glass-to-glass latency analysis, DRAM memory throughput savings, and endurance benchmarks).
- **Modernized DKMS Installation Framework (`install.sh` & `uninstall.sh`)**:
  - Refactored `install.sh` into an idempotent, robust DKMS packaging and installation tool supporting preflight audits (`./install.sh --check`), automated Clang/LLVM toolchain discovery, and non-destructive handling of actively loaded modules.
  - Standardized DKMS package name as `gc550` and installed source directory at `/usr/src/gc550-<version>`.
  - Implemented strict 12-file source manifest packaging, verifying that documentation, git metadata, and private handover documents are never copied to `/usr/src` or exposed.
  - Implemented standalone idempotent `uninstall.sh` to unregister and remove DKMS modules, source trees, and udev rules without impacting unrelated kernel packages.
- **Media Controller Infrastructure & Subdevice Graph (`subdev_mode=1`)**:
  - Registered `/dev/mediaX` media device exposing `adv7604` (RX) and `adv7511` (TX) subdevices with an immutable link `adv7604:6 -> "AVerMedia GC550":0 [ENABLED,IMMUTABLE]`.
  - Implemented V4L2 DV timings ioctl suite (`vidioc_g_dv_timings`, `vidioc_s_dv_timings`, `vidioc_query_dv_timings`, `vidioc_enum_dv_timings`, `vidioc_dv_timings_cap`).
  - Added subdevice pad format synchronization propagating negotiated timings to ADV7604 Pad 6.

### Verified
- **Exhaustive Bootstrap Register Provenance Audit**:
  - Parsed all 6,576 operations in `gc550_init_blob` and confirmed cold bootstrap baseline values: `IO[0x00] = 0x08` (step 2681), `IO[0x01] = 0x06` (step 2683), `CP[0x91] = 0x50` (step 2653).
  - Proved that post-bootstrap driver code leaves these registers untouched.
  - Resolved pre-measurement discrepancy in Phase 2C5D-B: identified that `v4l2-ctl --stream-mmap` automatically invokes `VIDIOC_S_DV_TIMINGS` before queuing buffers; the 480p60 capture in Phase 2C5D-A set `IO[0x00]=0x0a` and `IO[0x01]=0x05`, which remained intact in hardware.
- **Physical Multi-Resolution Validation (Phase 2C5D-A)**:
  - Validated four broadcast resolutions (1080p60, 720p60, 576p50, 480p60) on bare-metal Titan: 0 desyncs, 0 URB errors, `swap_mode = 0`, compliant broadcast luma ($Y \in [16..235]$), 0.00% white saturation ($Y=255$), and 1:1 scale visual verification in `mpv`.
- **Physical S_DV_TIMINGS Hardware Validation (Phase 2C5D-B)**:
  - Verified explicit `v4l2-ctl --set-dv-bt-timings query` from 480p to 1080p60: `IO[0x00]` updated to `0x1e`, `CP[0xff]` transitioned from `0x28` to `0x08` (locked to TMDS, free-run disabled), while pixel bus order (`IO[0x04] = 0x42`) and SDR mode (`IO[0x03] = 0x80`) remained strictly preserved.
  - Verified simultaneous video and ALSA audio capture (48 kHz stereo) with zero errors.

### Documented
- Added [`docs/ADV7604-HARDWARE-LIFECYCLE.md`](docs/ADV7604-HARDWARE-LIFECYCLE.md) documenting verified register lifecycle, bootstrap provenance, and testing guidance for `--stream-no-query`.

## [0.1.3] - 2026-11-06

### Added
- Expose discrete YUYV capture sizes for `1920x1080`, `1280x720`, `720x576`, `720x480`, and `640x480`.
- Validate frame spans and bound buffer copies using the selected V4L2 `sizeimage`; retain the existing ±16 KiB span tolerance and neutral-black tail fill.

### Verified
- Built with Clang 23 and `W=1` against CachyOS kernel `7.3.1-1-cachyos`; checkpatch and `git diff --check` passed.
- Tested on Niri with the GC550 and a Raspberry Pi 3B. V4L2 captures returned the expected exact frame spans for 1080p60 (120 frames), 720p60 (120), 576p50 (100), 480p59.94 (100), and 640x480p60 (100); all tests reported zero desyncs.
- Tested the modes in OBS after manually selecting the matching source resolution. OBS does not automatically follow HDMI resolution changes. The 576p50 input synchronized while OBS was configured for 60 fps; accurate V4L2 frame-interval reporting remains follow-up work.

## [0.1.2] - 2026-11-04

### Fixed
- Reject USB command replies whose actual length differs from the expected length before copying data to callers; reject invalid I2C data pointers.
- Saturate the video frame-span counter so a missing EAV cannot wrap malformed-stream accounting into an accepted frame size. The existing ±16 KiB span tolerance and streaming parameters are unchanged.
- Fill the uncopied tail of an accepted short V4L2 frame with neutral YUYV black before returning its buffer, preventing bytes from a previously used buffer from appearing in the frame.

### Changed
- Released the stability-hardening branch as DKMS/module version `0.1.2` and pacman package `0.1.2-1`.

### Documented
- Record Niri's tested xHCI callback-ordering evidence and its HCD-specific limits, plus follow-up measurements and fault-injection checks.

### Verified
- Built `0.1.2` with `W=1` against CachyOS kernel `7.3.1-1-cachyos`. The Niri-tested `0.1.1SH` DKMS package built for both `7.3.1-1-cachyos` and `6.18.55-2-cachyos-lts`.
- Tested the stability code on Niri with mpv and OBS. During active OBS video/audio capture, USB disconnect stopped after `17,227` frames with `0` desyncs and no kernel faults; reconnect re-enumerated at SuperSpeed, completed cold bootstrap, and restored 1080p capture. OBS video and GC550 audio capture were confirmed active after reconnect.
- Measured `55,655` SAV→EAV candidates during sustained capture before and after a physical reconnect on Niri (CachyOS `7.3.1-1`): `55,654` fell in the `4,147,200..4,147,455` byte bin; one post-reconnect candidate was below the `4,130,816` byte acceptance limit and was rejected. Both sessions ended with `0` desyncs. No accepted short span occurred, so the neutral-tail fill was not exercised; the ±16 KiB window remains unchanged.

## [0.1.1] - 2026-11-04

### Fixed
- **Safe USB hot-unplug with open V4L2 and ALSA handles**:
  - Added deferred `gc550_dev` lifetime references for V4L2 and ALSA device lifetimes, retaining the USB device and interface until final release.
  - Serialized initial URB submissions against stop/disconnect and gated callback resubmissions without sleeping in completion context.
  - Made stream resource and VB2 buffer teardown idempotent; disconnect now waits for URB callbacks and in-flight ALSA audio callbacks before freeing their resources.
- Bumped the DKMS, installer, driver, and pacman package version to `0.1.1`.

### Verified
- Built with `W=1` against CachyOS kernel `7.3.1-1-cachyos`.
- Tested on niri with OBS capturing video and audio during USB unplug: `29,629` frames, `0` desyncs, and no kernel faults. Replug registered the device and completed cold bootstrap.

## [0.1.0] - 2026-11-02

### Added
- **USB 3.0 Core Driver (`kernel/gc550-core.c`)**:
  - Added USB device table matching AVerMedia Live Gamer Extreme GC550 hardware IDs **`07ca:4710`** and **`07ca:0550`**.
  - Added USB SuperSpeed (5 Gbps) link check on probe.
- **Native V4L2 Video Capture (`kernel/gc550-video.c`)**:
  - Added `videobuf2-vmalloc` V4L2 capture node (`/dev/videoX` and `/dev/avermedia-gc550` symlink) supporting uncompressed `1920x1080 @ 60fps` (`V4L2_PIX_FMT_YUYV`, Rec. 709 limited range).
  - Implemented BT.1120 SAV (`00 FF FF C0`) and EAV (`00 FF FF C1`) checksum-validated stream parser on USB Bulk Endpoint `0x83 IN` with `8 × 512 KiB` URB ring buffers.
  - Added cross-URB marker prefix straddle reassembly (`marker_stage` 0..3).
  - Added automatic 16 KiB FX3 ping-pong DMA swap detector and reorderer (`swap_mode`).
- **Native ALSA Audio Capture (`kernel/gc550-audio.c`)**:
  - Added ALSA PCM capture card (`GC550Audio`, `48 kHz`, `16-bit Little-Endian Stereo`) demultiplexing `00 FF FF 58` audio packets from `EP 0x83 IN`.
- **FX3 USB-to-I2C Command Bridge & Safe Hardware Bootstrap (`kernel/gc550-cmd.c`, `kernel/gc550-regtables.h`)**:
  - Added 6,576-step hardware initialization table (derived from [@ChrisAJS's `lgx2userspace`](https://github.com/ChrisAJS/lgx2userspace)) programming the `ADV7604` HDMI receiver + 1080p60 EDID RAM, `ADV7511` HDMI passthrough transmitter, `TLV320AIC3x` audio codec, `PCA9539A` GPIO expander, and `Lattice ECP3` FPGA.
  - Enforced hard runtime filter (`-EPERM`) blocking `AT88SC CryptoMemory` opcodes (`0x05..0x07`, `0x09`) to prevent hardware lockouts.
  - Added warm board-state detection (`ADV7604 IO[0xFA]` and `PCA9539A CFG`) so already-bootstrapped cards skip cold re-initialization.
  - Added automatic input color-space configuration (`ADV7604 IO[0x02]`) and neutral picture adjustment reset (`CP 0x3A..0x3D`).
  - Added HDMI cable, TMDS lock, resolution, and HDCP status logging (`gc550_log_signal_status`) on stream start.
- **Packaging, Build System & Documentation**:
  - Added `Makefile` and `dkms.conf` with automatic GCC vs. Clang/LLVM (`LLVM=1`) kernel detection (supporting simultaneous DKMS builds across Clang mainline and GCC LTS kernels).
  - Added Arch Linux / CachyOS `PKGBUILD` (`avermedia-gc550-dkms`).
  - Added distro-aware `install.sh` (`--arch`, `--dkms`, `--direct`, `--uninstall`) and `99-avermedia-gc550.rules`.
  - Added `TROUBLESHOOTING.md`, `CONTRIBUTING.md`, `TODO.md`, and `CHANGELOG.md`.
- **Hardware & Endurance Verification**:
  - Runtime-verified on the Niri test laptop running bare-metal CachyOS Linux (`7.3.1-1-cachyos` Clang) over USB 3.0 SuperSpeed (`5000M`); DKMS build also verified against `6.18.55-2-cachyos-lts` (GCC).
  - Verified 3.6+ hours continuous `1080p60` streaming (`776,295` frames captured with `0` desyncs), HDMI hot-plugging, and `48 kHz` stereo ALSA audio capture on Niri with **Nintendo Switch** and **Raspberry Pi 3B** HDMI sources.
