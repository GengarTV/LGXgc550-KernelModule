# Driver Architecture & Hardware Pipeline (`gc550.ko`)

This document provides a deep architectural overview of the **AVerMedia Live Gamer Extreme (GC550)** Linux kernel module (`gc550.ko`).

---

## 1. High-Level System Architecture

Rather than relying on a userspace daemon (`libusb`), virtual v4l2loopback nodes, or virtual audio sinks, `gc550.ko` integrates directly into the core Linux kernel media, sound, and USB subsystems:

```
 +------------------------------------------------------------------------+
 |                          Userspace Applications                        |
 |            (OBS Studio, mpv, FFmpeg, PipeWire, PulseAudio)             |
 +-----------------------------------+------------------------------------+
                                     |
                                     v
       +-----------------------------+-----------------------------+
       |                  Linux Kernel Subsystems                  |
       |  +--------------------------+  +-----------------------+  |
       |  |  V4L2 Video Subsystem    |  |     ALSA Subsystem    |  |
       |  |   (/dev/avermedia-gc550) |  |   (hw:GC550Audio,0)   |  |
       |  +-------------+------------+  +-----------+-----------+  |
       |                |                           |              |
       |  +-------------v---------------------------v-----------+  |
       |  |                gc550.ko Driver Core                 |  |
       |  |  - Stream Parser (SAV/EAV/Audio Demux)              |  |
       |  |  - 16 KiB FX3 DMA Swap Reorderer                    |  |
       |  |  - Unified Media Controller Graph & DV Timings       |  |
       |  |  - FX3 USB-to-I2C Bridge & Safe Bootstrap           |  |
       |  +--------------------------+--------------------------+  |
       |                             |                             |
       |                             v                             |
       |  +-----------------------------------------------------+  |
       |  |                 USB Core (usbcore / xHCI)           |  |
       |  +--------------------------+--------------------------+  |
       +-----------------------------|-----------------------------+
                                     | USB 3.0 SuperSpeed (5 Gbps)
                                     v
 +-----------------------------------+------------------------------------+
 |                      AVerMedia GC550 Hardware                          |
 |  +---------------+  +---------------+  +--------------+  +----------+  |
 |  |  Cypress FX3  |  |   ADV7604     |  |   ADV7511    |  | Lattice  |  |
 |  | USB 3.0 + I2C |  |  (HDMI RX)    |  |  (HDMI TX)   |  | ECP3 FPGA|  |
 |  +---------------+  +---------------+  +--------------+  +----------+  |
 +------------------------------------------------------------------------+
```

---

## 2. V4L2 Video Capture Engine (`gc550-video.c`)

### 2.1 Buffer Management & Memory Model
- **Streaming Framework:** Built on `videobuf2-vmalloc` with standard memory mapping (`V4L2_MEMORY_MMAP`) and user pointer (`V4L2_MEMORY_USERPTR`) support.
- **SAV-Locked Reservation:** Incoming USB video bytes are accumulated into active frame buffers only after detecting a valid `SAV` marker (`00 FF FF C0`). Buffers are never reserved mid-frame, eliminating partial-frame tearing during startup or mode switches.
- **Monotonic Frame Sequence & Timestamps:** Timestamps are captured with `ktime_get_ns()` immediately upon `EAV` marker arrival (`gc550_finish_buffer()`), ensuring zero jitter in downstream OBS video pacing.

### 2.2 Supported Capture Sizes
The driver exposes five discrete capture sizes in `gc550_frame_sizes[]`:
- `1920×1080` (1080p) — `sizeimage = 4,147,200 bytes`
- `1280×720` (720p) — `sizeimage = 1,843,200 bytes`
- `720×576` (576p PAL) — `sizeimage = 829,440 bytes`
- `720×480` (480p NTSC) — `sizeimage = 691,200 bytes`
- `640×480` (VGA) — `sizeimage = 614,400 bytes`

### 2.3 Tail Fill & Short-Frame Protection
If a frame span completes with slightly fewer bytes than the nominal `sizeimage` (within the protocol-allowed ±16 KiB tolerance), the driver fills the remainder with neutral black (`Y=16, U=128, Y=16, V=128`), preventing stale video data from leaking into userspace buffers.

