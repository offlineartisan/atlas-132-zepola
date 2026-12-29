# atlas-132-zepola

**Pole and zero** · Position poles and zeros to design a filter.

![Atlas 132 Pole and zero Bench Instrument CLAP editor with Pole freq, Pole R, Zero freq and Zero R controls](docs/screenshot.png)

[More in EQ and dynamics](https://github.com/offlineartisan/gedk-atlas#eq-and-dynamics) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [LIMUNIMI/ZePolA](https://github.com/LIMUNIMI/ZePolA) (MIT) as a real-time stereo CLAP plugin (Audio Effect) with an embedded software-rendered Bench Instrument UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Parametric EQ where you directly drag interactive poles and zeros on the Z-plane

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-132-zepola/releases) page:

- **Linux (`x86_64`)**: `atlas-132-zepola-linux-x86_64.clap.tar.gz` — extract `atlas-132-zepola.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-132-zepola-macos-arm64.clap.tar.gz` — extract `atlas-132-zepola.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Editor

The **Bench Instrument** panel uses GEDK’s native controls. Drag vertically to adjust a macro, hold Shift for finer changes, scroll to step, or right-click to restore its default.

## Build from Source

Use Rust 1.95+ and the [Atlas build kit](https://github.com/offlineartisan/gedk-atlas/tree/6544bfecb5038a3be0ee7e4e5ea670ba800785c5/build-kit) for the matching GEDK controls, DSP and fonts. From this checkout, run

```bash
git clone --depth 1 https://github.com/offlineartisan/gedk-atlas.git ../gedk-atlas
bash ../gedk-atlas/build-kit/build.sh .
```

The native CLAP file or Apple Silicon bundle is written to `dist/`. Mac builds are ad hoc signed.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
