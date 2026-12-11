# SMProxy App

**English** · [Русский](README_ru.md)

> **This is the primary home of SMProxy builds.** Downloads below and `versions.json` point here. GitLab hosts current builds; the [GitHub mirror](https://github.com/SMProxy/smproxy-binary) is updated alongside GitLab.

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

**Full list of release files (all builds, sizes, checksums): https://gitlab.com/smproxy/smproxy-binary/-/packages/68033650**

| Platform | Download |
|----------|----------|
| iOS · iPadOS · macOS · Apple TV | [**App Store**](https://apps.apple.com/ru/app/smproxy/id6783880283) |
| Android · Android TV | [**Google Play**](https://play.google.com/store/apps/details?id=com.smartvpnru.app) |
| Android APK (sideload, incl. Android TV) | [SMProxy.apk](https://gitlab.com/api/v4/projects/85891243/packages/generic/release/v1.2.0/SMProxy.apk) |
| Windows 10 & 11 · x64 | [SMProxy-Setup.exe](https://gitlab.com/api/v4/projects/85891243/packages/generic/release/v1.2.0/SMProxy-Setup.exe) |
| Linux · Debian/Ubuntu | [.deb (x86_64)](https://gitlab.com/api/v4/projects/85891243/packages/generic/release/v1.2.0/SMProxy-amd64.deb) · [.deb (ARM64)](https://gitlab.com/api/v4/projects/85891243/packages/generic/release/v1.2.0/SMProxy-arm64.deb) |
| Linux · Fedora/RHEL | [.rpm (x86_64)](https://gitlab.com/api/v4/projects/85891243/packages/generic/release/v1.2.0/SMProxy-x86_64.rpm) · [.rpm (ARM64)](https://gitlab.com/api/v4/projects/85891243/packages/generic/release/v1.2.0/SMProxy-aarch64.rpm) |
| **All files of the release** — versioned builds, `latest` aliases, sizes, SHA-256 | [**Package Registry →**](https://gitlab.com/smproxy/smproxy-binary/-/packages/68033650) |

Install on Linux from the terminal:

```bash
sudo dpkg -i ./SMProxy-amd64.deb    # Debian / Ubuntu, x86_64
sudo rpm -U ./SMProxy-x86_64.rpm    # Fedora / RHEL, x86_64
```

Checksums live in [`SHA256SUMS.txt`](https://gitlab.com/smproxy/smproxy-binary/-/raw/main/SHA256SUMS.txt) and current version numbers in [`versions.json`](https://gitlab.com/smproxy/smproxy-binary/-/raw/main/versions.json). The GitLab downloads above are the current release source.

## Latest changes


### 2026-12-11 — Added Sudoku, Snell 6, TrustTunnel and ShadowQUIC

Android 3.0.12 (660) · Windows/Linux 2.0.80 (432) · Apple 3.0.76 (511) · Lite iOS 1.0.4 (13) · Browser 0.1.10

- Added Sudoku, Snell 6, TrustTunnel and ShadowQUIC. TrustTunnel supports HTTP/3; Sudoku supports HTTP/HTTPS and WebSocket masking. Added Gecko support for Hysteria 2. The new protocols support link, file, QR-code and encrypted configuration imports.

Documentation: [Protocols](https://smproxy.io/protocols.html), [Link formats](https://docs.smproxy.io/en/dev-docs/link-formats/).

### 2026-12-10 — Added server filters by country, protocol and transport

Android 3.0.10 (657) · Windows/Linux 2.0.77 (429) · Apple 3.0.73 (508) · Lite iOS/tvOS 1.0.1 (10) · Browser 0.1.7

Apple / Lite / extensions: store review.

- Added server filters by country, protocol and transport. [Docs](https://docs.smproxy.io/en/settings/subscriptions/)
- Windows/Linux: Fixed line breaks in subscription announcements.
- Lite iOS/tvOS: On first launch, subscriptions are automatically copied from an installed SMProxy app.

### 2026-12-09 — Added startup recovery when saved data cannot be decrypted

Windows 2.0.76 (428)

- Added startup recovery when saved data cannot be decrypted. Existing files are preserved in a recovery folder before new storage is created.

### 2026-12-06 — WireGuard and AmneziaWG now use a 25-second keepalive when none is specified in the configuration

Windows/Linux 2.0.73 (425), Android 3.0.8 (654)

- WireGuard and AmneziaWG now use a 25-second keepalive when none is specified in the configuration. Explicit values, including disabling keepalive, are preserved.

Documentation: [Connection](https://docs.smproxy.io/en/settings/connection/).

### 2026-12-06 — Added experimental NaiveProxy, Mieru and HTTP/HTTPS proxy support, including QR codes and encrypted imports

Windows/Linux 2.0.72 (424), Android 3.0.7 (653)

- Added experimental NaiveProxy, Mieru and HTTP/HTTPS proxy support, including QR codes and encrypted imports.
- The ‘Connected’ status now appears after verifying data transfer through the VPN. Added checking and server-unavailable states with retries. The tunnel and connection timer are preserved.

Documentation: [Link formats](https://docs.smproxy.io/en/dev-docs/link-formats/).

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
- Issues with a build — [open an issue](https://gitlab.com/smproxy/smproxy-binary/-/issues)

---

© RB Media FZC LLC · [smproxy.io](https://smproxy.io)


<!-- browser-extension-links -->
## Browser extension

[Chrome / Edge](https://chromewebstore.google.com/detail/smproxy/cjoagcphajeoichphainpmheoeadjlkp) · [Firefox](https://addons.mozilla.org/en-US/firefox/addon/smproxy/) · [Setup and features](https://smproxy.io/browser-extension.html)

[Chromium ZIP · 0.1.6](https://gitlab.com/api/v4/projects/85891243/packages/generic/browser-extension/0.1.6/SMProxy-Browser-Chromium-Store-0.1.6.zip) · [Firefox ZIP · 0.1.6](https://gitlab.com/api/v4/projects/85891243/packages/generic/browser-extension/0.1.6/SMProxy-Browser-Firefox-Store-0.1.6.zip) · [SHA-256](https://gitlab.com/api/v4/projects/85891243/packages/generic/browser-extension/0.1.6/SHA256SUMS-browser-0.1.6.txt)

ZIP packages are for manual testing and development; normal Firefox installation uses Add-ons.
<!-- /browser-extension-links -->