---

## 3. ALSA HDMI Audio Capture Engine (`gc550-audio.c`)

The GC550 multiplexes embedded HDMI LPCM audio directly into the primary USB 3.0 Bulk stream (`EP 0x83 IN`):
- **Audio Framing Marker:** Audio payloads are delimited by `00 FF FF 58` followed by a 4-byte big-endian length header.
- **Audio Format:** 2-channel, 16-bit Little-Endian (`S16_LE`) uncompressed PCM sampled at `48,000 Hz`.
- **Zero-Copy Ring Buffer Delivery:** When `gc550-video.c` encounters an audio packet during video demultiplexing, it hands the raw PCM payload to `gc550_audio_push_samples()`, which copies directly into the ALSA runtime DMA ring buffer and calls `snd_pcm_period_elapsed()`.
- **Desktop Stack Integration:** Appears as a native sound card (`hw:GC550Audio,0`), immediately auto-discovered by PipeWire, PulseAudio, and ALSA without requiring loopback cables or virtual routing daemons.

---

## 4. Unified Media Controller & V4L2 Subdevice Architecture

`gc550.ko` uses a single, unconditional V4L2 subdevice and Media Controller architecture (the legacy `subdev_mode` parameter and standalone mode were removed in U2-B02-S1). On USB probe, the driver registers a `/dev/mediaX` device and binds the GC550 video capture node with upstream in-tree I2C subdevice drivers (`adv7604` and `adv7511-v4l2`):

```text
 +------------------------------------------------------------------------+
 |                       Media Controller Topology                        |
 |                                                                        |
 |   +---------------------+  Pad 6 (SOURCE)  [ENABLED,IMMUTABLE]         |
 |   |   adv7604 13-0020   +========================> +-----------------+ |
 |   |   (HDMI Receiver)   |                          | AVerMedia GC550 | |
 |   |   pad0..pad5: SINK  |                          |  (/dev/videoX)  | |
 |   |   pad6: SOURCE      +----+                     |   pad0: SINK    | |
 |   +---------------------+    |                     +-----------------+ |
 |                              | [ENABLED,IMMUTABLE]                     |
 |                              | ("adv7604":6 -> "adv7511-v4l2":0)       |
 |                              v                                         |
 |                    +-----------------------+                           |
 |                    | adv7511-v4l2 13-003d  |                           |
 |                    | (HDMI TX Passthrough) |                           |
 |                    |      pad0: SINK       |                           |
 |                    +-----------------------+                           |
 +------------------------------------------------------------------------+
```

### 4.1 Subdevice Integration & Compliance Features (U2-B02-S1/S2)
- **Complete Fan-Out Topology (Hardware Verified, Gate 2 Phase C):** `adv7604` Pad 6 (`SOURCE`) fans out via two `[ENABLED,IMMUTABLE]` links to `"AVerMedia GC550":0` (capture path) and `"adv7511-v4l2":0` (HDMI passthrough transmitter), leaving zero orphan entities.
- **ADV7511 Post-Probe Power Restoration (Hardware Verified, Gate 2 Phase B/D):** Because `adv7511_probe()` powers down the transmitter (`Main[0x41] = 0x50`), `gc550_subdev_init()` invokes `v4l2_subdev_call(dev->sd_adv7511, core, s_power, 1)` after subdevice registration to restore `power on` (`Main[0x41] = 0x10`).
- **V4L2 DV Timings Suite, Pad Validation & Source-Change Events (U2-B02 + U2 / E1.9-S8 Verified):** Implements `VIDIOC_G_DV_TIMINGS`, `VIDIOC_S_DV_TIMINGS`, `VIDIOC_QUERY_DV_TIMINGS`, `VIDIOC_ENUM_DV_TIMINGS`, `VIDIOC_DV_TIMINGS_CAP`, and V4L2 source-change event subscription (`v4l2_src_change_event_subscribe` / `v4l2_event_unsubscribe`; `V4L2_CID_DV_RX_POWER_PRESENT` and async `INT1` IRQ generation remain intentionally unwired). Both `gc550_vidioc_enum_dv_timings()` and `gc550_vidioc_dv_timings_cap()` enforce `pad == 0` (`-EINVAL` otherwise). In S8 (`REM-B02-002` + `COMP-S7E-001`), `gc550_vidioc_enum_dv_timings()` filters `adv7604`'s enumerated timings through `gc550_check_dv_timings()` to expose the `15` progressive timings supported by both `adv7604` (excluding `1280x720p30`) and `gc550_frame_sizes[]`, while `gc550_vidioc_s_dv_timings()` validates timings (`-EINVAL`) and returns `0` on identical-timing + matching-geometry no-ops before enforcing `vb2_is_busy()`. `gc550_subdevs_register()` initializes `adv7604` timings to `1920x1080p60` to match the initial `dev->pix_fmt` geometry.
- **Pad Format Propagation:** When timings are negotiated or applied via `VIDIOC_S_DV_TIMINGS`, `gc550.ko` invokes `v4l2_subdev_call(adv7604, pad, set_fmt)` to synchronize ADV7604 Pad 6 format (`code=0x2011`) with the active capture pipeline.
- **Safe Bootstrap Isolation:** The bootstrap sequence preserves known-good SDR bus ordering (`ADV7604_BUS_ORDER_BGR`) and ensures DV timing operations leave internal routing untouched.

