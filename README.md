<div align="center">

<img src="docs/media/logo/tdm-512.png" alt="Titanium Download Manager logo" width="128" height="128">

# Titanium Download Manager

**Fast. Intelligent. Reliable. Titanium.**

A free, native download manager for Windows, macOS and Linux, built for
faster downloads: up to 64 parallel connections per file, resume you can
trust, BitTorrent, video downloads and an embedded VPN — all in one Rust
application with a clean, customizable interface.

[**Download**](https://titanium-download-manager.pages.dev/download) ·
[Website](https://titanium-download-manager.pages.dev) ·
[Features](https://titanium-download-manager.pages.dev/features) ·
[Documentation](https://titanium-download-manager.pages.dev/docs) ·
[Support](https://titanium-download-manager.pages.dev/support)

[![Version](https://img.shields.io/badge/version-v1.0.0-steelblue)](https://titanium-download-manager.pages.dev/download)
[![Platforms](https://img.shields.io/badge/platform-Windows%20%C2%B7%20macOS%20%C2%B7%20Linux-lightgrey)](https://titanium-download-manager.pages.dev/download)
[![License](https://img.shields.io/badge/license-TDM_License-blue)](https://titanium-download-manager.pages.dev/about#license)

</div>

---

> **Project status:** this repository is the official public project and
> distribution page — README, media and release notes, with compiled binaries
> to be published via
> [Releases](https://github.com/anondevxx/titanium-download-manager/releases)
> with the first public release (packages are not published yet).
> The application source code is currently private; its publication is a
> deliberate future decision.

## Why TDM

Most download managers are slow, dated — or charge for the good parts. TDM
is a modern Rust download engine behind a clean, native interface
(Slint — no Electron, no bundled adware history):

- **Accelerated download speeds** — up to 64 parallel connections per file,
  tuned automatically for your connection and each server; learns each
  server's limits and backs off politely; up to 128 connections across all
  downloads at once. HTTP/3 is enabled and can be forced manually in settings.
- **Resume you can trust** — before resuming, TDM checks that the server
  really supports it and that the file is still the same file, so the finished
  download is complete and correct.
- **All your downloads, in one place** — HTTP(S), torrents and magnets
  (built-in librqbit), live-stream recording, and HLS/DASH/HDS/Smooth video
  downloads with quality, subtitle and audio-track choice — even just part
  of a video.
- **A VPN built into the app** *(Windows)* — VLESS / VMess / Trojan /
  Shadowsocks-2022 support with automatic fastest-server selection and a
  kill-switch.
- **Works with your browser** — the add-on ships inside the app and installs
  itself on Windows for Chrome, Edge, Brave, Opera, Chromium and Vivaldi;
  Firefox gets a signed add-on. Downloads go straight to TDM.
- **Customizable & stylish** — 8 themes, 9 icon sets, 5 window materials,
  tray integration, 36 interface languages.
- **Private by default** — no telemetry, no ads, no account; passwords are
  kept in your system's credential store.

Full details: [feature tour](https://titanium-download-manager.pages.dev/features) ·
[evidence-based comparison](https://titanium-download-manager.pages.dev/compare) ·
[benchmark methodology](https://titanium-download-manager.pages.dev/benchmarks)

## Platform support

| Platform | Architectures | Package | Status |
|---|---|---|---|
| Windows 7 and later | x64 · x86 · ARM64 | Installer (no admin rights) | Pending first release |
| macOS 12+ | Apple Silicon · Intel | `.dmg` | Pending first release |
| Linux | x86_64 | `.deb` · `.rpm` · AppImage | Pending first release |
| Linux | aarch64 | — | Planned |

Binaries will be published on
[GitHub Releases](https://github.com/anondevxx/titanium-download-manager/releases)
with SHA-256 checksums and release notes; no packages are published yet.
Download status and per-platform instructions:
<https://titanium-download-manager.pages.dev/download>

## Screenshots

> 📷 *Media placeholders — genuine captures from release builds will replace
> these before launch. Planned captures: main window, add-download dialog,
> download progress, torrent management, browser integration, settings,
> themes/materials, and per-platform (Windows/macOS/Linux) views.
> See `docs/media/MANIFEST.md` for the full capture list.*

| Planned asset | Contents |
|---|---|
| `docs/media/screenshots/main-window.png` | Main download manager window |
| `docs/media/screenshots/add-download.png` | Add download dialog |
| `docs/media/screenshots/torrents.png` | Torrent management |
| `docs/media/gifs/browser-to-desktop.gif` | Browser click → TDM handoff |

## Browser integration

The browser add-on (Manifest V3) is bundled with the desktop app and bridges
to it over a localhost native-messaging channel — no cloud relay, no account.
Store status: Firefox is submitted and awaiting review, and Edge is submitted
and publishing; no listing is approved or live yet, and other listings are
still pending. Safari support is planned for the future — it is not available
yet. See the [extensions page](https://titanium-download-manager.pages.dev/extensions)
for per-browser status and setup instructions.

## Technology stack

| Layer | Technology |
|---|---|
| Language | Rust (stable), single Cargo workspace |
| Interface | Slint — one native UI on Windows, macOS, Linux |
| HTTP engine | Custom async core: HTTP/1.1, HTTP/2 (ALPN), HTTP/3/QUIC (enabled; can be forced manually) |
| Torrents | librqbit (BitTorrent in-process) |
| Media | Embedded FFmpeg libraries, statically linked |
| VPN | Built-in VLESS / VMess / Trojan / Shadowsocks-2022 (Windows) |
| Browser bridge | Native messaging over localhost; MV3 extension |
| i18n | 36 interface languages |

## Installation

1. Open the [download page](https://titanium-download-manager.pages.dev/download)
   and pick your platform. Builds will also appear on
   [Releases](https://github.com/anondevxx/titanium-download-manager/releases)
   once the first public release is published.
2. **Windows** — run the installer (current-user, no admin rights). SmartScreen
   may warn on unsigned builds; verify the SHA-256 checksum first.
3. **macOS** — drag to Applications. Developer ID builds are notarized; ad-hoc
   builds need a one-time Privacy & Security approval.
4. **Linux** — install the `.deb`/`.rpm`, or `chmod +x` the AppImage.

Step-by-step guides, browser setup and troubleshooting live in the
[documentation](https://titanium-download-manager.pages.dev/docs).

## License & credits

Titanium Download Manager is released under the **TDM License** — free to
download and use. Source code publication is planned but not yet decided.

TDM stands on the shoulders of excellent open-source work: Rust and its
ecosystem, Slint, librqbit, tokio/rustls, FFmpeg and the upstream projects
listed in the third-party notices shipped inside the app (Help → Credits).

## Support

- **Bug reports & questions:** [issue tracker](https://github.com/anondevxx/titanium-download-manager/issues) *(opens with the repository)*
- **Security reports:** private advisory via the repository — please do not open public issues for vulnerabilities
- **Everything else:** <https://titanium-download-manager.pages.dev/support>

---

<div align="center">
  <sub>Titanium Download Manager · TDM Tech · <a href="https://titanium-download-manager.pages.dev">titanium-download-manager.pages.dev</a></sub>
</div>
