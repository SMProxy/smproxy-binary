# SMProxy App

> **This is the primary home of SMProxy builds.** Downloads below and `versions.json` point here. A copy is mirrored to [github.com/SMProxy/smproxy-binary](https://github.com/SMProxy/smproxy-binary), which may be unreachable in some regions.

**A fast and simple VPN client for VLESS, Reality, VMess, Trojan, Shadowsocks, WireGuard and AmneziaWG — on every device you own.**

### 🌐 Website — **https://smproxy.io**

SMProxy App is a client, the way a mail app is a client. It ships **no servers of its own** and has no built-in connection: you import a configuration from your own provider — by subscription link, QR code or manually — pick a server and connect in one tap. Connections are handled by the **Xray** core.

No subscriptions to buy, no in-app purchases, no accounts.

## Protocols

**VLESS** · **Reality** · **VMess** · **Trojan** · **Shadowsocks** · **WireGuard** · **AmneziaWG** — broad protocol support on a single Xray core.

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

Checksums live in [`SHA256SUMS.txt`](https://gitlab.com/smproxy/smproxy-binary/-/raw/main/SHA256SUMS.txt) and current version numbers in [`versions.json`](https://gitlab.com/smproxy/smproxy-binary/-/raw/main/versions.json). A mirrored copy of each release is also pushed to [GitHub Releases](https://github.com/SMProxy/smproxy-binary/releases/latest).

## Changelog

**Current builds:** Android 2.0.5 (454) · Windows / Linux 2.0.2 (222) · iOS / macOS / tvOS 2.0.14 (329) on the App Store, 2.0.15 in TestFlight

### 2.0.5 — Android 454 · 2.0.2 — Windows/Linux 222 (September 23)
- WireGuard servers are labelled by config content: "WireGuard" or "AmneziaWG" with its version (1.0 / 1.5 / 2.0 / 3.0 / 3.1).
- Ping checks only what you asked for: the subscription whose button you pressed, or a single server from its "…" menu.
- Adding a single server by link with your own name keeps that name; two active subscriptions no longer re-send each other's notifications.
- A subscription URL that returns a plain WireGuard/AmneziaWG .conf is imported and shown under "My servers".
- Empty screen: an "Ask the assistant" card — the built-in help answers even when you are offline.
- Renaming a single server renames the server itself and survives refreshes; Android settings no longer hide the last section under the navigation bar; "View config" shows a plain .conf as is.
- Windows/Linux: "Connected to …" and a green pause button when connected; help window and DoH pre-resolution fixed; AmneziaWG-capable core for ping and proxy-only mode; the tunnel adapter no longer gets an IPv6 gateway when the server has no IPv6; ICMP ping goes through WireGuard for real; QR from an image file in the add dialog.
- Adding a single server by link with your own name: the name you typed is now the server's name.
- Two active subscriptions: one provider's check-in no longer re-sends the other provider's notifications; the inbox shows both.
- Windows/Linux: Help button and DoH pre-resolution of server addresses work again (both crashed silently); the "…" menu of single servers is no longer clipped.
- Windows/Linux: WireGuard server without IPv6 on a machine with IPv6 — browsers no longer fail with "secure connection error"; DNS returns IPv4 only for such a server, nothing bypasses the tunnel.


### 2.0.2 — Android 328, Windows/Linux 158 (August 26)

- Moved to **smproxy.io** as the main domain. The old smproxy.com stays as a fallback, so
  nothing breaks for anyone who hasn't updated yet.

### 2.0.2 — Android 327, Windows/Linux 157 (August 26)

- **Share a subscription link** — copy it or send it to another app straight from the
  subscription menu. Hidden subscriptions (encrypted links, or when the provider asked to
  hide the URL) don't offer it, since their address is deliberately not shown.
- Apple TV now shows an update banner when a newer version is on the App Store — it had
  none before.

### 2.0.2 — Android 326, Windows/Linux 156 (August 26)

- **Built-in Help that works without internet.** Search across common problems and every
  setting, right inside the app — because the moment you need help is usually the moment
  the tunnel is down and no website will load. The page ships with the app and quietly
  refreshes itself from the site, so answers stay current without a new build.
- Help is reachable from the toolbar next to Settings, from Settings itself, and — on
  Android — from the connection log and the empty screen.
- Default DNS resolver changed to **dnsforge.de** instead of Quad9. The previous one stopped answering our client, which made connecting wait on a reply that never came.
- New **"Fallback DoH resolvers"** setting — if the provider's resolver doesn't answer, the address is looked up through a built-in list. Off by default.
- Fixed downloading a routing profile by link: the downloaded profile was not being applied.
- Android: faster connection — service requests no longer wait on a tunnel that isn't up yet.
- Android: fixed a false "update available" prompt offering an older build.
- More detailed log entries: which resolver returned the address, which path the request took, and why a profile failed to update.

### 2.0.1 — Android 316, Windows/Linux 153 (August 25)

- **AmneziaWG support** — WireGuard with obfuscation that hides your traffic from blocking. Add servers by link, QR code or config file.
- **Routing profiles**: a single profile sets the whole rule set — what goes direct, what goes through the tunnel, what gets blocked. A profile can be assigned to an individual subscription, imported by link or QR code, and deleted.
- All DNS settings in one place: leak protection, DNS-over-HTTPS and server address lookup.
- Noise packets and TLS fragmentation — ways around signature-based blocking.
- Custom server order in the list, set by your subscription provider.
- Exclusions now always take priority over profile rules: an address you add by hand goes exactly where you sent it.
- A clear message when a profile is missing the data it needs, with the option to connect without routing.
- "View config" now shows settings in readable form.
- A dedicated tab with the connection log — helps when something doesn't work.
- More reliable WireGuard connections: fixed failures on disconnect.
- Updated connection core.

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
