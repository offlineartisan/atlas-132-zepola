# atlas-132-zepola

**Pole and zero** · Position poles and zeros to design a filter.

![Atlas 132 Pole and zero CLAP editor with Pole freq, Pole R, Zero freq and Zero R controls](docs/screenshot.png)

[More in EQ and dynamics](https://github.com/offlineartisan/gedk-atlas#eq-and-dynamics) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [LIMUNIMI/ZePolA](https://github.com/LIMUNIMI/ZePolA) (MIT) as a real-time stereo CLAP plugin (Audio Effect) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Parametric EQ where you directly drag interactive poles and zeros on the Z-plane

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-132-zepola/releases) page:

- **Linux (`x86_64`)**: `atlas-132-zepola-linux-x86_64.clap.tar.gz` — extract `atlas-132-zepola.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-132-zepola-macos-arm64.clap.tar.gz` — extract `atlas-132-zepola.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=132 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_132_zepola.so` to `atlas-132-zepola.clap`.
On macOS, package `target/release/libatlas_132_zepola.dylib` into `atlas-132-zepola.clap/Contents/MacOS/atlas-132-zepola`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
