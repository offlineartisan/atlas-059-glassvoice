# atlas-059-glassvoice

**Glass syllable** · Layer vowel resonators with an octave ring.

![Atlas 059 Glass syllable CLAP editor with Mouth, Tension, Vibrato and Crystal controls](docs/screenshot.png)

[More in Voices and winds](https://github.com/offlineartisan/gedk-atlas#voices-and-winds) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [nicholaslocascio/glassvoice](https://github.com/nicholaslocascio/glassvoice) (MIT) as a real-time stereo CLAP plugin (Instrument / Synth) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — 3D physical vocal tract + 3.5M-param neural motor net (`crates/chimera-plugin/`)

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-059-glassvoice/releases) page:

- **Linux (`x86_64`)**: `atlas-059-glassvoice-linux-x86_64.clap.tar.gz` — extract `atlas-059-glassvoice.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-059-glassvoice-macos-arm64.clap.tar.gz` — extract `atlas-059-glassvoice.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=59 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_059_glassvoice.so` to `atlas-059-glassvoice.clap`.
On macOS, package `target/release/libatlas_059_glassvoice.dylib` into `atlas-059-glassvoice.clap/Contents/MacOS/atlas-059-glassvoice`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
