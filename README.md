<div align="center">

<img src="docs/media/logo/tdm-512.png" alt="Titanium Download Manager logo" width="128" height="128">

# Titanium Download Manager

**Fast. Intelligent. Reliable. Titanium.**

A free Internet Download Manager (IDM) alternative for Windows, macOS and
Linux. One native Rust app pulls a single file over up to 64 connections at
once, resumes only after checking the server and the file really match, and
handles torrents, video and live streams in the same list — no account, no
ads, no trial clock.

[**Download**](https://titanium-download-manager.pages.dev/download) ·
[Website](https://titanium-download-manager.pages.dev) ·
[Features](https://titanium-download-manager.pages.dev/features) ·
[Compare](https://titanium-download-manager.pages.dev/compare) ·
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

## Why people switch to TDM

Coming from IDM? The list will feel familiar, minus the licence fee and the
trial reminder. Coming from Motrix, FDM, Prism or Mister Download Manager?
The short version: same job, native on all three desktops, with HTTP/3 and a
VPN built in instead of bolted on.

Searching for an Internet Download Manager alternative, a YouTube downloader
that lists real file sizes before you commit, or a Motrix / Prism / Mister
Download Manager alternative that stays native on Windows, macOS and Linux?
Start with the [feature matrix](#feature-matrix) below — every cell is from
each project's own documentation.

- **One file, up to 64 connections.** Ranges are handed to whichever
  connection is free, slow ones are replaced mid-flight, and a shared budget
  of 128 across all downloads stops five files starving each other.
- **Resume that checks its work.** Before old and new parts are joined, TDM
  verifies a real 206 response, matching Content-Range, and ETag /
  Last-Modified — so a changed file upstream is caught, not corrupted.
- **HTTP/1.1, HTTP/2 and HTTP/3.** The fastest protocol the server offers,
  negotiated automatically; HTTP/3 can also be selected per download.
- **Torrents without a second program.** Magnets and `.torrent` files in the
  same list, with file selection, trackers and peers before the first byte.
- **Video your way.** Every quality and audio track listed with its size
  before you choose, subtitles included — or download only the minutes you
  actually need. Live streams record as they play and stay playable.
- **A VPN inside the app.** VLESS, VMess, Trojan and Shadowsocks-2022 with
  fastest-server pick and a kill-switch. No separate VPN app, no TUN driver.
- **Browser downloads just land here.** The add-on ships inside TDM, installs
  itself on Windows, and hands links over localhost native messaging — no
  cloud relay, no account.
- **Yours to look at.** 8 themes, 9 icon sets, 5 window materials, tray
  support, 36 languages. No telemetry, no ads; passwords live in your system
  credential store.

Full tour: [features](https://titanium-download-manager.pages.dev/features) ·
[head-to-head comparison](https://titanium-download-manager.pages.dev/compare)

## Screenshots

<details>
<summary><h2>Screenshots and clips</h2></summary>


[![Download progress, dark theme](docs/media/gifs/download-progress-dark.gif)](docs/media/videos/download-progress-dark.mp4)

*One file, sixteen streams: progress window in the dark theme, recorded live.*

| [![Main window](docs/media/screenshots/windows-main.png)](docs/media/screenshots/windows-main.png) | [![Scheduler](docs/media/screenshots/scheduler-dialog.png)](docs/media/screenshots/scheduler-dialog.png) |
|---|---|
| Main window: categories on the left, queues underneath, downloads in one list | Scheduler: start a queue at 02:00, stop it at 08:00, choose what happens when it empties |

| [![Site Grabber](docs/media/screenshots/site-grabber.png)](docs/media/screenshots/site-grabber.png) | [![Batch download](docs/media/screenshots/batch-dialog.png)](docs/media/screenshots/batch-dialog.png) |
|---|---|
| Site Grabber: paste a page, review what was found, download only what you tick | Batch: a list of links, or one address pattern expanded into a numbered series |

| [![Speed limiter](docs/media/screenshots/speed-limiter-tab.png)](docs/media/screenshots/speed-limiter-tab.png) | [![Download progress detail](docs/media/screenshots/download-progress-detail.png)](docs/media/screenshots/download-progress-detail.png) |
|---|---|
| Per-download speed cap in KB/s, applied while the download runs | Every stream drawn live: range, speed and protocol per connection |

| [![VPN panel](docs/media/screenshots/vpn-panel.png)](docs/media/screenshots/vpn-panel.png) | [![Browsers](docs/media/screenshots/browsers-settings.png)](docs/media/screenshots/browsers-settings.png) |
|---|---|
| Built-in VPN: fastest server first, kill-switch on the right | Browsers: which add-ons are found, enabled, and where they live |

| [![Proxy / VPN settings](docs/media/screenshots/proxy-vpn-settings.png)](docs/media/screenshots/proxy-vpn-settings.png) | [![Appearance](docs/media/screenshots/appearance-settings.png)](docs/media/screenshots/appearance-settings.png) |
|---|---|
| Proxy and VPN options: server lists, privacy, your routes | Appearance: mode, palette, opacity, text size, nine icon sets |

| [![Playlist download](docs/media/screenshots/playlist-downloads.png)](docs/media/screenshots/playlist-downloads.png) | [![Languages](docs/media/screenshots/languages-general.png)](docs/media/screenshots/languages-general.png) |
|---|---|
| Playlist: paste the address, pick a quality, number the files | General: language follows your system locale — 36 in the list |

</details>

<details>
<summary><h2>Feature matrix</h2></summary>

TDM against Motrix, Mister Download Manager (MDM), Prism, Zajil, Free
Download Manager (FDM) and Internet Download Manager (IDM), from each
project's own documentation. "—" means no public documentation was found,
not that the feature is absent.

| Capability | TDM | Motrix | Mister DM | Prism | Zajil | FDM | IDM |
|---|---|---|---|---|---|---|---|
| License | TDM License | MIT | GPL-3.0 | MIT | GPL-3.0 | Proprietary/freemium | Proprietary (paid) |
| UI technology | Rust + Slint (native) | Electron + React | Rust + egui | Rust + Tauri/React | Rust + Tauri | Native | Native Windows |
| Windows / macOS / Linux | ✓ / ✓ / ✓ | ✓ / ✓ / ✓ | ✓ / ✓ / ✓ | ✓ / ✓ / ✓ | ✓ / ✓ / ✓ | Win/macOS/Linux | Win only |
| Segmented multi-connection | Up to 64, adaptive | Yes (aria2) | Yes | Up to 32, dynamic | Up to 32 | Yes | Yes |
| Verified resume (206/Content-Range) | ✓ strict | ✓ | ✓ | ✓ If-Range | ✓ | ✓ | ✓ |
| HTTP/1.1 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| HTTP/2 | ✓ | ✓ | — | ✓ | — | ✓ | ✓ |
| HTTP/3 / QUIC | ✓ Enabled | — | — | — | — | — | — |
| BitTorrent / magnets | ✓ librqbit | ✓ | ✓ | ✓ | ✓ | ✓ | — |
| Video extraction | ✓ + clipping | Via plugins | ✓ | ✓ yt-dlp | ✓ yt-dlp | ✓ | ✓ browser grabber |
| HLS / DASH streams | ✓ + HDS/Smooth | — | — | ✓ | — | ✓ | — |
| Embedded VPN client | VLESS/VMess/Trojan/SS2022 | — | — | — | — | — | — |
| Site grabber | ✓ | — | ✓ | ✓ | ✓ | ✓ | ✓ |
| Browser add-on | Bundled, self-installing | Store-listed | Store-listed | Store-listed | Store-listed | ✓ | ✓ |
| UI languages | 36 | 2+ | ~87 | 16 | 2 (AR-first) | ~30 | ~40 |
| Price | Free | Free | Free | Free | Free | Freemium | Paid licence |

Looking for a specific one? TDM is the free IDM alternative with HTTP/3 and
an embedded VPN; the Motrix alternative built native instead of Electron; the
Prism and Mister Download Manager alternative with verified resume and
36 languages. The [full comparison](https://titanium-download-manager.pages.dev/compare)
links the same evidence on the website.
</details>

<details>
<summary><h2>Platform support</h2></summary>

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
</details>

<details>
<summary><h2>Browser integration</h2></summary>

The browser add-on (Manifest V3) is bundled with the desktop app and bridges
to it over a localhost native-messaging channel — no cloud relay, no account.
Store status: Firefox, Edge and Chrome are submitted and in review; Opera
submission is pending. Safari support is planned for the future — it is not
available yet. See the [extensions page](https://titanium-download-manager.pages.dev/extensions)
for per-browser status and setup instructions.
</details>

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

## Support TDM

TDM is free and always will be — no ads, no account, no trial. If it saves
you time, voluntary donations help keep development independent:

**Cryptocurrency** (click to copy on the [support page](https://titanium-download-manager.pages.dev/support#donations)):

| Coin | Address |
|---|---|
| XMR (Monero) | `44c9TZ69umA7Y9hKdQuFVGBSz31D5tUDDKz35Kyv8kAJHMuZtxoKxs6XUrm8goBdRUXXa61Tt6BANVo1nVnieHE16YfB2Nv` |
| BTC (Bitcoin) | `bc1qw84zw4836km38rexl66n3a3zvhhj6ea3gukxez` |

**Hosted donations:** Ko-fi (one-time tip or recurring) and Liberapay
(recurring) — accounts not configured yet; the [support page](https://titanium-download-manager.pages.dev/support#donations)
will link them here once they are live. Donations are voluntary: TDM needs
no account and keeps no record of who gives.

---

<div align="center">
  <sub>Titanium Download Manager · anondevxx · <a href="https://titanium-download-manager.pages.dev">titanium-download-manager.pages.dev</a></sub>
</div>
