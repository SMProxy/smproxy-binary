# SMProxy App

**English** · [Русский](README_ru.md)

> **SMProxy builds on GitHub.** Downloads below use GitHub Releases. [GitLab is the primary distribution site](https://gitlab.com/smproxy/smproxy-binary). Automatic app updates continue to use GitLab.

**A fast and simple VPN client for VLESS, Reality, VMess, Trojan, Shadowsocks, WireGuard, AmneziaWG, Hysteria2, TUIC v5, AnyTLS, NaiveProxy, Mieru, Sudoku, Snell 6, TrustTunnel, ShadowQUIC, SOCKS and HTTP/HTTPS proxies — on every device you own.**

### 🌐 Website — **https://smproxy.io**

SMProxy App is a client, the way a mail app is a client. It ships **no servers of its own** and has no built-in connection: you import a configuration from your own provider — by subscription link, QR code or manually — pick a server and connect in one tap. Connections are handled by the **Xray** core.

No subscriptions to buy, no in-app purchases, no accounts.

## Protocols

**VLESS** · **Reality** · **VMess** · **Trojan** · **Shadowsocks** · **WireGuard** · **AmneziaWG** · **Hysteria2** · **TUIC v5** · **AnyTLS** · **NaiveProxy** · **Mieru** · **Sudoku** · **Snell 6** · **TrustTunnel** · **ShadowQUIC** · **SOCKS** · **HTTP/HTTPS** — broad protocol support on a single Xray core.

**AmneziaWG** is WireGuard with obfuscation: the same speed and simplicity, but the traffic is much harder to fingerprint — useful where plain WireGuard is recognised and blocked. Add a server by `wireguard://` link, QR code or config file; obfuscation parameters come from your provider.

## Features

- **All platforms** — iPhone, iPad, Mac, Apple TV, Android, Android TV, Windows and Linux, with a native interface on each
- **Easy import** — add configs by link, QR code or manually; subscriptions refresh automatically
- **Split routing** — send only what you choose through the tunnel, by domain, IP or CIDR (with geoip/geosite rules), and per-app on Android
- **Censorship bypass** — AmneziaWG obfuscation, TLS fragmentation and noise packets, so a connection isn't recognised by its signature
- **No added overhead** — the app doesn't slow down the connection your server provides
- **Traffic statistics and per-server ping**, so you can pick the fastest node
- **Phone-to-TV pairing** — keyboard-free setup on the big screen
- **Built-in help that works offline** — searchable answers for problems and settings, available exactly when the tunnel is down
- **Light / dark themes**, English and Russian

## Privacy

- The app keeps **no logs** of your activity
- Your configurations **stay on your device**
- **No data shared** with third parties

## Download

**Full list of release files (all builds, sizes, checksums): https://github.com/SMProxy/smproxy-binary/releases/tag/v1.2.0**

| Platform | Download |
|----------|----------|
| iOS · iPadOS · macOS · Apple TV | [**App Store**](https://apps.apple.com/ru/app/smproxy/id6783880283) |
| Android · Android TV | [**Google Play**](https://play.google.com/store/apps/details?id=com.smartvpnru.app) |
| Android APK (sideload, incl. Android TV) | [SMProxy.apk](https://github.com/SMProxy/smproxy-binary/releases/download/v1.2.0/SMProxy.apk) |
| Windows 10 & 11 · x64 | [SMProxy-Setup.exe](https://github.com/SMProxy/smproxy-binary/releases/download/v1.2.0/SMProxy-Setup.exe) |
| Linux · Debian/Ubuntu | [.deb (x86_64)](https://github.com/SMProxy/smproxy-binary/releases/download/v1.2.0/SMProxy-amd64.deb) · [.deb (ARM64)](https://github.com/SMProxy/smproxy-binary/releases/download/v1.2.0/SMProxy-arm64.deb) |
| Linux · Fedora/RHEL | [.rpm (x86_64)](https://github.com/SMProxy/smproxy-binary/releases/download/v1.2.0/SMProxy-x86_64.rpm) · [.rpm (ARM64)](https://github.com/SMProxy/smproxy-binary/releases/download/v1.2.0/SMProxy-aarch64.rpm) |
| **All files of the release** — versioned builds, `latest` aliases, sizes, SHA-256 | [**GitHub Releases →**](https://github.com/SMProxy/smproxy-binary/releases/tag/v1.2.0) |

Install on Linux from the terminal:

```bash
sudo dpkg -i ./SMProxy-amd64.deb    # Debian / Ubuntu, x86_64
sudo rpm -U ./SMProxy-x86_64.rpm    # Fedora / RHEL, x86_64
```

Checksums live in [`SHA256SUMS.txt`](https://github.com/SMProxy/smproxy-binary/raw/refs/heads/main/SHA256SUMS.txt) and current version numbers in [`versions.json`](https://github.com/SMProxy/smproxy-binary/raw/refs/heads/main/versions.json). The GitHub links above provide mirrored builds; automatic-update URLs in metadata remain on GitLab.

## Latest changes











### 2026-12-14 — Fixed importing subscriptions containing ShadowQUIC, Snell, Sudoku and TrustTunnel links on Windows and Linux

Windows/Linux 2.0.88 (440)

- Fixed importing subscriptions containing ShadowQUIC, Snell, Sudoku and TrustTunnel links on Windows and Linux.

Documentation: [Protocols and imports](https://docs.smproxy.io/en/dev-docs/link-formats/).

### 2026-12-14 — VPN connections use saved configurations without waiting for subscription updates. Fixed connecting from the Android tile when opening the app

Apple Full 3.0.84 (519) · SMProxy Lite 1.0.12 (21) · Android 3.0.17 (666) · Windows/Linux 2.0.87 (439) · Browser 0.1.14

- VPN connections use saved configurations without waiting for subscription updates. Fixed connecting from the Android tile when opening the app.

Documentation: [Connection](https://docs.smproxy.io/en/settings/connection/).

### 2026-12-13 — Expanded compatibility with subscription headers from Mikan and other panels: group quotas, server sections, branding, device and cache statuses. SMProxy headers retain priority

Apple Full 3.0.83 (518) · SMProxy Lite 1.0.11 (20) · Android 3.0.16 (665) · Windows/Linux 2.0.86 (438) · Browser 0.1.13

- Expanded compatibility with subscription headers from Mikan and other panels: group quotas, server sections, branding, device and cache statuses. SMProxy headers retain priority.

Documentation: [Subscription metadata](https://docs.smproxy.io/en/dev-docs/subscription-metadata/).

### 2026-12-13 — Copied connection errors now include brief diagnostics and recent events. Essential failure stages remain available when logging is disabled

Apple Full 3.0.82 (517) · SMProxy Lite 1.0.10 (19) · Android 3.0.15 (664) · Windows/Linux 2.0.85 (437)

- Copied connection errors now include brief diagnostics and recent events. Essential failure stages remain available when logging is disabled.

Documentation: [Connection checks](https://docs.smproxy.io/en/settings/connection/).

### 2026-12-12 — Server availability checks no longer run continuously in the background. Checks resume when the app is opened

Apple Full 3.0.79 (514) · SMProxy Lite 1.0.7 (16)

- Server availability checks no longer run continuously in the background. Checks resume when the app is opened.

Documentation: [Connection checks](https://docs.smproxy.io/en/settings/connection/).

## Getting started

1. Get a configuration from your provider (subscription link, QR code or config file).
2. Add it to the app — paste the link, scan the QR code or enter it manually.
3. Choose a server and connect.

Setup guides and FAQ: [smproxy.io](https://smproxy.io)

## Support the project

SMProxy App is free, has no ads and no in-app purchases. If it is useful to you, a donation helps keep development going. **USDT / USDC are preferred.**

| Network | Address |
|---------|---------|
| **USDT/USDC · TRC-20** (Tron) | `TAayuwHP1cz5VxsNmVTE2dtkEiPZnTjbeH` |
| **USDT/USDC · BEP-20** (BNB Smart Chain) | `0xa0C15221e3BA172CEC1D97a63a0bFCD6f81f19A2` |
| **USDT/USDC · ERC-20** (Ethereum) | `0xC408F74434A382BaB2b80f236997CfbA017e230A` |
| **USDT/USDC · Solana** | `D9kB6YrsPcrW1FrgqyuttaZRw3RHNeS5Dj28CqnsmRWh` |
| **BTC** (SegWit) | `bc1qjvlc30t8unn9k9dan284c0y0602a05ks3snwa8` |
| **LTC** (SegWit) | `ltc1qxg8qngw253885m0tm2w8luszmsag5yesh3k804` |

⚠️ Always send on the matching network — funds sent to the wrong network cannot be recovered.

## Support

- Website — [smproxy.io](https://smproxy.io)
- Issues with a build — [open an issue](https://github.com/SMProxy/smproxy-binary/issues)

---

© RB Media FZC LLC · [smproxy.io](https://smproxy.io)


<!-- browser-extension-links -->
## Browser extension

[Chrome / Edge](https://chromewebstore.google.com/detail/smproxy/cjoagcphajeoichphainpmheoeadjlkp) · [Firefox](https://addons.mozilla.org/en-US/firefox/addon/smproxy/) · [Setup and features](https://smproxy.io/browser-extension.html)

[Chromium ZIP · 0.1.14](https://github.com/SMProxy/smproxy-binary/releases/download/browser-extension-0.1.14/SMProxy-Browser-Chromium-Store-0.1.14.zip) · [Firefox ZIP · 0.1.14](https://github.com/SMProxy/smproxy-binary/releases/download/browser-extension-0.1.14/SMProxy-Browser-Firefox-Store-0.1.14.zip) · [SHA-256](https://github.com/SMProxy/smproxy-binary/releases/download/browser-extension-0.1.14/SHA256SUMS-browser-0.1.14.txt)

ZIP packages are for manual testing and development; normal Firefox installation uses Add-ons.
<!-- /browser-extension-links -->
