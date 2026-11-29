# Project Roadmap & Technical TODO (`gc550.ko`)

This file tracks planned features, technical design notes, and future experiments for the **AVerMedia Live Gamer Extreme (GC550)** Linux kernel module.

---

## `v0.1.2` Stability Hardening (1080p60 Baseline)
- [x] Verify probe, cold bootstrap, V4L2 video (`1080p60 YUYV`), and ALSA audio (`48 kHz S16_LE`) in QEMU/KVM CachyOS VM (`07ca:4710`).
- [x] Field-test bare-metal performance, frame pacing (`60.02 fps`, `0` desyncs), and audio sync on a secondary physical Linux machine (laptop) (When I can find my god damn extra USB 3.0 A to Micro-B SuperSpeed cable! I REALLY don't want to untangle my cable management from my primary production rig — *Update: Cable found! Verified on `niri` laptop with Raspberry Pi 3B & Nintendo Switch: `776,295` continuous 1080p60 frames with `0` desyncs + `48 kHz` stereo ALSA audio!*).
- [x] **Fix USB Hot-Unplug Use-After-Free While Streaming (`struct kref` + `v4l2_dev.release`)**:
  - **Issue Discovered on `niri` (`2026-11-03`)**: Hot-unplugging the USB 3.0 cable while `mpv` had `/dev/video2` actively open and streaming triggered a `NULL pointer dereference` (`RIP: v4l2_ioctl+0x24/0x60`) in `mpv`'s `demux` thread (`PID 36588`), leaving `/dev/video2` zombie-locked and registering `/dev/video3` on replug.
  - **Historical Root Cause (`v0.1.0`)**: In `v0.1.0`, [`gc550_disconnect()`](kernel/gc550-core.c) called `kfree(dev)` immediately after `gc550_video_unregister(dev)` while userspace file descriptors (`/dev/videoX`, `/dev/snd/pcmC*`) were still open and mid-`ioctl`.
  - **Implemented and verified in `v0.1.1` on niri:** Device kref release is deferred through V4L2 and ALSA lifetimes; disconnect closes the URB submission gate, drains URBs and in-flight ALSA callbacks, and makes VB2 stop cleanup idempotent.
  - **Unplug test:** OBS was capturing video and audio. Disconnect completed after `29,629` frames with `0` desyncs and no kernel faults; replug registered the device and completed a cold bootstrap.
- [x] Field-test on primary production gaming rig (`Titan`):
  - Verified on Titan (CachyOS `7.3.3-1`, AMD Ryzen 9 5900X, Radeon RX 9070 XT) via DKMS package `avermedia-gc550-dkms` (`0.1.3`).
  - Sustained continuous 1080p60 capture in OBS Studio (`177,241` continuous frames, ~49.2 minutes) with `0` driver desyncs (13 frames dropped downstream purely due to OBS video encoder load).
  - ALSA audio capture verified with continuous `44.1 kHz` FLAC audio (*"In the Hall of the Mountain King"*) streamed over HDMI from a Raspberry Pi 3B into the GC550 `48 kHz` stereo capture pipeline with zero glitches or sync drift.

## Stability Hardening Follow-up
- [x] Fill the uncopied tail of accepted short V4L2 frames with neutral YUYV black to prevent stale buffer contents (implemented in `v0.1.2`; no naturally accepted short span was observed, so this path was not exercised).
- [x] Collect a real-GC550 SAV→EAV span histogram across sustained 1080p60 capture and a physical reconnect on Niri (CachyOS `7.3.1-1`). Before reconnect, all 28,189 candidates fell in the `4,147,200..4,147,455` byte bin. After reconnect, 27,465 of 27,466 candidates fell in that bin; one was below the `4,130,816` byte acceptance limit and was rejected. Both sessions ended with zero desyncs. No accepted short span was observed, so the neutral-tail fill was not exercised. Keep the protocol-derived ±16 KiB acceptance window.
- [ ] In a disposable VM or USB test setup, exercise command replies with exact, short, oversized, and absent payloads and verify each fails or succeeds with the expected error. Do not use the daily-use laptop for fault injection.
- [ ] Recheck parser callback serialization on each newly supported HCD/kernel combination. Niri's CachyOS 7.3.1-1 xHCI trace is documented in [`CONTRIBUTING.md`](CONTRIBUTING.md), but generic USB completion ordering is not guaranteed across all HCDs.
- [x] Long-duration endurance testing under active V4L2 streaming (Phase E1.6 TE-01 verified on Titan: 108,000 frames dequeued, 108,001 driver-observed, 0 dropped, 0 mid-stream desyncs over 1,799.985 s at 60.001 fps, 345,598,308 audio bytes parsed).
- [x] Multi-resolution functional checks across all five supported resolutions (Phase E1.6 TR-01 to TR-05 short functional smoke tests verified on Titan: 1080p60 [300 frames], 720p60 [62 frames], 576p50 [51 frames], 480p60 [60 frames], 640x480p60 [62 frames] with dynamically matched Raspberry Pi HDMI source modes; all demonstrated successful short captures without mid-stream errors, though four did not meet the planned 300-frame test duration).
- [ ] Hot unplug/replug verification under active streaming (Phase E1.6 TH-01/TH-02 marked NOT TESTED for physical cable disconnect/reconnect; software interface unbind/bind was observed instead).
- [x] Simultaneous video streaming and ALSA audio capture stability under load (Phase E1.6 TS-01 verified on Titan: 30-second continuous 1080p60 capture with 1,800 video frames and 5,750,784 PCM bytes at 48 kHz stereo [~29.952 s], demonstrating 99.84% audio/video duration correspondence during simultaneous capture without independent lip-sync measurement).
- [ ] DMABUF streaming verification with `--expbuf-device`.

---

## Swap-State Lifecycle Experiments & Investigation

### Phase E1.7 – Unconditional STREAMON Swap Reset (Tested & Rejected)
- [x] **Unconditional `swap_mode` Reset at STREAMON (`swap_mode = false; swap_votes = 0;`) — REJECTED**:
  - **Implementation**: Added 2-line initialization in `gc550_start_streaming()` on experimental module (`srcversion: A68A3199829648981D6FDB3`).
  - **RG-01 (Cold STREAMON)**: Passed. 120 frames at 60.02 fps, 2 initial desyncs, detected SWAPPED mode cleanly.
  - **RG-02 (10 Consecutive STREAMOFF/STREAMON Cycles)**: Failed on Cycle 2 (started 550 ms after Cycle 1). Userspace `v4l2-ctl` blocked in DQBUF and dequeued 0 frames; parser accumulated 5,433 desyncs over ~98 seconds (`frames=64, audio_bytes=204796, desyncs=5433, swap_mode=1`).
  - **Halted Tests**: RG-03, RG-04, and RG-05 were not run due to early termination on RG-02 failure.
  - **Rollback**: Reverted to verified E1.5.2.2 baseline (`srcversion: 27D8CAC60C62239C91B8BFC`, commit `8744e86`).
  - **Status**: The unconditional STREAMON reset approach is tested and rejected.

### Phase E1.8 – FX3 DMA Socket Alignment and Stream Framing Investigation — COMPLETE
- [x] **Read-Only Audit of FX3 DMA Socket Alignment, Upstream BufferReorderer, and Stream Framing**:
  - **STREAMON/STREAMOFF State**: Confirmed driver-side reset scope at STREAMON (`state`, `hdr_pos`, `video_pos`, `marker_stage`, `pair_pos` reset; `swap_mode`, `swap_votes`, `desync_count` retained); confirmed driver issues no hardware stop/reset/flush commands at STREAMOFF. Actual FX3 hardware state and FIFO occupancy across pause classified as `Unknown`.
  - **Pairing Grid Anchoring**: Confirmed driver pair accumulation starts at host URB byte 0 without SAV anchoring, making it vulnerable to shifted stream boundaries.
  - **Mid-URB State Transitions**: Confirmed that `swap_mode` toggles mid-loop in `gc550_complete_video_frame()`, while `gc550_parse_ordered_bytes()` continues processing the remainder of the 512 KiB URB unswapped, without downstream gap/reset signaling.
  - **Asymmetric Detector Trap**: Confirmed that the two-vote detector cannot toggle `SWAPPED -> NORMAL` on a normal-order stream because normal spans (~4.15 MB) unconditionally clear `swap_votes = 0`.
  - **Upstream Reference Audit (`ChrisAJS/lgx2userspace`)**: Confirmed upstream `BufferReorderer` explicitly anchors the 32 KiB pair grid to `observation.savOffset`, drops leading unaligned bytes, detects normal order via a 32 KiB lookahead window, transitions bidirectionally, and passes `gapped = true` to `FrameBuilder`.
  - **FrameBuilder Arming Discrepancy**: Confirmed upstream code arms (`_armed = true`) on valid checksum alone, treating `c[0] != _savB0` as a soft mismatch, whereas the header comment claims matching sequence bytes are required.
  - **Multi-Resolution Compatibility & Phase Drift**: Confirmed 1080p has an even number of 16 KiB blocks per frame (254 blocks). Established that if lower resolutions (720p, 576p, 480p, 640x480) have odd block periods, SAV alternates between Block 0 and Block 1 on alternating frames, causing phase drift that breaks upstream's `(savOffset - pairOrigin) % 32768 == 0` check.
  - **Phase E1.9 Passive Diagnostic Specification**: Designed a non-intrusive, zero-overhead 64-entry pre-allocated diagnostic ring buffer dumped at STREAMOFF to capture first URB completion length and initial SAV byte offset without runtime jitter.

### Phase U2 / E1.9 (S0–S6-B) – Passive Restart Telemetry & Consolidated Parser Synchronization — COMPLETE (Offline Replay + 3-Cycle 1080p60 HW)
- [x] **E1.9-S1..S4 Telemetry Findings**: Applied `u2-e1.9-s1-passive-telemetry.patch`, built on `7.3.6-3-cachyos` (`S3-A`, `srcversion: 3B1ED8B7127B430149E72EF`), and verified across 3 hardware cycles (`S3-B`/`S4`): Cycle 2 warm restart (`+550 ms`) landed its first valid SAV at `3,031,040 B = 185 × 16 KiB` (odd `16 KiB` offset) on clean `512 KiB` URBs, proving host URB byte 0 is not phase-locked to the FX3 pairing grid.
- [x] **S5–S6-A.2 Consolidated Specification**: Eliminated `(sav_raw_start & 0x3FFF) == 0` rejection gating (whose software epoch origin cannot guarantee physical remainder `r == 0` after discontinuities), defining 3 states (`GC550_SYNC_ACQUIRE`, `GC550_SYNC_NORMAL`, `GC550_SYNC_SWAPPED`), arbitrary `pair_anchor_mod32k` (`0..32,767`) + `anchor_valid`, `16 KiB` slicing, `rel_32k` alignment-tail discard, mid-pair Half 0 discard, `bad_frame_streak >= 2` asymmetric exit, and Category C1–C5 resets.
- [x] **S6-B Implementation & Validation (`srcversion: 8D343CEB7AB71312AEAF3AB`)**:
  - **Build & Static**: `make V=1 W=1` (`7.3.6-3-cachyos`, `clang 23.1.5` ThinLTO) exited `0` with `0` warnings / `0` errors; `checkpatch.pl --strict` reported `0` code warnings/errors (`gc550.ko` SHA-256 `21041e271645b49cf0e86ecee9062dfd2141e1ce28d90f4f93daa1b5d1c0aa23`). E1.9-S1 instrumentation retained intact for validation.
  - **Deterministic Offline Replay (`RV-01`..`RV-12`, ASan/UBSan)**: **`14 PASS, 0 FAIL`** (byte-exact `YUYV` and `48 kHz` PCM SHA-256 digests) vs **`6 PASS, 8 FAIL`** on the S1 baseline.
  - **Titan Hardware (3 Cycles, `1080p60`)**: Cold (`60.03 fps`, first SAV `175 × 16 KiB`), `+550 ms` warm (`59.93 fps`, first SAV `251 × 16 KiB`), and `+50 ms` rapid warm (`60.03 fps`, first SAV `228 × 16 KiB`) each delivered `120` captured frames (`desyncs=0`, `swap_mode=0`).
  - **Retained Scope Limits**: Spontaneous live FX3 swapped-mode switching, non-`1080p` swap parity, and live non-`16 KiB` `status == 0` URBs were not observed on Titan (`swap=0->0`) and are verified offline only.

---

## Work Status & Activity Classification

### 1. Completed & Verified Work (E1.5.2.2 Baseline)
- [x] V4L2 streaming compliance: 57 passed, 0 failed, 0 warnings (`v4l2-compliance 1.32.0`).
- [x] V4L2 non-streaming compliance: 48 passed, 0 failed.
- [x] 30-minute endurance testing at 1080p60 (Phase E1.6 TE-01: 108,000 frames dequeued, 0 dropped, 0 mid-stream desyncs over 1,800 s at 60.001 fps).
- [x] Fixed 48 kHz stereo ALSA audio transport under 48 kHz and 44.1 kHz HDMI input.
- [x] CryptoMemory anti-clone replay omitted; opcodes 0x05, 0x06, 0x07, 0x09 filtered with `-EPERM`.
- [x] V4L2 and ALSA multi-device kref release lifecycle preventing hot-unplug use-after-free.

### 2. Completed but Partially Tested Work
- [x] Multi-resolution functional checks (Phase E1.6 TR-01 to TR-05: short functional smoke tests verified on hardware across 1080p60 [300 frames], 720p60 [62 frames], 576p50 [51 frames], 480p60 [60 frames], 640x480p60 [62 frames]; all captured cleanly without mid-stream errors, but four modes did not run for a full 300-frame validation duration).
- [x] Simultaneous video and audio capture stability (Phase E1.6 TS-01: 1,800 video frames and 5,750,784 PCM bytes over 30 seconds, demonstrating 99.84% duration correspondence during simultaneous capture without independent lip-sync measurement).

### 3. Known Defects & Parser Limitations
- [x] **Warm Restart Swap-State Trap (Remediated in U2 / E1.9-S6-B — Offline Replay `14/14 PASS`; 3/3 Normal `1080p60` HW Cycles `PASS`)**: `STREAMON`/`STREAMOFF`, USB errors, `s_fmt`, and `s_dv_timings` now atomically reset sync/anchor/epoch state to `GC550_SYNC_ACQUIRE`, with two-vote anchor locking (`pair_anchor_mod32k`) and `bad_frame_streak >= 2` asymmetric exit. *(Live FX3 swap did not spontaneously trigger on Titan Cycles 1–3; live swapped-mode hardware reproduction remains open.)*
- [x] **Mid-URB Toggle Without Framing Reset (Remediated in U2 / E1.9-S6-B — Offline Replay Verified)**: `gc550_parse_stream_chunk()` now iterates in logical `16 KiB` slices (`slice_rem`), switches branches cleanly between URBs/slices, re-checks `sync_state == GC550_SYNC_SWAPPED` after Half 1, and discards Half 0 cleanly on exit.
- [x] **Unanchored Pairing Grid (Remediated in U2 / E1.9-S6-B — Offline Replay Verified)**: `gc550_sav_raw_anchor()` derives pass-through `mod 32 KiB` SAV coordinates (`0..32,767`, without `(sav & 0x3FFF) == 0` gating), Step B1 discards any unaligned entry tail (`rel_32k != 0`), and `pair_pos == rel_32k` tracks anchor-aligned `32 KiB` pairs.
- [ ] **Frame-Interval Reporting**: Driver currently reports 60 fps for all resolutions in V4L2 enum; a 576p50 signal streams at ~50 fps.

### 4. Unverified Functionality (Open)
- [ ] **Physical Hot-Unplug / Reconnect Testing**: Physical cable disconnect/reconnect under active streaming remains **NOT TESTED** (only software unbind/bind evaluated in E1.6).
- [ ] **DMABUF Streaming**: Verification with `v4l2-ctl --expbuf-device` remains unverified.
- [ ] **Multi-Resolution Sustained Endurance**: Long-duration (>30 minute) endurance capture at 720p, 576p, 480p, and 640x480 has not been executed.

### 5. Future Investigation & Cleanup (Post E1.9-S7)
- [x] Implement and execute the Phase E1.9 passive diagnostic instrumentation (`E1.9-S1..S4`) and consolidated S6-A.2 parser synchronization architecture (`S6-B`).
- [x] Remove temporary `u2-e1.9-s1-passive-telemetry.patch` instrumentation hooks (`e19_*`) cleanly in **S7-A** (`0` remaining `e19` references, `-4,482 B` `.text`, `checkpatch.pl --strict` `0/0/0`).
- [ ] Determine whether Cypress FX3 Bulk IN EP 0x83 FIFO can be safely flushed via `usb_clear_halt()` at STREAMOFF (if ever needed beyond host S6-B synchronization).
- [x] Remediate pre-existing `v4l2-compliance` U2-B02 / S7-E findings (**U2 / E1.9-S8 Complete — `57/57 PASS, 0 FAIL, 1 WARN`**): `REM-B02-002` filtered in `gc550_vidioc_enum_dv_timings()` (`15` timings), `COMP-S7E-001` fixed by validating timings and returning `0` on identical-timing no-ops before `vb2_is_busy()` in `gc550_vidioc_s_dv_timings()`, and `COMP-S7E-002` event subscription wired (`v4l2_src_change_event_subscribe` / `v4l2_event_unsubscribe`; `V4L2_CID_DV_RX_POWER_PRESENT` warning retained intentionally).
- [ ] Measure total frame periods (in 16 KiB blocks) and swapped-mode behavior for `720p`, `576p`, `480p`, and `640x480` when a multi-mode HDMI signal generator is attached, plus active-audio lip-sync measurement and DMABUF (`--expbuf-device`) compliance.

### 6. Potential Upstream-Readiness Work
- [x] **Evaluate minimal cold-bootstrap subset reduction (Phase 2C6D & 2C6E Complete)**: Reduced register table from 6,576 steps (53,146 B) to 2,615 steps (21,458 B, -60.2% operations), accelerating cold bootstrap to 1.15 s with verified 1080p60 video and 48 kHz stereo audio capture. See [`docs/PHASE2C6E-FINAL-REPORT.md`](docs/PHASE2C6E-FINAL-REPORT.md).
- [ ] Dynamic frame interval detection based on ADV7604 TMDS / vertical frequency measurements.
- [ ] Full Linux Media Subsystem checkpatch and API compliance review.

### 7. Phase 2C5D – Media Controller, DV Timings & Register Provenance — COMPLETE
- [x] **Media Controller Topology (`subdev_mode=1`)**: Registered `/dev/mediaX` media device exposing `adv7604` and `adv7511` subdevices with immutable link `adv7604:6 -> "AVerMedia GC550":0 [ENABLED,IMMUTABLE]`.
- [x] **V4L2 DV Timings IOCTL Implementation**: Implemented `vidioc_g_dv_timings`, `vidioc_s_dv_timings`, `vidioc_query_dv_timings`, `vidioc_enum_dv_timings`, and `vidioc_dv_timings_cap` in `gc550-video.c`.
- [x] **Subdevice Pad Format Synchronization**: Pad 6 format dynamically synchronizes with capture node geometry.
- [x] **Multi-Resolution Hardware Capture (Phase 2C5D-A)**: Four broadcast resolutions (1080p60, 720p60, 576p50, 480p60) verified on bare-metal Titan (0 desyncs, 0 URB errors, `swap_mode=0`, broadcast luma $Y \in [16..235]$, 0.00% white saturation).
- [x] **S_DV_TIMINGS Hardware Experiment (Phase 2C5D-B)**: Verified explicit `v4l2-ctl --set-dv-bt-timings query` from 480p to 1080p60; TMDS locked (`CP[0xff] = 0x08`), BGR bus order (`IO[0x04] = 0x42`) and SDR mode (`IO[0x03] = 0x80`) preserved; simultaneous video/audio verified.
- [x] **Exhaustive Bootstrap Register Provenance Audit**: Parsed all 6,576 operations in `gc550_init_blob`. Confirmed cold bootstrap values `IO[0x00]=0x08`, `IO[0x01]=0x06`, `CP[0x91]=0x50`. Explained `v4l2-ctl` automatic timing negotiation and proved that 2C5D-B pre-measurement retained the valid 480p timing from 2C5D-A. See [`docs/ADV7604-HARDWARE-LIFECYCLE.md`](docs/ADV7604-HARDWARE-LIFECYCLE.md).

---

## Audio Transport & Sample-Rate Investigation (`44.1 kHz` / `48 kHz` / `32 kHz`) — Complete

Hardware investigation (Phases B2, C1–C3, D1, D2.1, and D2.2.7) concluded. Confirmed that [`kernel/gc550-audio.c`](kernel/gc550-audio.c) correctly implements a fixed `48 kHz` stereo `S16_LE` (`SNDRV_PCM_RATE_48000`) ALSA capture interface. The GC550 hardware delivers a continuous `48 kHz` audio stream over USB bulk EP 0x83 regardless of whether the incoming HDMI audio is `48 kHz` or `44.1 kHz`. Dynamic ALSA sample-rate switching is therefore unnecessary and unsupported by the hardware capture stream. See [`docs/GC550-REVERSE-ENGINEERING.md`](docs/GC550-REVERSE-ENGINEERING.md) (Sections F.4, F.5, F.6, and G) for complete documentation.

### 1. Verified Hardware Observations (Phases B2, C1, C2, and C3 on Titan; Analyzed in Phase D1)
- [x] **ADV7604 Channel-Status Verification (`IO[0x65]` & `HDMI[0x39]`)**:
  - Verified on Titan (`1080p60` from Raspberry Pi 3B): `ADV7604 IO[0x65]` bit 7 (`CS_DATA_VALID_RAW`) and `HDMI[0x39]` bits `3:0` (`CS_DATA` sampling frequency) reported invalid/idle during no-audio capture (`B2`: `IO[0x65]=0x40`, `HDMI[0x39]=0x00`), valid `48,000 Hz` in `C1` (`IO[0x65]=0x82`, `HDMI[0x39]=0x02`), and valid `44,100 Hz` in `C3` when the Pi hardware ran at `44,100 Hz` with explicit `AES3=0x00` channel-status metadata (`IO[0x65]=0x82`, `HDMI[0x39]=0x00`). (`C2` ran at `44,100 Hz` with incorrect default `AES3=0x02` metadata and is not a valid `44.1 kHz` receiver verification.)
- [x] **Fixed USB Audio Payload Byte Rate (`~3,200` B/frame / `~192,000` B/s at `1080p60`)**:
  - Measured `parser.audio_bytes` during Phases B2 and C1–C3 (with the GC550 ALSA PCM device closed; `parser.audio_bytes` counts only the payload bytes declared by the 4-byte big-endian length header after `00 FF FF 58`, excluding the marker, length field, and trailing `AA 55 55 AA` filler):
    - `B2` (no active HDMI audio, `300` frames): `959,984` bytes
    - `C1` (`48 kHz`, valid channel status, `3,600` frames): `11,523,052` bytes
    - `C2` (`44.1 kHz` source, incorrect channel-status metadata, `3,600` frames): `11,523,044` bytes
    - `C3` (`44.1 kHz`, valid channel status, `3,600` frames): `11,523,036` bytes
  - Both `C1` (`48 kHz`) and `C3` (`44.1 kHz`) produced practically identical USB audio payload totals (`16` bytes difference over `3,600` frames), and `B2` demonstrated continued `~3,200` B/frame payload generation even without valid HDMI audio.

### 2. Verified Hardware Capture & Signal Analysis (Phases D2.1 & D2.2.7 on Titan)
- [x] **Fixed 48 kHz Stereo S16_LE Capture Under Both HDMI Input Conditions**:
  - Controlled 30-second ALSA captures (`arecord -D hw:3,0 -f S16_LE -c 2 -r 48000`) produced exactly `5,760,000` bytes each (`1,440,000` audio frames) with exit code 0 and zero parser desyncs:
    - **D2 Condition 1 (`48 kHz` HDMI input, `AES3=0x02`)**: Captured to `/tmp/gc550_d2_48k_raw_retry.pcm` (`5,760,000` bytes).
    - **D2 Condition 2 (`44.1 kHz` HDMI input, `AES3=0x00`)**: Captured to `/tmp/gc550_d2_44k1_raw.pcm` (`5,760,000` bytes).
- [x] **ADV7604 Input Rate Reporting Preserved & Verified**:
  - `gc550_log_signal_status()` correctly read and reported the incoming HDMI rate via `IO[0x65]` and `HDMI[0x39]` (`48000 Hz` in D2 Condition 1, `44100 Hz` in D2 Condition 2) while the ALSA capture interface operated at fixed `48,000 Hz`.
- [x] **Audio Transport Continuity & Duplicate Characterization**:
  - **Continuity**: No audio discontinuities or transport repetitions were detected in the analyzed 30-second captures (`0` cycle length anomalies `> 0.5 samples` across all `30,000` sine cycles in both conditions).
  - **Duplicates**: Duplicate samples occurred exclusively at peak apex turning points (`|s| >= 22,900 LSB`), matching the integer quantization of the scaled continuous sine model (`180/180` matches in D2 Condition 1, `165/165` matches in D2 Condition 2). Zero slope repetitions and zero zero-crossing duplicates were observed.
- [x] **Observed Upstream Rate Conversion**:
  - The GC550 capture pipeline delivers a continuous `48 kHz` stereo `S16_LE` stream when fed a `44.1 kHz` HDMI source. The driver performs no host-side resampling and passes demultiplexed payload bytes directly to ALSA ring buffers. Rate conversion upstream of the host ALSA interface is empirically supported by the preserved recordings, while the exact internal silicon component and conversion location (ADV7604 internal processing, an on-board DSP, or Cypress FX3 firmware) remain unknown.
- [x] **Separation of Observations from Unproven Hypotheses**:
  - In D2 Condition 1, continuous sine-model residual is `5.460 LSB RMS` with residual spectral peaks at `996.00`, `998.40`, and `1003.20 Hz` (`~2.95 LSB`, `-77.82 dBc`). In D2 Condition 2, continuous residual is `0.511 LSB RMS` with residual peaks suppressed to `0.08 LSB` (`-109.18 dBc`).
  - Hypotheses attributing D2 Condition 1 residual spectral peaks to ADV7604 HDMI ACR PLL tracking jitter or D2 Condition 2 residual suppression to rate-converter FIFO decoupling are **unproven**.
- [x] **Driver Architecture Decision**:
  - Because the hardware capture stream is consistently `48 kHz` stereo `S16_LE` across both `48 kHz` and `44.1 kHz` HDMI inputs, dynamic ALSA rate switching logic is unnecessary and unsupported by the hardware stream. Fixed `48 kHz` ALSA capture in [`kernel/gc550-audio.c`](kernel/gc550-audio.c) is the permanent hardware abstraction.


---

## `v0.1.3` Multi-Resolution Capture

- [x] Expose YUYV sizes `1920x1080`, `1280x720`, `720x576`, `720x480`, and `640x480` in V4L2.
- [x] Use the selected V4L2 `sizeimage` for parser acceptance, copy bounds, short-tail fill, and buffer payload size. Preserve the protocol-derived ±16 KiB span window.
- [x] Test on Niri with a Raspberry Pi 3B. Isolated V4L2 captures delivered exact expected spans: 1080p60 `4,147,200` bytes (120 frames), 720p60 `1,843,200` (120), 576p50 `829,440` (100), 480p59.94 `691,200` (100), and 640x480p60 `614,400` (100). All reported zero parser desyncs.
- [x] Verify OBS capture at each lower size after manually matching the source format to the input resolution.
- [ ] Report the input's actual frame interval through V4L2. The current interval enumeration reports 60 fps for every size; a 576p50 source was observed at about 50 fps while OBS was configured for 60 fps.
- [ ] Detect HDMI timing changes and notify V4L2 consumers so applications that support source-change events can update their format automatically. OBS did not change its configured capture size when the Pi's HDMI mode changed; the source had to be updated manually.

---

## Other Future Enhancements
- [ ] **URB Chunk Size Latency Tuning (`GC550_URB_BUF_SIZE`: `512 KiB` → `128 KiB`)**:
  - A 1080p frame period (`4,161,536` bytes = `254 × 16 KiB`) is not an exact multiple of `512 KiB` (`32 × 16 KiB`), so the `512 KiB` URB containing a frame's `EAV` marker can wait up to `~1.5–2.5 ms` into the next frame before completing. Reducing `GC550_URB_BUF_SIZE` to `128 KiB` (with `16` or `32` URBs) can shave `~2 ms` off `vb2_buffer_done()` delivery to catch the current 60 Hz display VSync (`~33 ms` / 2-frame glass-to-glass latency).
- [ ] **Periodic Background Status Polling (`struct delayed_work`)**:
  - Poll `ADV7604` status registers every ~200–500 ms when idle/streaming to detect HDMI hot-plug, resolution changes, or HDCP state changes dynamically.
- [ ] **Synthesized "No Signal" / "HDCP Protected" Frame Generator**:
  - When `ADV7604` reports no HDMI cable or HDCP encryption, emit a solid Rec. 709 black/status frame at 60 Hz into `vb2` buffers so V4L2 consumers (like OBS) don't stall waiting for `DQBUF`.

---

## Long-Term Goal: Distribution & Mainline Linux Kernel (`linux-media`) Upstreaming

### Phase 1: Distribution & DKMS Packaging
- [x] **Phase 2C6A – DKMS Architecture & Modernized Installer**:
  - Standardized DKMS package name as `gc550` with source tree at `/usr/src/gc550-<version>`.
  - Refactored `install.sh` to provide automated preflight checking (`--check`), strict 12-file source isolation (excluding non-code and private docs), and non-destructive active module detection.
  - Implemented standalone idempotent `uninstall.sh`.
  - Verified local DKMS build, signing, and installation on CachyOS `7.3.4-1-cachyos` (Clang/LLVM).
- [ ] **Publish `avermedia-gc550-dkms` to the AUR**:
  - Adapt the existing [`PKGBUILD`](PKGBUILD) to fetch tagged releases (or `-git` HEAD) from `https://github.com/GengarTV/LGXgc550-KernelModule` so Arch Linux, CachyOS, EndeavourOS, and Manjaro users can install the driver directly via `paru -S avermedia-gc550-dkms` or `yay -S avermedia-gc550-dkms`.

### Phase 2: Mainline Linux Kernel Submission (`drivers/media/usb/gc550/`)
Target subsystem: **Linux Media Subsystem (`linux-media@vger.kernel.org`)**, maintained by Hans Verkuil (V4L2) and Mauro Carvalho Chehab.

- [x] **1. License Alignment (Dual-License: GPL-2.0-only OR MIT)**:
  - Upstream reference project `ChrisAJS/lgx2userspace` is MIT licensed (permissive).
  - Original project code authored by Øystein Lie is dual-licensed under `GPL-2.0-only OR MIT`, providing both GPL-2.0 compatibility for Linux kernel inclusion and permissive MIT licensing for downstream users.
  - Driver declares `MODULE_LICENSE("Dual MIT/GPL")` in `kernel/gc550-core.c`. Complete licensing details documented in [`LICENSES.md`](LICENSES.md).
- [x] **2. Pass `v4l2-compliance -s` with Zero Failures**:
  - Verified on Titan (`7.3.3-1-cachyos`, Clang/LLVM `W=1`, `srcversion: 27D8CAC60C62239C91B8BFC`):
    - Non-streaming: `48/48` succeeded (`0` failures).
    - Streaming (`-s 1`): `57/57` succeeded (`0` failures, `0` warnings).
    - Passed: `read/write`, `MMAP (no poll / select / epoll, REQBUFS & CREATE_BUFS)`, `USERPTR (no poll & select)`.
    - DMABUF was not tested because no `--expbuf-device` was specified.
    - Centralized buffer completion helper (`gc550_finish_buffer`) ensures monotonic timestamps (`ktime_get_ns()`) and frame sequence numbering across both DONE and ERROR states.
    - Buffer reservation locked to SAV boundary (`video_pos == 0`); mid-frame buffer attachment eliminated.
    - Validated `vb2_plane_vaddr` check in `gc550_buf_prepare()`.
- [x] **3. Trim Redundant Polling Loops from `gc550-regtables.h` (Phase 2C6D & 2C6E Complete)**:
  - Phase 2C6D implemented the audited conservative removal manifest (`manifest_option2_corrected_proposal.json`), reducing the register table from 6,576 operations (53,146 bytes) to 2,615 operations (21,458 bytes, -60.23% operations, -59.62% bytes).
  - All 99 transition readbacks, essential W1C clear operations, and active configurations were preserved.
  - Phase 2C6E validated cold bootstrap (measured 1,145.65 ms vs historical ~3.3 s baseline), 1080p60 video streaming (120 consecutive frames, 0 desyncs, 0 URB errors, 0 dropped frames, native 1:1 visual confirmation), and direct ALSA hardware audio capture (48 kHz stereo S16_LE, 10.0 s, 0 XRUNs). Full details documented in [`docs/PHASE2C6E-FINAL-REPORT.md`](docs/PHASE2C6E-FINAL-REPORT.md).
- [ ] **4. Pass `scripts/checkpatch.pl --strict`**:
  - Verify zero style warnings against the target `media_stage` kernel tree before submitting the `[PATCH 0/2] media: usb: gc550: Add AVerMedia Live Gamer Extreme (GC550) driver` series to `linux-media@vger.kernel.org`.

---

## Upstream Remediation & Investigation Progress (U2-B01..U2-B03, U2 / E1.9) & Consolidated Findings Registry

*Previous commit: `061d7d88a11e59494703386b0a37944e047c83bd` (`0.6.0`). Version `0.7.0` integrates the clean **S6-B** SAV-anchored parser synchronization architecture (**S7-A** telemetry cleanup), **U2 / E1.9-S8** `57/57` V4L2 compliance remediations (`REM-B02-002`, `COMP-S7E-001`, `COMP-S7E-002`), and **S9** installer/documentation alignment (upstream `linux-media` preparation baseline; future API modernizations targeting `0.8.0`/`0.9.0`). Detailed execution records are archived externally under `~/Projects/AGY Documentation/`.*

### Milestone Verification Matrix

| Milestone | Scope | Verification Status | Evidence / Notes |
| :--- | :--- | :--- | :--- |
| **U2-B01 (S1, S2, S3)** | Symbolic Class 1 board register definitions, 27-stage dispatch decoupling, compacted 20,082-byte `gc550_init_blob` (`2,615` equivalent ops) | **Implemented, Build Verified, Static Equivalence Verified, Hardware Verified (S3 Gate 2 PASS)** | S3 artifact (`srcversion: F322D907D7325C1D83A468C`, `subdev_mode=1`) passed cold bootstrap (`1,146.62 ms`), 5 resolution gates (C1–C5), and 5-minute 1080p60 + 48 kHz audio stress test on Titan (`7.3.5-2-cachyos`). |
| **U2-B02-S0** | Read-only dual-mode / Media Controller architecture assessment | **Completed (Static Audit Verified)** | Established remaining remediation scope on top of cumulative U2-B01 baseline. |
| **U2-B02-S1** | Removal of `subdev_mode` parameter and legacy standalone `subdev_mode=0` branches; unconditional unified subdevice architecture | **Implemented, Build Verified, Hardware Verified (Gate 2 Phases B–E PASS)** | Loaded without parameters (`0` module parameters, `/sys/module/gc550/parameters` absent). |
| **U2-B02-S2** | ADV7511 post-probe `s_power(1)`, immutable Media Controller fan-out link (`adv7604:6 -> adv7511-v4l2:0`), DV timing ioctl pad validation | **Implemented, Build Verified, Independently Audited, Hardware Verified (Gate 2 Phases B–E PASS)** | Independent static audit completed (`0` BLOCKER / `0` HIGH). Verified on live hardware in U2-B02-S3 Gate 2 Phases B–E (`srcversion: 89F85911AAB5DAEF764B8EF`). |
| **U2-B02-S3 Gate 2 (Phases B, C, D, E)** | Physical hardware validation of unified U2-B02 artifact (`89F85911AAB5DAEF764B8EF`) on Titan (`7.3.5-2-cachyos`) | **Hardware Verified (Phases B, C, D & E PASS — Accepted)** | **Phase B:** Parameter-free load, unconditional subdevs, `adv7511-v4l2: power on`. **Phase C:** 3 entities, 2 `[ENABLED,IMMUTABLE]` links, `0` orphans. **Phase D:** Live `1920x1080p60` lock, pad `0` vs non-zero `-EINVAL` verified, `REM-B02-002` empirically confirmed. **Phase E:** Single `1920x1080p60 YUYV` `1:1` `mpv` capture approved (`"Looks perfect"`), `6,685` frames, `0` desyncs, `0` swap events, `0` USB/I2C/V4L2/parser errors, clean teardown. |
| **U2-B03 (S0, S1, S2, S3)** | Complete removal of custom `GC550_DIAG` subsystem (`kernel/gc550-diag.[ch]`, 20 MiB probe allocation, 45 `#ifdef` blocks, custom debugfs); replaced with 6 `dev_dbg_ratelimited()` anomaly sites and `VIDIOC_LOG_STATUS` stream summary; direct `urb->context = dev` wiring; 10-file DKMS manifests | **Implemented, Build Verified (`W=1`), Independently Audited (`ACCEPTED WITH FINDINGS`), Hardware Validated (S3 Gate 2 `ACCEPTED`)** | Artifact `srcversion: 2CC7B9DF54D327C29B960DF` (`SHA-256: 45a00af8181b3c9bb22ced6ba08993ae03a98aca7205c7c64e154f48651e48e3`, `0` params, `coresize: 94,208 B`) passed parameter-free probe (warm reuse `Main[0x41]=0x10`), Media Controller graph, `VIDIOC_LOG_STATUS` summary, and controlled `1920x1080p60 YUYV` video-only capture (`~62.4 s`, `3,743` frames, `desyncs=0`, `swap_mode=0`, `0` errors, operator visual checkpoint `"looking good"`, clean teardown `refcnt=1`) on Titan (`7.3.5-2-cachyos`). |
| **U2-B02 / U2-B03 Remaining Test Coverage** | Multi-resolution capture (`720p`/`576p`/`480p`/`640x480`), ALSA audio capture, combined A/V validation, OBS, stress test, cold USB power-cycle bootstrap replay, `v4l2-compliance` re-run, other kernels/hardware | **Not Tested** | Not included in U2-B02-S3, U2-B03-S3, or E1.9-S6-B authorizations. |
| **U2 / E1.9 (S0–S6-B)** | Passive restart telemetry (`S1..S4`) + S6-A.2 SAV-anchored 3-state parser synchronization (`GC550_SYNC_ACQUIRE`/`NORMAL`/`SWAPPED`, arbitrary `pair_anchor_mod32k`, `16 KiB` slicing, `rel_32k` alignment-tail discard, `bad_frame_streak >= 2` exit, C1–C5 resets) | **Implemented, Build Verified (`W=1`), Offline Replay Verified (`14/14`), Titan 3-Cycle `1080p60` Verified (`desyncs=0`)** | `7.3.6-3-cachyos` (`clang 23.1.5` ThinLTO), `srcversion: 8D343CEB7AB71312AEAF3AB` (`SHA-256: 21041e27...`). Replay `RV-01`..`RV-12`: `14/14 PASS` vs `6/14` S1 baseline. Titan Cycles 1–3 (`120` frames each, `60.03`/`59.93`/`60.03 fps`, `desyncs=0`, `swap=0`). Live swap trigger & non-`1080p` swap parity remain untested on hardware. |
| **U2 / E1.9-S7 (A–F)** | Removal of temporary E1.9-S1 telemetry, clean `W=1`/`checkpatch` build, cleaned replay (`14/14`), `1080p60` multi-res check, concurrent V4L2+ALSA, `v4l2-compliance 1.32.0` | **Cleaned, Build & Replay Verified (`14/14`), Titan `1080p60` + Concurrent A/V Verified; `v4l2-compliance` Identified Pre-Existing `REM-B02-002` + DV/Event Failures (`46/57`)** | `srcversion: 1990034AFABF5C45A619332`, `SHA-256: 4a789aa6...`, `checkpatch.pl --strict`: `0/0/0`. S7-C: `1080p60` `2×120` frames (`60.02 fps`, `desyncs=0`; `720p`/`576p`/`480p`/`640x480` unavailable on fixed input source). S7-D: `300` video + `3.0 s` `48 kHz` PCM (`0` XRUNs, silent input). S7-E: `46/57` passed (`11` pre-existing DV timing / `-EBUSY` same-timing / event failures). |
| **U2 / E1.9-S8** | Targeted V4L2 compliance audit & remediation (`REM-B02-002`, `COMP-S7E-001`, `COMP-S7E-002`) | **Implemented, Build & Checkpatch Verified (`0/0/0`), Offline Replay Verified (`14/14`), Hardware `v4l2-compliance 1.32.0` (`-s 60`) `57/57` Verified** | `srcversion: DEACE31ECDCB51A2F174817`, `SHA-256: 47a8c4ec...`, `W=1` `0/0`, `checkpatch.pl --strict` `0/0/0` (cumulative `654` lines), offline replay `14/14 PASS`. Enumerated DV timings filtered to `15` mutually valid modes (`indices 0..14`). `v4l2-compliance -s 60` improved from `46/57` (`11 FAIL`) to **`57/57 Succeeded, 0 Failed, 1 Warning`** (`V4L2_CID_DV_RX_POWER_PRESENT` retained intentionally), plus `120`-frame `1080p60` restore sanity capture (`59.92 fps`, `desyncs=0, swap=0`). |
| **U2 / E1.9-S9 & S10 (`0.7.0`)** | Release Candidate audit, `install.sh` `subdev_mode` fix, version bump (`0.6.0` $\rightarrow$ `0.7.0`), GitHub release tag, DKMS install | **Released (`0.7.0` / Upstream-Preparation Baseline)** | S9 verified kernel/V4L2/ALSA/USB lifecycle + whole-file `checkpatch.pl --strict` (`0` errors/`0` warnings), fixed `install.sh` & doc scope notes, and set `0.7.0` across `kernel/gc550.h`, `dkms.conf`, `PKGBUILD`, `uninstall.sh`, `README.md`, and `CHANGELOG.md`. *(Next upstream-prep steps: `0.8.0` kernel API cleanup + DMABUF/multires hardware checks, `0.9.0` `linux-media` RFC series.)* |

### Open, Remediated & Deferred Findings Registry

| Finding ID | Severity | Status | Description |
| :--- | :---: | :--- | :--- |
| **REM-B01-001** | **LOW** | Open / Deferred (Static Audit) | Stage 11 naming mismatch (`adv_edid_hdmi_maps`) versus actual target I2C slave `0x4a`. |
| **REM-B02-002** | **MEDIUM** | **Remediated in U2 / E1.9-S8 (Hardware Verified)** | Filtered `VIDIOC_ENUM_DV_TIMINGS` (and `VIDIOC_S_DV_TIMINGS` via `v4l2_valid_dv_timings()`) through `gc550_check_dv_timings()` while respecting `adv7604` exceptions, eliminating the `73` vs `15` timing mismatch. |
| **REM-B02-003** | **LOW** | Open / Deferred — **Observed** (Gate 2 Phase D) | `VIDIOC_ENUMINPUT` does not query `adv7604` `g_input_status` (`inp->status` unconditionally `0`). |
| **REM-B02-004** | **MEDIUM** | Open / Deferred — **Observed** (Gate 2 Phase B) | Lifecycle/teardown behavior involving `adv7511_remove()` and disconnected-state I2C suppression (`gc550_disconnect()` sets `dev->disconnected = true` before `i2c_del_adapter()`, causing `-ENODEV` I2C errors from `adv7511_remove()` during `rmmod`). |
| **REM-B02-005** | **LOW** | Open / Deferred (Static Audit) | Comment/code alignment regarding `s_power(1)` return behavior. |
| **REM-B02-006** | **LOW** | Open / Deferred (Static Audit) | `ADV7511 Main[0xA1]` versus `Main[0x41]` power-state observation. |
| **REM-B03-001** | **HIGH** | **Remediated — Hardware Validated (U2-B03-S1/S2/S3 Gate 2 `ACCEPTED`)** | Custom `GC550_DIAG` subsystem completely removed (`-1,441` LOC, `-20 MiB` probe allocation, `0` debugfs/ring-buffer code); replaced with minimal `dev_dbg_ratelimited()` logging and `VIDIOC_LOG_STATUS` stream summary. |
| **AUD-U2-B03-S2-001** | **LOW** | **Mitigated in U2 / E1.9-S6-B** *(Pending S1 cleanup & audit closure)* | Unlocked reads of `dev->parser.*` counters in `gc550_vidioc_log_status()` replaced with `READ_ONCE()` paired with `WRITE_ONCE()` updates in `kernel/gc550-video.c` (S6-B); formal audit closure still pending. |
| **AUD-U2-B03-S2-002** | **LOW** | Open / Deferred (U2-B03-S2 Independent Audit) | `gc550_vidioc_log_status()` uses `dev_info()` rather than `v4l2_info()`. |
| **REM-B04-001** | **HIGH** | Open / Deferred (Static Audit) | Stale patch files under `docs/patches/`. |
| **REM-B05-001** | **MEDIUM** | Open / Deferred (Static Audit) | Register table comments, provenance, and documentation consistency. |
| **COMP-S7E-001** | **MEDIUM** | **Remediated in U2 / E1.9-S8 (Hardware Verified)** | Reordered `gc550_vidioc_s_dv_timings()` to validate timings first (`-EINVAL`), return `0` on identical-timing + matching-`pix_fmt` no-ops second, and check `vb2_is_busy()` (`-EBUSY`) third, resolving `testCanSetSameTimings()` and all `8` MMAP/USERPTR compliance streaming tests. |
| **COMP-S7E-002** | **LOW** | **Partially Remediated / Intentionally Scoped in U2 / E1.9-S8** | Wired `v4l2_src_change_event_subscribe` and `v4l2_event_unsubscribe` in `gc550_ioctl_ops` (`VIDIOC_(UN)SUBSCRIBE_EVENT/DQEVENT` no longer fails in `v4l2-compliance`); `V4L2_CID_DV_RX_POWER_PRESENT` warning intentionally retained (no async IRQ line [`ADV76XX_INT1_CONFIG_DISABLED`] and subdevice controls kept separate from `/dev/videoX`). |

Next engineering milestone: **0.8.0** (upstream kernel-API modernization & multi-resolution/DMABUF hardware checks) $\rightarrow$ **0.9.0** (`linux-media` RFC submission).