---

## 5. Hardware Bootstrap & Safe Command Bridge (`gc550-cmd.c`)

The GC550 hardware requires an initial wake-up sequence over the Cypress FX3 USB-to-I2C command bridge (`EP 0x01 OUT` / `EP 0x81 IN`) executed during probe prior to subdevice registration:
- **Command Protocol:** Packets are framed with 8-byte command headers (`0xAA 0x08 ...`) specifying I2C bus targets, write lengths, and register addresses.
- **Modular 27-Stage Initialization Sequence (`U2-B01-S1/S2/S3`):** A 27-stage, 2,615-step sequence in `kernel/gc550-regtables.h` (combining symbolic Class 1 board register operations and a compacted 20,082-byte `gc550_init_blob[]` — reduced from the original 6,576-step / 53,146-byte sequence and the intermediate Phase 2C6D/E 21,458-byte blob) initializes the ADV7604 HDMI receiver (including loading the 1080p60 EDID binary into internal RAM), ADV7511 HDMI transmitter, TLV320AIC3x audio codec, PCA9539A GPIO expander, and Lattice FPGA in `~1.15 s`.
- **AT88SC CryptoMemory Protection:** AVerMedia hardware utilizes an Atmel AT88SC authentication chip. `gc550.ko` strips proprietary authentication handshake replays from the initialization sequence and enforces a hard error (`-EPERM`) in `gc550_cmd_send()` blocking bridge opcodes `0x05..0x07` and `0x09`. This permanently protects the device's physical attempt counters (`0xFF`) from exhaustion or bricking.

---

## 6. Stream Resilience & Desynchronization Recovery

### 6.1 Cross-URB Marker Straddle Tracking
USB 3.0 transfers arrive in 512 KiB URBs. Because HDMI video scanout and audio packets do not align to 512 KiB powers of two, 4-byte marker headers (`00 FF FF C0`, `00 FF FF C1`, `00 FF FF 58`) often span across two adjacent URBs. The parser maintains a 4-stage state machine (`marker_stage`, `saved_marker`) that preserves partial marker bytes across URB boundaries, guaranteeing zero frame corruption at transfer borders.

### 6.2 SAV-Anchored Synchronization, 16 KiB Swap Engine & Diagnostics (U2 / E1.9-S6-B)
During warm restarts, USB transport gaps, or Cypress FX3 ping-pong DMA inversions, adjacent `16 KiB` DMA buffers can swap order or shift phase away from host `512 KiB` URB boundaries (verified on Titan in E1.9-S3-B/S4, where Cycle 2 started its first `SAV` at `3,031,040 B = 185 × 16 KiB` relative to URB 0). The parser synchronization subsystem (`kernel/gc550.h`, `kernel/gc550-video.c`) implements the S6-A.2 consolidated architecture directly over Bulk IN `0x83` URB callbacks (`urb->context = struct gc550_dev *`):

