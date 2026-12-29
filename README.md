# atlas-137-shimmer-reverb

**Octave mist** · Add octave shimmer to a stereo wash.

![Atlas 137 Octave mist CLAP editor with Rise, Grain, Sustain and Blend controls](docs/screenshot.png)

[More in Reverb and space](https://github.com/offlineartisan/gedk-atlas#reverb-and-space) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [Danial-k-f/Shimmer-Reverb](https://github.com/Danial-k-f/Shimmer-Reverb) (MIT) as a real-time stereo CLAP plugin (Audio Effect) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Bare-bones no-GUI shimmer reverb fusing Faust ZitaRev with granular pitch layers

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-137-shimmer-reverb/releases) page:

- **Linux (`x86_64`)**: `atlas-137-shimmer-reverb-linux-x86_64.clap.tar.gz` — extract `atlas-137-shimmer-reverb.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-137-shimmer-reverb-macos-arm64.clap.tar.gz` — extract `atlas-137-shimmer-reverb.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=137 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_137_shimmer_reverb.so` to `atlas-137-shimmer-reverb.clap`.
On macOS, package `target/release/libatlas_137_shimmer_reverb.dylib` into `atlas-137-shimmer-reverb.clap/Contents/MacOS/atlas-137-shimmer-reverb`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
