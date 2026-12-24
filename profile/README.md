# NativeIDEA

**Fast, low-memory, cross-platform native desktop IDE built in pure Go & [NSGo](https://github.com/nsgo-dev/nsgo) — zero Electron, zero WebView, zero JVM.**

[Official Website](https://nativeidea-dev.github.io/) · [中文官网](https://nativeidea-dev.github.io/zh/) · [Releases (`v0.1.4`)](https://github.com/nativeidea-dev/nativeidea/releases/tag/v0.1.4) · [Main Repository](https://github.com/nativeidea-dev/nativeidea)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/nativeidea-islands-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/nativeidea-islands-light.png">
    <img alt="NativeIDEA Islands workbench UI" src="assets/nativeidea-islands-dark.png" width="100%">
  </picture>
</p>

<p align="center">
  <em>Native Islands UI on macOS — <a href="assets/nativeidea-islands-dark.png">Islands Dark</a> · <a href="assets/nativeidea-islands-light.png">Islands Light</a></em>
</p>

## Quick Install

```sh
# macOS (Homebrew Cask)
brew install --cask nativeidea-dev/tap/nativeidea
```

Prebuilt installers and archives for **all 6 desktop targets** — macOS (`arm64`, `x64`), Windows (`x64`, `arm64`), and Linux (`x64`, `arm64`) — along with `checksums.txt` are available on [GitHub Releases (`v0.1.4`)](https://github.com/nativeidea-dev/nativeidea/releases/tag/v0.1.4).

## Measured Highlights (`v0.1.4`, Apple Silicon macOS)

| Metric | Measured Value (`v0.1.4`) |
| --- | --- |
| **Welcome / Empty Window Cold Start** | **383.7 ms** median (5 runs: `366.4–700.3 ms`) |
| **Open Go Project Cold Start** (`1,204` `.go` files / `532,338` Go LOC) | **390.9 ms** median (5 runs: `381.0–451.8 ms`) |
| **Idle Memory (`ps RSS`) — Welcome** | **190.1 MiB** median (macOS `footprint` ref.: **76 MB**) |
| **Idle Memory (`ps RSS`) — Open Go Project** | **139.5 MiB** median (macOS `footprint` ref.: **153 MB**, IDE host process; external `gopls` runs in its own child process) |
| **macOS `arm64` Installer (`.dmg`)** | **51.6 MiB** (`54.1 MB`) |

*Measured on Apple M3 Pro, 18 GB unified memory, macOS 27.3 (Build `26C62`) using the published `NativeIDEA-0.1.4-macos-arm64.zip` release with isolated `HOME`/`XDG_CONFIG_HOME` directories per run; cold startup timed from process spawn to first normal-layer window (`CGWindowListCopyWindowInfo`, 2 ms polling); idle memory sampled via `ps -o rss=` after 8 s idle settle.*

## Public Repositories

| Repository | Description |
| --- | --- |
| **[nativeidea-dev/nativeidea](https://github.com/nativeidea-dev/nativeidea)** | Core pure-Go & NSGo desktop IDE host (`CGO_ENABLED=0`), 60+ languages LSP/DAP + Tree-sitter, Git/three-way merge, remote SSH, and signed auto-updates |
| **[nativeidea-dev/nativeidea-plugin-sdk](https://github.com/nativeidea-dev/nativeidea-plugin-sdk)** | Official Go Plugin SDK, versioned host-service protocol, Ed25519 signing CLI, and `nsgo_nativeext.h` C-ABI contract |
| **[nativeidea-dev/nativeidea-official-plugins](https://github.com/nativeidea-dev/nativeidea-official-plugins)** | Official first-party compiled native plugins (including NativeVim and MybatisX) |
| **[nativeidea-dev/nativeidea-plugins](https://github.com/nativeidea-dev/nativeidea-plugins)** | Static community plugin marketplace registry (`index.json`) |
| **[nativeidea-dev/homebrew-tap](https://github.com/nativeidea-dev/homebrew-tap)** | Official macOS Homebrew Cask tap |

## Honest Scope & Roadmap Boundaries

- **Database tool window**: Planned — under active development as an official first-party native plugin.
- **Integrated AI Agents workbench**: Deferred — *Settings › Agents › IDE MCP Server* UI is present, while the integrated Agents runtime is deferred and tracked separately.

## License & Compliance

All NativeIDEA repositories are open-source under the **Apache License 2.0**. See the [Security Policy](https://github.com/nativeidea-dev/nativeidea/blob/main/SECURITY.md) and [Product Overview](https://github.com/nativeidea-dev/nativeidea/blob/main/PRODUCT.md) for trust boundaries and release guarantees.