- **Explicit 3-State Synchronization Machine (`enum gc550_sync_state`):**
  - `GC550_SYNC_ACQUIRE`: Initial acquisition and recovery state (`raw_stream_pos` sliced in `<= 16 KiB` logical pass-through steps). Transitions to `GC550_SYNC_NORMAL` on a full-span `valid_span && eav_c0 == sav_b0` frame completion, or to `GC550_SYNC_SWAPPED` on two agreeing pass-through swap votes.
  - `GC550_SYNC_NORMAL`: Zero-copy `16 KiB` pass-through slicing directly from `urb->transfer_buffer` without `pair_buf` staging.
  - `GC550_SYNC_SWAPPED`: Anchor-relative `32 KiB` pairing parameterized by `anchor_valid == true` and 15-bit `pair_anchor_mod32k` (`0..32,767`).
- **Coordinate Domains & Anchor-Invariant Swap Voting:**
  - `raw_stream_pos` counts continuous `urb->status == 0` wire bytes in the active byte epoch without assuming physical FX3 DMA origin alignment.
  - `gc550_sav_raw_anchor()` derives `last_sav_mod32k = (raw_end - 8) & 0x7FFF` exclusively from pass-through slices (`!in_reordered_chunk && raw_end >= 8`), accepting any `mod 32 KiB` offset (including displaced post-gap offsets where `(sav_raw_start & 0x3FFF) != 0`).
  - Two consecutive pass-through frames with `video_pos <= 32,768`, `eav_c0 != sav_b0`, checksum-valid `SAV`/`EAV`, and matching `sav_mod32k` confirm `pair_anchor_mod32k`; disagreement replaces the tentative `vote_anchor_mod32k` (`swap_votes = 1`), and normal frames or frame/checksum errors invalidate tentative votes.
- **Anchor-Relative Pairing, Alignment-Tail Discard & Mid-Pair Re-Check:**
  - On entry to `GC550_SYNC_SWAPPED`, if `pair_pos == 0` and `rel_32k = ((raw_stream_pos & 0x7FFF) + 32768 - pair_anchor_mod32k) & 0x7FFF != 0`, any unaligned alignment tail (`<= 32 KiB - 1`) is discarded with frame abort and parser reset to `GC550_STATE_IDLE` until `rel_32k == 0`.
  - Complete `32 KiB` candidates preserve `pair_pos == rel_32k` across `16 KiB`-multiple URBs, dispatch Half 1 (`pair_buf + 16384`) first with `in_reordered_chunk = true`, re-check `sync_state == GC550_SYNC_SWAPPED && anchor_valid` before dispatching Half 0 (`pair_buf`), and cleanly discard Half 0 if Half 1 exited swapped mode.
- **Asymmetric Swap Exit & Lifecycle Epoch Resets:**
  - Because re-entered normal streams or misaligned pairs manifest as full/oversized `EAV_SPAN_ERR` or bad-frame sequences rather than short `<= 32 KiB` spans, `gc550_parser_note_bad_frame()` tracks `bad_frame_streak` across `EAV_SPAN_ERR`, short swap-span frames, `SAV_CSUM_ERR`, `EAV_CSUM_ERR`, and `UNCLOSED_ABORT`. Valid full-span `eav_c0 == sav_b0` completions reset `bad_frame_streak = 0`; reaching `bad_frame_streak >= 2` calls `gc550_parser_exit_swapped()` to return to `GC550_SYNC_ACQUIRE` while keeping continuous `raw_stream_pos` intact.
  - Epoch-breaking events (`STREAMON`, `STREAMOFF`, non-cancel USB `urb->status != 0`, non-`16 KiB` `status == 0` URB lengths, `VIDIOC_S_FMT`, `VIDIOC_S_DV_TIMINGS`) atomically reset `raw_stream_pos`, invalidate anchors/votes, clear `pair_pos`, and restore `GC550_SYNC_ACQUIRE`.
- **Diagnostics & Status Concurrency:** Reports DMA swap transitions (`anchor=<offset>`) and exits via `dev_info_ratelimited()`, parser anomalies via zero-overhead `dev_dbg_ratelimited()`, and race-safe `READ_ONCE()`/`WRITE_ONCE()` counters via `VIDIOC_LOG_STATUS` and stream-stop summaries (temporary E1.9-S1 restart telemetry hooks were removed cleanly in U2 / E1.9-S7-A).
