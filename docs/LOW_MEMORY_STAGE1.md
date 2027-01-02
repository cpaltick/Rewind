# Low-memory Stage 1: diagnostics and strict native 60 mode

This branch adds measurements and a strict capture mode. It keeps the capture
architecture, the ring buffer design, audio tracks, Auto Clip and replay
retention the same. Stage 2 will change memory allocation behavior after Jake
measures this build on his laptop.

## New configuration option

`strict_native_60` in `config.toml` (default: `false`, so existing users keep
the old behavior).

When it is `true`:

- Monitor capture at `Native` resolution keeps the source resolution. It never
  calls `native_size_for` to record a smaller picture.
- The requested FPS is kept. If the hardware encoder refuses the requested
  rate, Rewind does not open a lower rate.
- The encoder FPS controller does not lower the frame rate when frames drop.
- The encoder overload check does not reopen the capture at a smaller size.
- Dropped frames, encoder queue pressure and overload are logged and counted.
  Resolution and FPS stay unchanged.

In Settings -> Video it is the switch **Strict Native 60 FPS**.

## Memory diagnostics

Settings -> Info -> **Memory Diagnostics** shows live values and has a
**Save Memory Report** button. The report is saved as
`memory-report-<unix time>.txt` in the Rewind app data folder. The problem
report stays separate and unchanged.

The daemon also writes a `[INFO][memory]` line to `rewind.log` every 5 seconds
while capture is running.

The diagnostics separate system RAM from GPU memory:

- System RAM (daemon process): working set, private bytes, peak working set.
- Ring buffer (actual allocations): stored payload bytes, VecDeque metadata
  allocation (`capacity * size_of(EncodedPacket)`), packet count, packet slot
  capacity. The configured ring-buffer budget is shown as an estimate only and
  is not counted as allocated memory.
- GPU memory: NV12 surface pool. Shows allocated surfaces, maximum surfaces,
  bytes per NV12 surface and total GPU bytes for the allocated surfaces.
- Encoder queue: depth, high-water mark, channel capacity.
- Frames: dropped frames, encoded frames, capture FPS, output FPS, active
  capture resolution (WGC/DXGI input) and encoder output resolution.
- Overload flag for the last 5 seconds.

The capture pipeline already used a bounded encoder queue (`sync_channel` with
`pool_len` capacity) and `try_send`, so it drops a frame instead of growing
without limit. The new counters make that pressure visible.

## Files changed in Stage 1

- `src/config.rs`: `strict_native_60` option; `downgrade_to_encode_budget_for`
  is a no-op in strict mode; test.
- `src/ring_buffer.rs`: actual metadata allocation reporting; tests for shared
  packet data, 30 s retention at high packet rate and metadata allocation.
- `src/win_ffi.rs`: peak working set and private bytes in process memory stats.
- `src/ipc.rs`: `MemoryDiagnostics` in `DaemonSnapshot`.
- `src/capture.rs`: capture diagnostics (NV12 pool, queue depth/high-water,
  encoded frames, capture/output FPS, capture/output resolution); strict mode
  prevents size, FPS and overload downsizing; strict overload log; tests.
- `src/bin/rewind_daemon.rs`: publishes diagnostics in the snapshot; periodic
  `[INFO][memory]` log line; strict mode ignores overload downsizing.
- `src/problem_report.rs`: `memory_report()` text export.
- `src/ui/v1/settings.rs`: Strict Native 60 FPS switch; Memory Diagnostics
  section and Save Memory Report button.
- `src/state.rs`: empty snapshot has empty diagnostics.
- `docs/LOW_MEMORY_STAGE1.md`: this document.

No WGC frame pool size, NV12 pool size, encoder queue capacity, ring-buffer
preallocation, audio track, replay retention or Auto Clip logic was changed.

## Known limits

- Real RAM and GPU usage cannot be measured in the cloud. These numbers must
  be measured on Jake's Windows laptop with the real GPU and a real game.
- GPU memory is the NV12 pool size calculated from allocated surfaces. It is
  not a whole-process DXGI query. Other textures (BGRA fallback, tone mapper,
  sharpener) are not included.
- Capture FPS and output FPS are counted over the last full second.
- Monitor capture follows the displayed monitor output. It cannot read a game's
  internal render resolution when the game uses borderless fullscreen or
  internal upscaling.
- Strict mode is off by default. Turn it on to test native resolution at 60 FPS.

## Reverting Stage 1

Stage 1 is on `low-memory/native-60-stage1` and does not change `main`.
To use the previous build, install release `v2.1.0-agc20` or check out `main`.
To revert the code on this branch, revert the Stage 1 commit(s) or delete the
branch. All Stage 1 changes are in one patch (`stage1.patch`) on top of
`mic-autogain.patch`.

## What to measure on the laptop

Use the same game, scene and settings for the old build (`v2.1.0-agc20`) and
this build:

1. Monitor capture, Native (2560x1600), 60 FPS, HEVC, 30 s replay, 240 Hz.
2. Let a game run for several minutes. Note the values during gameplay.
3. Press Save Memory Report after 1 minute and after 5 minutes.
4. Test 1920x1080 window/game resolution, repeated replay-buffer clearing,
   replay export and custom audio tracks.
5. Turn on Strict Native 60 FPS and repeat test 1. Check dropped frames, queue
   high-water mark and whether resolution/FPS stay at native 60.
6. Save `memory-report-*.txt` and the `[INFO][memory]` lines from `rewind.log`
   for both builds and send them for Stage 2.
