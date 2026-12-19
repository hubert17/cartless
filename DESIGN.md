# `cartless` — Architecture & Design Specification

**Description:** OtsDJ / OtsJukeDJ-inspired broadcast playout engine and radio station host in Rust for pure `.opus` M3U/M3U8 playlists—featuring envelope-aware IntelliFade mixing, a faithful OtsDJ Dynamics Processor, 4-rung xHE-AAC fMP4/HLS ABR live streaming to `poordooytify-android`, and a mobile-friendly remote-control Web UI exposed via `cloudflared`.

**GitHub Topics:** `rust`, `audio`, `broadcast`, `radio-automation`, `opus`, `dsp`, `ebur128`, `m3u`, `tauri`, `axum`, `hls`, `xhe-aac`, `abr`

> **Status:** Design specification complete (pre-implementation). This document captures every architectural decision agreed upon before scaffolding code.

---

## 1. Vision, Scope & Ecosystem Role

`cartless` replaces proprietary broadcast containers (such as OtsAV/OtsDJ's `.ots` format) and external streaming servers (such as Icecast) with a single self-hosted station engine built on standard `.opus` (Ogg Opus) files and `.m3u` / `.m3u8` playlists.

### Clear Listener / Control Separation

| Role | Client | Purpose |
| :--- | :--- | :--- |
| **Listeners** | [`poordooytify-android`](https://github.com/hubert17/poordooytify-android) on **Android** (Radio, Android Auto, Chromecast) | Tune directly into live broadcast streams served by `cartless` over HTTP/HLS, with in-stream metadata plus a public Now Playing / artwork API. |
| **Station Operator (Remote Control)** | Responsive, mobile-friendly Web UI (served by `cartless` via Axum, exposed over `cloudflared`, accessed from mobile/desktop browsers) | Status monitoring, basic transport (Play / Pause / Fade Next), playlist switching, IntelliFade tuning, OtsDJ Dynamics Processor controls & presets, and stream/tunnel configuration. |

### Deployment Model

Following the proven **KaraoCraft / YTM-Deck** desktop-host pattern, scoped strictly to **macOS (server host)** and **Android (client)**:

- **macOS Menu-Bar / Tray Host:** **Tauri v2** application targeting **macOS Apple Silicon (`aarch64-apple-darwin`)** only, living in the macOS menu bar / system tray while hosting an embedded **Axum 0.8** web/streaming server and an auto-managed **`cloudflared`** sidecar.
- **Decoupled Audio Core:** All decoding, loudness analysis, IntelliFade mixing, broadcast DSP, and stream encoding live in standalone Rust workspace crates plus a headless `cartless-cli` (including faster-than-real-time offline `render` mode for rapid tuning and regression testing).

### In Scope (v1)

- Pure `.opus` ingestion from standard `.m3u` / `.m3u8` playlists watched inside a configured folder (directly compatible with `ytm-deck`'s output).
- One-time offline perceptual analysis (`ebur128`) cached in a sidecar SQLite database keyed by full-file `BLAKE3` hash (optional portable VorbisComment export).
- Real-time uniform **`48 kHz f32` stereo** IntelliFade mixing engine with zero dead air and no double-fading.
- Faithful **OtsDJ Dynamics Processor** (`Input Gain -> HPF -> Fletcher-Munson -> Gated AGC -> Soft-Knee Wideband Compressor -> Lookahead True-Peak Limiter -> Output Gain`) with all 5 classic presets.
- Direct live streaming via **100% xHE-AAC (USAC) fMP4/HLS ABR** (`/hls/master.m3u8`: `96k Stereo` → `48k Stereo` → `24k Stereo` → `8k Mono`, 2-second aligned segments, idle auto-sleep) targeting **Android 9+ (API 28+)** in `poordooytify-android` (which already bundles `media3-exoplayer-hls` 1.9.2), plus optional local **`cpal`** speaker monitoring. Source library files remain 100% pure `.opus`.
- Split authentication: open (or query-token-gated) listener endpoints alongside `WebAuthGate`-protected admin endpoints (passcode + `HttpOnly` cookie + QR).

### Out of Scope (v1)

- Manual dual-deck DJ console UI / turntable cueing / scratching.
- Beat-matching / time-stretching (OtsAV BeatMorph equivalent).
- External Icecast2 server dependency.
- Progressive HTTP `/stream.opus` or dual streaming protocols (source library stays `.opus`, live stream is 100% xHE-AAC fMP4/HLS).
- Multi-station hosting inside one process (designed for cleanly later via `TrackSource` / `PlayQueue`).

---

## 2. Why Pure `.opus` Simplifies the Audio Engine

Opus natively decodes all streams to **48 kHz** regardless of source sample rate. By requiring pure `.opus` files as inputs, every decoded track enters the mixer as uniform **`48 kHz f32` stereo PCM**—eliminating per-deck sample-rate conversion (SRC), clock drift between decks, and resampling artifacts during crossfades.

> **Channel Normalization Rule:** Opus guarantees 48 kHz, *not* stereo. `cartless-decode` normalizes mono (duplicating L to L/R with -3 dB equal-power pan law or unity match per config) and >2ch multichannel downmixes immediately after decoding so downstream crates strictly handle interleaved stereo `f32`.

---

## 3. Workspace & Repository Architecture

### Directory Layout

```text
cartless/
├── Cargo.toml                  # Rust workspace manifest
├── DESIGN.md                   # This specification
├── crates/
│   ├── cartless-decode/        # Shared Ogg Opus decoder (48 kHz f32 stereo) behind AudioDecoder trait
│   ├── cartless-analyzer/      # EBU R128 loudness, cue-in/out, curves, SQLite cache, optional VorbisComments
│   ├── cartless-mixer/         # TrackSource/PlayQueue, dual-deck rtrb transport, IntelliFade solver
│   ├── cartless-dsp/           # Allocation-free faithful OtsDJ Dynamics Processor + meter snapshots
│   ├── cartless-stream/        # Master clock, 4-rung xHE-AAC ABR encoder pool, fMP4/HLS ring buffer, cpal monitor
│   └── cartless-cli/           # Headless CLI: analyze, render (offline WAV + JSON report), serve/play
├── src-tauri/                  # Tauri v2 tray host, Axum 0.8 server, WebAuthGate, cloudflared sidecar
├── src/                        # Vue 3 + TypeScript + Tailwind v4 + Pinia + Reka UI responsive Web UI
└── tests/                      # Integration tests & golden transition fixtures
```

### Signal Flow & Thread Boundaries

```mermaid
flowchart LR
    M3U["M3U / M3U8 Folder Watcher"] --> Q["TrackSource / PlayQueue"]
    Q --> AN["cartless-analyzer (Offline EBU R128 + SQLite)"]
    Q --> D1["Deck A Decoder (cartless-decode, 48 kHz f32)"]
    Q --> D2["Deck B Decoder (cartless-decode, 48 kHz f32)"]
    D1 --> RB1["rtrb Ring Buffer A"]
    D2 --> RB2["rtrb Ring Buffer B"]
    AN -. "Profile (LUFS, Cues, Curves)" .-> MIX["cartless-mixer (IntelliFade Solver)"]
    RB1 --> MIX
    RB2 --> MIX
    MIX --> DSP["cartless-dsp (OtsDJ Dynamics Chain)"]
    DSP --> BUS["Post-DSP Master Bus (48 kHz f32 Stereo)"]
    BUS --> XHE["xHE-AAC ABR Pool (libfdk-xhe-aac: 96k/48k/24k S, 8k M)"]
    XHE --> SEG["In-Memory 2s fMP4 Ring Buffer"]
    SEG --> API["Axum 0.8 (/hls/master.m3u8 + WebSocket)"]
    BUS --> CPAL["Optional Local Monitor (cpal / CoreAudio)"]
    DSP -. "20-30 Hz Atomic Meters" .-> API
    Q -. "Now Playing & Artwork" .-> API
```

### Shared Decoder Crate (`cartless-decode`)

Both `cartless-analyzer` and `cartless-mixer` MUST decode audio through `cartless-decode` behind an `AudioDecoder` trait (defaulting to bundled **`libopus`** via `audiopus` + `ogg` for full RFC 6716 / RFC 7845 compliance). Sharing one decoder guarantees:

- Identical handling of mandatory Ogg Opus header `output_gain` and optional `R128_TRACK_GAIN` tags (preventing LUFS/cue drift between analysis and playback).
- Identical `pre_skip` trimming so sample offset `0` means the exact same PCM frame everywhere.
- Clean future swap point if a pure-Rust Opus decoder matures against full RFC 6716 SILK/CELT/Hybrid test vectors.
- Extraction of embedded `METADATA_BLOCK_PICTURE` artwork and standard VorbisComment tags (`TITLE`, `ARTIST`, `ALBUM`) for the listener metadata API.

---

## 4. Playlist Source & Long-Term Playout Abstraction

### v1 Implementation: `M3uFolderSource`

- Watches a configured playlists/library root directory (via `notify`) for `.m3u` and `.m3u8` files—directly compatible with **`ytm-deck`**'s synced `.opus` + `.m3u8` output.
- Resolves both relative and absolute macOS/POSIX paths cleanly.
- Lets the operator switch the active playlist from the Web UI, toggle **Sequential / Shuffle**, and toggle **Continuous Loop**.
- Auto-reloads when the active playlist file is edited without interrupting the currently playing track.
- Fault-tolerant: skips missing, unreadable, or corrupt `.opus` files gracefully with structured logging—never stalling the live broadcast bus.
- Maintains a **2–3 track background lookahead analysis queue** so newly added or unanalyzed tracks complete `cartless-analyzer` before reaching Deck A/B.

### Long-Term Extensibility: `TrackSource` & `PlayQueue` Traits

`cartless-mixer` never reads `.m3u` files directly. It pulls upcoming tracks through a narrow `TrackSource` / `PlayQueue` interface:

```rust
pub trait TrackSource: Send {
    /// Returns the next track to preload onto the idle deck, if available.
    fn next_track(&mut self) -> Option<TrackRef>;
    /// Peeks upcoming tracks for lookahead analysis and Now Playing / Next Up UI.
    fn peek(&self, count: usize) -> Vec<TrackRef>;
    /// Optional hook when a track finishes or is skipped.
    fn on_track_started(&mut self, track: &TrackRef) {}
}
```

This keeps the audio engine untouched when later adding:

- Live queue inspection, reordering, and manual track insertion from the Web UI.
- Daypart / clockwheel scheduling (e.g., morning show vs. late-night rotation).
- Automatic jingle, sweeper, and station-ID insertion every *N* tracks or top-of-hour.
- Listener song requests routed from `poordooytify-android`.

---

## 5. Offline Analyzer & Metadata Specification (`cartless-analyzer`)

### Storage Strategy

1. **Primary — Sidecar SQLite Database (`rusqlite`):** Keeps `.opus` files 100% untouched. Keyed by **full-file `BLAKE3` hash** (rather than first 64 KB + size, which breaks when VorbisComment tags or embedded `METADATA_BLOCK_PICTURE` artwork are edited at byte 0). At ~3–6 MB per track and multi-GB/s `BLAKE3` throughput, full-file hashing takes ~1–2 ms per track.
2. **Optional / Portable — VorbisComment Export (`lofty`):** Optional CLI flag or setting to write `IFADE_CUE_IN`, `IFADE_MIX_OUT`, `IFADE_LUFS`, `IFADE_END_TYPE`, and `IFADE_START_TYPE` tags directly into Ogg Opus headers when moving files between libraries.

### SQLite Schema (`tracks_analysis`)

```sql
CREATE TABLE IF NOT EXISTS track_analysis (
    blake3_hash       BLOB PRIMARY KEY,       -- 32-byte full-file BLAKE3 digest
    analyzer_version  INTEGER NOT NULL,       -- Bump to trigger selective re-analysis
    last_path         TEXT,                   -- Informational / quick lookup hint
    file_size         INTEGER NOT NULL,
    duration_samples  INTEGER NOT NULL,       -- Post-pre_skip decoded 48 kHz frames
    lufs              REAL NOT NULL,          -- ITU-R BS.1770-4 Integrated loudness
    true_peak_dbtp    REAL NOT NULL,          -- 4x oversampled True Peak (dBTP)
    cue_in_sample     INTEGER NOT NULL,       -- Post-pre_skip decoded sample index
    cue_out_sample    INTEGER NOT NULL,       -- Post-pre_skip decoded sample index
    intro_type        TEXT NOT NULL,          -- 'HardStart' | 'SoftIntro' | 'ShortTrack'
    outro_type        TEXT NOT NULL,          -- 'FadeOut' | 'ColdEnd' | 'ReverbTail' | 'ShortTrack'
    intro_curve_blob  BLOB NOT NULL,          -- Quantized f32 dB relative to integrated LUFS (100 ms frames)
    outro_curve_blob  BLOB NOT NULL,          -- Quantized f32 dB relative to integrated LUFS (100 ms frames)
    analyzed_at_unix  INTEGER NOT NULL
);

CREATE INDEX IF NOT EXISTS idx_track_path ON track_analysis(last_path);
```

### Sample Indexing & Seeking Rule

- Store `cue_in_sample` and `cue_out_sample` strictly as **post-`pre_skip` decoded `48 kHz` sample indices**.
- At playback start, decode from sample `0` and silently discard frames `< cue_in_sample`. Because lead-in silence is typically short, this avoids Opus MDCT/SILK seek-convergence clicks and requires zero pre-roll seeking logic for track starts.

### Dual-Resolution Loudness & Envelope Measurement

Standard EBU R128 *Short-Term* (3.0 s) and *Momentary* (400 ms) windows are too slow to catch a `< 300 ms` `HardStart` or locate a tight `ColdEnd`. The analyzer runs three synchronized measurements in a single decoding pass:

1. **Integrated LUFS & 4x True Peak** via **`ebur128`** (pure-Rust ITU-R BS.1770-4 / EBU R128, validated against EBU Tech 3341) for track normalization gain.
2. **Fast RMS Envelope (20–50 ms windows)** for exact trim points and transient detection:
   - `cue_in_sample`: First frame crossing `-50 dBFS` (strips dead lead-in silence).
   - `cue_out_sample`: Last frame above `-60 dBFS`.
   - `HardStart`: Energy rises within `6 dB` of track average in `< 300 ms` from `cue_in_sample`.
3. **K-Weighted 100 ms Energy Curves** over the **first 10 s** (intro) and **last 15 s** (outro), expressed in dB relative to integrated LUFS.

### Backward Outro Scanning & False-Ending Protection

Songs frequently contain dramatic mid-track pauses or false endings (e.g., dropping to `-30 dB` for 1.5 s before a final chorus). Outro classification and trigger-point lookup ALWAYS scan **backwards from `cue_out_sample`** toward the body of the song to locate where energy rises back past `-18 dB`, `-10 dB`, and `-6 dB`.

| Classification | Detection Criteria |
| :--- | :--- |
| **`FadeOut`** | Backward scan shows loudness steadily rising from `cue_out` over **3+ seconds** with a consistent slope spanning **> 12 dB** below integrated LUFS. |
| **`ColdEnd`** | Energy stays high (within **6 dB** of integrated LUFS) right up to a sudden drop-off at `cue_out`. |
| **`ReverbTail`** | Sharp energy drop followed by a long, quiet decay (**`-24 dB` to `-45 dB`**) extending to `cue_out`. |
| **`HardStart`** | Within first **300 ms** after `cue_in`, level hits within **6 dB** of integrated LUFS. |
| **`SoftIntro`** | Gradual build-up / ramp exceeding **300 ms** to reach within **6 dB** of integrated LUFS. |

### Short-Track / Jingle Guard

Tracks shorter than **12 seconds** (sweepers, stingers, station IDs) have overlapping intro/outro windows. Clamp analysis windows to track duration and tag as `ShortTrack` so the transition solver falls back to tight `cue_out` sequencing instead of prematurely crossfading away a 5-second ID.

---

## 6. Real-Time IntelliFade Transition Solver (`cartless-mixer`)

### Internal Headroom & Gain Staging

Normalize every track to **`-18 LUFS` to `-20 LUFS`** before entering the mixer summing bus (not `-14 LUFS`). Overlapping two tracks adds `+3` to `+6 dB`, and older dynamic masters need headroom before reaching `cartless-dsp`.

### Transition Matrix

When outgoing **Track A** approaches its outro window, the solver evaluates `(Track A outro_type, Track B intro_type)` to determine **Trigger Point** and **Curve Shape**:

| Track A Outro | Track B Intro | Broadcast Mixing Behavior |
| :--- | :--- | :--- |
| `FadeOut` | `HardStart` | Fire Track B when Track A drops to **`-10` to `-12 dB`** (relative to integrated LUFS). Let Track A complete its natural fade underneath (optional gentle 1–2 s tail-off only if trailing beyond limit). |
| `FadeOut` | `SoftIntro` | Deep overlap. Fire Track B earlier (**`-6` to `-8 dB`** on Track A) so Track B's ramp fills Track A's energy dip seamlessly. |
| `ColdEnd` | `HardStart` | **No overlap.** Trigger Track B at `cue_out` (with configurable **50–150 ms** "breath" gap) to avoid stepping on a punchy ending or cymbal crash. |
| `ColdEnd` | `SoftIntro` | **Tight segue.** Trigger Track B right at `cue_out` (0 ms gap)—or an optional **100–300 ms** micro-overlap if Track B starts below `-24 dB`—so a slow intro doesn't sound like dead air. |
| `ReverbTail` | Any | Fire Track B as the reverb tail crosses below **`-18 dB`**, preserving momentum without abruptly chopping decay. |
| `ShortTrack` | Any | Play cleanly to `cue_out` (zero overlap or tight 50 ms tail). |

> **Critical Broadcast Rule ("No Double-Fade"):** Never apply a heavy artificial volume fade to a track that is already fading out naturally—doing so creates an audible "energy hole." Apply equal-power (`sin`/`cos`) fade-out curves ONLY when forcing an early exit (e.g., manual **Fade Next** button or max-tail cutoff).

### Real-Time Threading Guarantees

- **Decoder/Loader Threads (Non-RT):** Read `.opus` files, run `cartless-decode`, push interleaved `f32` stereo PCM into per-deck lock-free **`rtrb`** ring buffers.
- **Audio / DSP Processing Thread (RT):** Zero heap allocations, zero mutexes/locks, zero filesystem or network I/O. Reads fixed-size audio blocks from `rtrb`, executes IntelliFade gain automation and `cartless-dsp`, writes post-DSP blocks to output ring buffers.

---

## 7. Faithful OtsDJ Broadcast Dynamics Processor (`cartless-dsp`)

Designed directly after the classic **OtsDJ Dynamics Processor** layout and control model, operating allocation-free on **`48 kHz f32` stereo** PCM immediately after the IntelliFade mixer bus.

### Signal Chain Topology

```text
Input Gain ─► 28 Hz HPF ─► [Fletcher-Munson Sidechain/Contour] ─► Gated AGC ─► Wideband Soft-Knee Compressor ─► Lookahead True-Peak Limiter ─► Output Gain
```

### Stage Specifications & Controls

Every processing stage (AGC, Compressor, Limiter) includes an independent **Enable / Bypass toggle**.

1. **Input Gain & Subsonic HPF**
   - `input_gain_db`: `-12.0` to `+24.0 dB` (example screenshot value: `+3 dB`).
   - **28 Hz 2nd-order Butterworth High-Pass Filter** (always-on or toggleable under advanced): removes inaudible sub-bass energy that wastes headroom and causes AGC/compressor pumping.

2. **Fletcher-Munson Compensation (Audience SPL Estimate)**
   - Three mutually exclusive modes matching OtsDJ: **`< 40 dB`**, **`40 to 80 dB`** (default), **`> 80 dB`**.
   - Applies ISO 226 equal-loudness perceptual weighting to the **detector sidechain** (and optional gentle tonal loudness contour shelf for low-SPL listening) so loudness riding reflects perceived balance at the target listening level.

3. **Automatic Gain Control (AGC) — Gated Slow Wideband Leveler**
   - `thresh_db` (Gate Threshold, e.g. `-42 dB`): When input level drops below this floor (silence, breath gaps, faint reverb tails, quiet intros), AGC **freezes/holds** gain instead of boosting noise floor and causing an audible "rush."
   - `target_db` (e.g. `-15 dB`): Target steady-state RMS/perceptual level.
   - `scope_db` (e.g. `15 dB`): Maximum correction range (`±scope` or bounded upward/downward gain envelope).
   - `attack_s` (e.g. `10 s`): Time constant for reducing gain on loud material.
   - `release_s` (e.g. `200 s`): Very slow recovery time constant to ride macro song-to-song loudness smoothly without pumping intra-song dynamics.

4. **Wideband Soft-Knee Compressor (Stereo-Linked)**
   - `thresh_db` (e.g. `-15 dB`): Compression onset threshold.
   - `knee_db` (e.g. `3 dB`): Soft-knee transition width.
   - `ratio` (e.g. `2.6:1`): Gain reduction slope (`1.0:1` to `20.0:1`).
   - `attack_ms` (e.g. `5 ms`): Fast-to-medium attack time.
   - `release_ms` (e.g. `1000 ms`): Program-smooth release time.
   - Stereo-linked RMS/peak hybrid detector so panned instruments never tilt the stereo image left/right.

5. **Lookahead True-Peak Limiter**
   - `thresh_db` / ceiling: `-6.0` to `0.0 dBTP` (OtsDJ displays `0 dB`; recommended live-streaming default is **`-1.0` to `-1.5 dBTP`** to prevent inter-sample peaks and downstream Opus/xHE-AAC encoder overshoot).
   - **4x oversampled** ITU-R BS.1770 true-peak detection.
   - **3–5 ms pre-allocated lookahead ring buffer** (zero clipping on sharp snare/transient hits).
   - Dual-stage release (fast recovery for isolated spikes, slower recovery for sustained hot passages).

6. **Output Gain**
   - `output_gain_db`: `-12.0` to `+12.0 dB` (default: `0 dB`).

### Built-In Classic OtsDJ Presets (Initial Calibration Table)

Starting defaults calibrated for `cartless`'s **`-18 LUFS` internal mixer bus**. Exact figures will be fine-tuned via `cartless render` A/B listening tests during Phase 2.

| Preset | Input | FM SPL | AGC `thresh / target / scope / atk / rel` | Comp `thresh / knee / ratio / atk / rel` | Limiter Ceiling | Output | Character |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **`Lounge`** | `0 dB` | `< 40` | `-48 / -18 / 12 dB / 12 s / 240 s` | `-18 dB / 6 dB / 1.8:1 / 15 ms / 1200 ms` | `-1.0 dBTP` | `0 dB` | Open, relaxed, gentle leveling |
| **`DJ`** | `+2 dB` | `> 80` | `-44 / -16 / 12 dB / 10 s / 180 s` | `-14 dB / 4 dB / 2.2:1 / 8 ms / 600 ms` | `-1.0 dBTP` | `0 dB` | Punchy transients, light glue |
| **`Party`** | `+3 dB` | `40 to 80` | `-42 / -15 / 15 dB / 10 s / 200 s` | `-15 dB / 3 dB / 2.6:1 / 5 ms / 1000 ms` | `-1.0 dBTP` | `0 dB` | Matches classic OtsDJ screenshot |
| **`Office`** | `+1 dB` | `< 40` | `-46 / -17 / 18 dB / 8 s / 150 s` | `-20 dB / 6 dB / 3.0:1 / 10 ms / 1500 ms` | `-1.5 dBTP` | `0 dB` | Smooth, even background volume |
| **`Radio`** | `+4 dB` | `40 to 80` | `-40 / -14 / 18 dB / 6 s / 120 s` | `-18 dB / 4 dB / 3.8:1 / 4 ms / 450 ms` | `-1.5 dBTP` | `0 dB` | Dense, consistent FM broadcast sound |

### Lock-Free Parameter Hot-Swap & Metering

- **UI → DSP:** Triple-buffered (or `arc-swap` / atomic snapshot) parameter struct with smooth per-sample ramping on gain/threshold changes (no zipper noise or clicks while dragging sliders).
- **DSP → UI (~20–30 Hz):** Lock-free `rtrb`/atomic meter frame containing:
  - Input Peak/RMS (L/R dBFS)
  - AGC Applied Gain (dB, signed boost/cut)
  - Compressor Gain Reduction (dB)
  - Limiter Gain Reduction (dB)
  - Output Peak & True Peak (L/R dBTP)
  - Momentary Loudness (LUFS)

---

## 8. Live Streaming, Clocking & HTTP/WebSocket API (`cartless-stream` + Axum)

### Authoritative Master Clock

- A **wall-clock paced pull loop** drives the broadcast pipeline at `48 kHz` blocks (independent of whether a physical soundcard or Bluetooth device is attached).
- Optional local **`cpal`** speaker monitoring (macOS **CoreAudio**) reads an independent async ring buffer fed from the post-DSP master bus. If the host audio device runs at a sample rate other than `48 kHz` (e.g., `44.1 kHz` Bluetooth headset), an isolated sink-boundary resampler (**`rubato`**) runs solely inside the `cpal` output sink—never inside the mixer or DSP.

### Live Broadcast Pipeline: 100% xHE-AAC (USAC) fMP4/HLS ABR

`poordooytify-android` already bundles **`media3-exoplayer-hls` (1.9.2)**, so adaptive multi-bitrate HLS works natively on **Android 9+ (API 28+)** with zero player hacks. Source library files stay pure `.opus`; live delivery uses **100% xHE-AAC fMP4/HLS** (no `/stream.opus` endpoint).

- **Encoder — `libfdk-xhe-aac` (`mstorsjo/fdk-aac` v3.0.0+):**
  - First-class requirement for `cartless-stream` (linked for **personal, non-commercial use**).
  - *Why not macOS AudioToolbox or `exhale`?* macOS AudioToolbox recognizes `'usac'` (`kAudioFormatMPEGD_USAC`) for **decoding only**, and `exhale` omits ACELP/TCX and low-bitrate parametric stereo so it floors out around ~36 kbps stereo / ~18 kbps mono. `libfdk-xhe-aac` (`xHEAACEnc` / `AOT_USAC`) handles the full range cleanly down to **8 kbps mono**.
- **Encode Once, Fan Out to Everyone:**
  - Four parallel `libfdk-xhe-aac` worker threads (strictly off the RT audio thread) read the post-DSP `48 kHz f32` stereo bus and write **2-second fMP4 segments** into an in-memory rolling ring buffer (e.g., 6 segments / 12 s per rung).
  - Estimated cost on Apple Silicon: **~0.5–1.5% of a single core per rung (~2–5% total)** regardless of listener count—serving HTTP listeners simply reads immutable bytes from RAM.

#### 4-Rung Seamless ABR Ladder

| Rung | Bitrate | Channels | Role |
| :--- | :---: | :---: | :--- |
| **`96k`** | `96 kbps` | Stereo | Primary transparent tier (Wi-Fi / strong 5G) |
| **`48k`** | `48 kbps` | Stereo | Smooth step-down on moderate cellular signal |
| **`24k`** | `24 kbps` | Stereo | Low-signal tier using eSBR + Parametric Stereo |
| **`8k`** | `8 kbps` | Mono | Downmixed mono survival tier (ACELP/TCX core) |

#### Segmenting, Alignment & Latency

- **2-second aligned fMP4 segments** (standard HLS, ~6 s live latency, low `cloudflared` request overhead, zero LL-HLS complexity).
- Sample-exact aligned `EXT-X-MEDIA-SEQUENCE`, `tfdt` timestamps, and independent-frame (`RAP`) segment starts across all 4 rungs so ExoPlayer switches **`96k ↔ 48k ↔ 24k ↔ 8k`** with zero audible clicks or drift.

#### MPEG-D DRC & OtsDJ Dynamics Interaction

- Embed accurate loudness metadata matching `cartless-dsp`'s output target with **neutral / pass-through MPEG-D DRC** by default (plus an optional Web UI toggle) so Android 9+ MediaCodec does **not** double-compress on top of the OtsDJ Dynamics Processor.

#### Idle Auto-Sleep (0 Listeners)

- When no `/hls/*` requests arrive for a configurable idle timeout (default: **5 minutes**) and local `cpal` monitoring is disabled, `cartless` automatically suspends the 4 xHE-AAC encoders and decode/playout loop (**0% encoding CPU while idle**).
- The next incoming `/hls/*` request wakes the pipeline and pre-fills the first 2-second segment (~2–4 s warm-up) before responding.

### Split Authentication Architecture (Axum 0.8 + `cloudflared`)

Both public listeners and remote-control admin traffic share the same Axum server behind `cloudflared`, separated cleanly by route prefix and middleware:

#### Public / Listener Surface (Open, or Optional `?token=<listenerToken>`)

| Method & Path | Description |
| :--- | :--- |
| `GET /hls/master.m3u8` | 4-variant ABR HLS master playlist (`96k`, `48k`, `24k`, `8k`) |
| `GET /hls/<rung>/live.m3u8` | Sliding-window live media playlist for rung `96k`, `48k`, `24k`, or `8k` |
| `GET /hls/<rung>/init.mp4` | fMP4 initialization segment for the specified rung |
| `GET /hls/<rung>/seg_<n>.m4s` | Rolling 2-second aligned fMP4 audio segment |
| `GET /api/now-playing` | JSON snapshot: current track, artist, album, elapsed/duration, next track, active listener count, ABR ladder status, idle/sleeping state |
| `GET /api/now-playing/events` | Server-Sent Events (SSE) push stream on track changes |
| `GET /api/artwork/current` | Current track artwork extracted from Opus `METADATA_BLOCK_PICTURE` (ETag cached) |

#### Admin / Remote-Control Surface (Protected by `WebAuthGate`: Passcode + `HttpOnly` Cookie + QR)

| Method & Path | Description |
| :--- | :--- |
| `GET /` & static assets | Responsive Vue 3 Web UI SPA |
| `POST /api/auth/login` / `POST /api/auth/logout` | Passcode login / session cookie invalidation |
| `GET /api/admin/state` | Full current station configuration and status snapshot |
| `GET /api/admin/telemetry` (WebSocket) | ~20–30 Hz DSP meters, active deck positions, transition state |
| `POST /api/admin/transport/play` | Start / resume playout |
| `POST /api/admin/transport/pause` | Pause playout (clean short fade-out) |
| `POST /api/admin/transport/fade-next` | Trigger manual equal-power IntelliFade to next track |
| `GET /api/admin/playlists` | List discovered `.m3u` / `.m3u8` playlists in watched folder |
| `POST /api/admin/playlists/active` | Switch active playlist, shuffle, loop, or rescan folder |
| `PUT /api/admin/intellifade` | Update IntelliFade trigger thresholds, breath gap, tail limits |
| `PUT /api/admin/dsp` | Update OtsDJ Dynamics parameters, stage toggles, FM SPL mode |
| `POST /api/admin/dsp/preset` | Apply one of `Lounge`, `DJ`, `Party`, `Office`, `Radio` (or `Bypass`) |
| `PUT /api/admin/output` | Configure ABR ladder rungs, MPEG-D DRC pass-through toggle, idle auto-sleep timeout, local `cpal` monitor device/toggle, and optional listener token |
| `GET /api/admin/tunnel` / `POST /api/admin/tunnel/{start,stop}` | Manage `cloudflared` sidecar URL, status, and QR pairing info |

---

## 9. Responsive Mobile-Friendly Web UI (`src/`)

Built with the same frontend stack as `ytm-deck`: **Vue 3 + TypeScript + Tailwind CSS v4 + Pinia + Reka UI + Lucide icons**. Strictly **Status + Essentials Console** for v1 (no dual-deck DJ controls).

### Mobile-First Layout & Views

- **Persistent Top Status Card:** Station On-Air badge, **Now Playing / Next Up** (artwork, title, artist, remaining time, active transition state), **Play / Pause / Fade Next** buttons, and compact LED-style **Input / AGC / Comp GR / Limiter GR / Output** meters.
- **Playlists Tab:** Watched folder path, active `.m3u` / `.m3u8` selector, **Shuffle** & **Loop** toggles, manual rescan button, and background analyzer progress counter.
- **Dynamics Tab (OtsDJ Layout):**
  - Classic 5 preset selector buttons: **`Lounge`**, **`DJ`**, **`Party`**, **`Office`**, **`Radio`** (+ `Bypass`).
  - Independent stage bypass toggles (**AGC**, **Compressor**, **Limiter**).
  - Clean responsive slider groups matching the OtsDJ screenshot: Input Gain, AGC (`thresh`, `target`, `scope`, `attack`, `release`), Compressor (`thresh`, `knee`, `ratio`, `attack`, `release`), Limiter (`thresh`), Output Gain.
  - **Fletcher-Munson Compensation** radio selector (`< 40`, `40 to 80`, `> 80` dB SPL).
  - Live horizontal/vertical LED meters updated via WebSocket.
- **IntelliFade Tab:** Per-pair trigger threshold overrides, ColdEnd breath gap (`50–150 ms`), max natural fade tail, and quick toggles.
- **Output & Tunnel Tab:** Copyable listener URLs for `poordooytify-android` (`/hls/master.m3u8`, `/api/now-playing`), ABR ladder rung status (`96k` / `48k` / `24k` Stereo, `8k` Mono), **MPEG-D DRC pass-through** toggle, **idle auto-sleep timeout** setting (with awake/sleeping badge), local `cpal` monitor device & toggle, `cloudflared` sidecar toggle/URL, and **`WebAuthGate`** passcode + QR code pairing.

---

## 10. Phased Roadmap & macOS Build Notes

### Implementation Phases

1. **Phase 1 — Core Audio Foundation (Offline-First)**
   - Scaffold Cargo workspace: `cartless-decode`, `cartless-analyzer`, `cartless-mixer`, `cartless-cli`.
   - Implement SQLite schema, `BLAKE3` hashing, backward outro scanning, short-track guard, and `M3uFolderSource`.
   - Ship `cartless render playlist.m3u -o out.wav --report transitions.json` (faster-than-real-time offline render) + optional `cpal` playback to hear and tune IntelliFade transitions immediately.
2. **Phase 2 — Faithful OtsDJ `cartless-dsp`**
   - Implement `Input Gain -> 28 Hz HPF -> Fletcher-Munson -> Gated AGC -> Soft-Knee Compressor -> 4x Lookahead True-Peak Limiter -> Output Gain`.
   - Add unit tests (step response, gate freeze/anti-pumping, true-peak ceiling compliance, zero-allocation assertion) and calibrate the 5 presets via `cartless render`.
3. **Phase 3 — Live xHE-AAC ABR Streaming (`cartless-stream`) & Metadata API**
   - Implement wall-clock paced master bus, 4-rung `libfdk-xhe-aac` worker pool (`96k` / `48k` / `24k` Stereo, `8k` Mono), aligned 2-second fMP4/HLS segment ring buffer (`/hls/master.m3u8`), neutral/pass-through MPEG-D DRC signaling, idle auto-sleep/wake controller, and public `/api/now-playing*` + `/api/artwork/current`.
4. **Phase 4 — Tauri v2 Tray Host, Web UI & Poordooytify Verification**
   - Wire `src-tauri/` (tray lifecycle, Axum 0.8, `WebAuthGate`, `cloudflared` sidecar mirroring `ytm-deck`).
   - Build responsive Vue 3 remote-control UI with live WebSocket meters and OtsDJ Dynamics tab.
   - End-to-end test live xHE-AAC ABR playback (including simulated bandwidth drop `96k → 48k → 24k → 8k`) from `cartless` over `cloudflared` into `poordooytify-android` (phone + Android Auto + Chromecast).

### macOS (Server Host) Build & Performance Notes

- **Target Platform:** **macOS Apple Silicon (`aarch64-apple-darwin`)** host serving **Android 9+ (API 28+)** (`poordooytify-android`) clients only.
- **Prerequisites:** Xcode Command Line Tools + Homebrew dependencies: `cmake`, `autoconf`, `automake`, `libtool`, and `pkg-config` for building **`libopus`** (decode only, for `.opus` source files) and **`mstorsjo/fdk-aac` v3.0.0+** (`libfdk-xhe-aac`, for the 4-rung xHE-AAC ABR live stream).
- **CPU Guardrails:**
  - Cap background `cartless-analyzer` batch concurrency to **1–2 low-priority threads** so library scans never starve live encoding.
  - Use a compact polyphase FIR (**12–16 taps/phase**) for 4x True-Peak oversampling in `cartless-dsp` (~0.3% of a core).
  - Idle auto-sleep drops xHE-AAC encoding CPU to **0%** when no listeners are connected.
- **Audio Output:** Local monitoring uses `cpal` via macOS **CoreAudio**; headless streaming works with no output device attached.
- **Licensing Note:** Core `cartless` + `libopus` + `ebur128` + `rusqlite` are permissive/open-source. `cartless-stream` links `libfdk-xhe-aac` (Fraunhofer FDK Extended HE-AAC Encoder License for Android) for **personal, non-commercial use**.
