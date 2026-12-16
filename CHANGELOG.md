# SMProxy — Changelog

**English** · [Русский](CHANGELOG_ru.md)

Release history across Apple, Android, Windows and Linux. Apple TestFlight availability and App Store production releases are separate; current published download metadata is in [versions.json](versions.json).

## 2026-12-16 — Fixed loading the ShadowQUIC library when connecting on Windows

Windows 2.0.89 (441)

- Fixed loading the ShadowQUIC library when connecting on Windows.

Documentation: [Link formats](https://docs.smproxy.io/en/dev-docs/link-formats/).

## 2026-12-14 — Fixed importing subscriptions containing ShadowQUIC, Snell, Sudoku and TrustTunnel links on Windows and Linux

Windows/Linux 2.0.88 (440)

- Fixed importing subscriptions containing ShadowQUIC, Snell, Sudoku and TrustTunnel links on Windows and Linux.

Documentation: [Protocols and imports](https://docs.smproxy.io/en/dev-docs/link-formats/).

## 2026-12-14 — VPN connections use saved configurations without waiting for subscription updates. Fixed connecting from the Android tile when opening the app

Apple Full 3.0.84 (519) · SMProxy Lite 1.0.12 (21) · Android 3.0.17 (666) · Windows/Linux 2.0.87 (439) · Browser 0.1.14

- VPN connections use saved configurations without waiting for subscription updates. Fixed connecting from the Android tile when opening the app.

Documentation: [Connection](https://docs.smproxy.io/en/settings/connection/).

## 2026-12-13 — Expanded compatibility with subscription headers from Mikan and other panels: group quotas, server sections, branding, device and cache statuses. SMProxy headers retain priority

Apple Full 3.0.83 (518) · SMProxy Lite 1.0.11 (20) · Android 3.0.16 (665) · Windows/Linux 2.0.86 (438) · Browser 0.1.13

- Expanded compatibility with subscription headers from Mikan and other panels: group quotas, server sections, branding, device and cache statuses. SMProxy headers retain priority.

Documentation: [Subscription metadata](https://docs.smproxy.io/en/dev-docs/subscription-metadata/).

## 2026-12-13 — Copied connection errors now include brief diagnostics and recent events. Essential failure stages remain available when logging is disabled

Apple Full 3.0.82 (517) · SMProxy Lite 1.0.10 (19) · Android 3.0.15 (664) · Windows/Linux 2.0.85 (437)

- Copied connection errors now include brief diagnostics and recent events. Essential failure stages remain available when logging is disabled.

Documentation: [Connection checks](https://docs.smproxy.io/en/settings/connection/).

## 2026-12-12 — Server availability checks no longer run continuously in the background. Checks resume when the app is opened

Apple Full 3.0.79 (514) · SMProxy Lite 1.0.7 (16)

- Server availability checks no longer run continuously in the background. Checks resume when the app is opened.

Documentation: [Connection checks](https://docs.smproxy.io/en/settings/connection/).

## 2026-12-12 — Added a simple HTTP, HTTPS and SOCKS proxy connection form with automatic field filling from a pasted proxy string

Browser extension 0.1.12

- Added a simple HTTP, HTTPS and SOCKS proxy connection form with automatic field filling from a pasted proxy string.

Documentation: [Browser extension](https://docs.smproxy.io/en/browser-extension/).

## 2026-12-12 — Fixed support for custom ALPN in ShadowQUIC links

Android 3.0.13 (662) · Windows/Linux 2.0.83 (435)

- Fixed support for custom ALPN in ShadowQUIC links.

Documentation: [Link formats](https://docs.smproxy.io/en/dev-docs/link-formats/).

## 2026-12-11 — Fixed Windows virtual network adapter recovery when startup reports ‘The file already exists’

Windows 2.0.82 (434)

- Fixed Windows virtual network adapter recovery when startup reports ‘The file already exists’.

Documentation: [VPN connection](https://docs.smproxy.io/en/settings/connection/).

## 2026-12-11 — Added manual server selection for automatic profiles from one or more subscriptions

Android 3.0.13 (661) · Windows/Linux 2.0.81 (433) · Apple 3.0.77 (512) · SMProxy Lite 1.0.5 (14)

- Added manual server selection for automatic profiles from one or more subscriptions. Search and filters preserve the selected set.

Documentation: [Automatic server selection](https://docs.smproxy.io/en/settings/subscriptions/).

## 2026-12-11 — Added Sudoku, Snell 6, TrustTunnel and ShadowQUIC

Android 3.0.12 (660) · Windows/Linux 2.0.80 (432) · Apple 3.0.76 (511) · Lite iOS 1.0.4 (13) · Browser 0.1.10

- Added Sudoku, Snell 6, TrustTunnel and ShadowQUIC. TrustTunnel supports HTTP/3; Sudoku supports HTTP/HTTPS and WebSocket masking. Added Gecko support for Hysteria 2. The new protocols support link, file, QR-code and encrypted configuration imports.

Documentation: [Protocols](https://smproxy.io/protocols.html), [Link formats](https://docs.smproxy.io/en/dev-docs/link-formats/).

## 2026-12-10 — Added server filters by country, protocol and transport

Android 3.0.10 (657) · Windows/Linux 2.0.77 (429) · Apple 3.0.73 (508) · Lite iOS/tvOS 1.0.1 (10) · Browser 0.1.7

Apple / Lite / extensions: store review.

- Added server filters by country, protocol and transport. [Docs](https://docs.smproxy.io/en/settings/subscriptions/)
- Windows/Linux: Fixed line breaks in subscription announcements.
- Lite iOS/tvOS: On first launch, subscriptions are automatically copied from an installed SMProxy app.

## 2026-12-09 — Added startup recovery when saved data cannot be decrypted

Windows 2.0.76 (428)

- Added startup recovery when saved data cannot be decrypted. Existing files are preserved in a recovery folder before new storage is created.

## 2026-12-06 — WireGuard and AmneziaWG now use a 25-second keepalive when none is specified in the configuration

Windows/Linux 2.0.73 (425), Android 3.0.8 (654)

- WireGuard and AmneziaWG now use a 25-second keepalive when none is specified in the configuration. Explicit values, including disabling keepalive, are preserved.

Documentation: [Connection](https://docs.smproxy.io/en/settings/connection/).

## 2026-12-06 — Added experimental NaiveProxy, Mieru and HTTP/HTTPS proxy support, including QR codes and encrypted imports

Windows/Linux 2.0.72 (424), Android 3.0.7 (653)

- Added experimental NaiveProxy, Mieru and HTTP/HTTPS proxy support, including QR codes and encrypted imports.
- The ‘Connected’ status now appears after verifying data transfer through the VPN. Added checking and server-unavailable states with retries. The tunnel and connection timer are preserved.

Documentation: [Link formats](https://docs.smproxy.io/en/dev-docs/link-formats/).

## 2026-12-04 — While the app is open, it checks the connected server and displays its latency

Apple 3.0.64–3.0.66 (498–500), Android 3.0.4 (647–649), Windows/Linux 2.0.67–2.0.69 (419–421)

- While the app is open, it checks the connected server and displays its latency. If the server does not respond, it shows ‘Server unavailable’. The check does not disconnect or restart the VPN.

Documentation: [Connection](https://docs.smproxy.io/en/settings/connection/).

## 2026-12-04 — The app now launches after successful installation without a final setup screen

Windows 2.0.59–2.0.66 (411–418)

- The app now launches after successful installation without a final setup screen. Improved network preparation before connecting after an update.

Documentation: [Updating the application](https://docs.smproxy.io/en/settings/).

## 2026-12-03 — Added a Windows silent update service with automatic app restart and rollback if startup fails

Windows 2.0.58 (410)

- Added a Windows silent update service with automatic app restart and rollback if startup fails. One installer run is required to install the service.

Documentation: [Updating the application](https://docs.smproxy.io/en/settings/).

## 2026-12-03 — Routing profile changes take effect the next time the tunnel starts

iOS/tvOS 3.0.62 (496), macOS 3.0.63 (497), Android 3.0.4 (646), Windows/Linux 2.0.57 (409)

- Routing profile changes take effect the next time the tunnel starts. Active connections keep their existing routing rules and DNS settings.

Documentation: [Routing profiles](https://docs.smproxy.io/en/settings/routing-profiles/).

## 2026-12-03 — Removed the mandatory VPN connectivity check that caused connections to be stopped incorrectly

Apple 3.0.61 (495), Android 3.0.4 (645), Windows/Linux 2.0.56 (408)

- Removed the mandatory VPN connectivity check that caused connections to be stopped incorrectly.

Documentation: [Connection](https://docs.smproxy.io/en/settings/connection/).

## 2026-12-03 — The ‘Connected’ status now appears after verifying data transfer through the VPN

Apple 3.0.60 (494), Android 3.0.4 (644), Windows/Linux 2.0.55 (407)

- The ‘Connected’ status now appears after verifying data transfer through the VPN. If connectivity cannot be verified, the failed connection is stopped with an error.

Documentation: [Connection](https://docs.smproxy.io/en/settings/connection/).

## 2026-12-03 — Fixed the auto-connect animation at startup. Prevented incompatible local Mux settings for VLESS Vision TCP connections; subscription settings retain priority

Apple 3.0.59 (493), Android 3.0.3 (643), Windows/Linux 2.0.54 (406)

- Fixed the auto-connect animation at startup. Prevented incompatible local Mux settings for VLESS Vision TCP connections; subscription settings retain priority.

Documentation: [Multiplexing](https://docs.smproxy.io/en/settings/multiplexing/).

## 2026-12-02 — Fixed importing routing profiles from subscriptions when extra text follows the link in the header

Apple 3.0.58 (492), Android 3.0.2–3.0.3 (641–642), Windows/Linux 2.0.53 (405)

- Fixed importing routing profiles from subscriptions when extra text follows the link in the header.

Documentation: [Routing profiles](https://docs.smproxy.io/en/dev-docs/routing-profiles/).

## 2026-11-30 — Fixed the timer reset for new connections when toggling VPN through the Android tile or iPhone widget

Apple 3.0.56–3.0.57 (490–491), Android 3.0.1–3.0.2 (638–640), Windows/Linux 2.0.50–2.0.51 (402–403)

- Fixed the timer reset for new connections when toggling VPN through the Android tile or iPhone widget. Opening the app and automatic recovery preserve the timer.

Documentation: [Connection](https://docs.smproxy.io/en/settings/connection/).

## 2026-11-30 — Added notifications for new support replies with direct access to the conversation and duplicate protection

Apple 3.0.55 (489), Android 3.0.1 (637), Windows/Linux 2.0.48–2.0.49 (400–401)

- Added notifications for new support replies with direct access to the conversation and duplicate protection. Updated the Android VPN tile status and macOS bottom navigation.

Documentation: [Support](https://docs.smproxy.io/en/settings/provider-support/).

## 2026-11-30 — Fixed unnecessary reconnections when opening the app

Apple 3.0.54 (488), Android 3.0.1 (636), Windows 2.0.45–2.0.47 (397–399), Linux 2.0.45–2.0.46 (397–398)

- Fixed unnecessary reconnections when opening the app. Active VPN sessions and connection timers are preserved.

Documentation: [Connection](https://docs.smproxy.io/en/settings/connection/).

## 2026-11-30 — Updated bundled geodata

Apple 3.0.54 (487), Android 3.0.1 (635), Windows/Linux 2.0.44 (396)

- Updated bundled geodata. Fixed a false ‘No server selected’ error on iPhone when subscription metadata changes.

Documentation: [GeoIP / GeoSite](https://docs.smproxy.io/en/dev-docs/geoip-geosite/) · [Connection](https://docs.smproxy.io/en/settings/connection/).

## 2026-11-29 — XMUX settings in XHTTP

Apple 3.0.53 (485), iOS 3.0.54 (486), Android 3.0.1 (627–634), Windows/Linux 2.0.43 (395)

- Fixed XMUX settings in XHTTP profiles with advanced parameters. Provider settings retain priority.

Documentation: [Connection](https://docs.smproxy.io/en/settings/connection/).

## 2026-11-29 — VPN connectivity checks

Android 3.0.1 (626)

- Added VPN connectivity checks and tunnel recovery after a confirmed failure.

Documentation: [Connection](https://docs.smproxy.io/en/settings/connection/).

## 2026-11-28 — App swipe and VPN notification

Android 3.0.1 (625)

- Added an option to disconnect VPN when swiping the app away from recent apps. VPN keeps running by default. Fixed notification cleanup after VPN stops.

Documentation: [Connection](https://docs.smproxy.io/en/settings/connection/).

## 2026-11-28 — VPN recovery

Apple 3.0.52 (484), Android 3.0.1 (624)

- Fixed VPN recovery after brief internet outages and network changes on mobile devices. The selected server and connection timer are preserved.

Documentation: [Connection](https://docs.smproxy.io/en/settings/connection/).

## 2026-11-27 — Glass appearance

Apple 3.0.50–3.0.52 (477–483), Android 3.0.1 (617–623), Windows/Linux 2.0.37–2.0.42 (389–394)

- Updated the glass appearance of the interface. The Favorites tab is now called Connection. Fixed the size of the support close button.

Documentation: [Glass appearance](https://docs.smproxy.io/en/settings/privacy-data-appearance/).

## 2026-11-27 — Subscription appearance

Apple 3.0.50 (475–476), Android 3.0.1 (615–616), Windows/Linux 2.0.35–2.0.36 (387–388)

- Provider button styles, text sizes and spacing apply only to their subscription. Clarified the separation between subscription and app settings.

Documentation: [Subscription appearance](https://docs.smproxy.io/en/dev-docs/subscription-appearance/).

## 2026-11-27 — In-app provider support

Apple 3.0.49 (465–466), Android 3.0.1 (601–604), Windows/Linux 2.0.27–2.0.28 (379–380)

- Added in-app provider support: encrypted conversations, attachments and reply history.
- Fixed VPN shutdown on Android: a stuck tunnel no longer prevents other VPN apps from connecting.
- Updated the dark theme on mobile. Tabs are renamed Subscriptions and Favorites and reordered. Fixed the desktop interface freezing while disconnecting VPN.

Documentation: [Subscriptions and support](https://docs.smproxy.io/en/settings/subscriptions/).

## 2026-11-26 — Geo database recovery

Apple 3.0.48 (464), Android 3.0.1 (600), Windows/Linux 2.0.26 (378)

- Added geo database retries after connecting without geo-based rules when downloading before connection failed.

Documentation: [GeoIP / GeoSite loading](https://docs.smproxy.io/en/dev-docs/geoip-geosite/).

## 2026-11-25 — Plain VLESS compatibility

Apple3.0.46(462), Android3.0.1(598), Windows/Linux2.0.23(375)

- Restored compatibility with VLESS configurations without TLS or additional encryption.

Documentation: [VLESS without TLS](https://docs.smproxy.io/en/dev-docs/link-formats/#plain-vless).

## 2026-11-24 — Local public-key encryption with crypt2

Apple3.0.45(460), Android3.0.1(596), Windows/Linux2.0.21(373)

- Added crypt2: subscriptions and header values can be encrypted locally with a public key without calling the SMProxy API. Compatibility with crypt1 is preserved.

Documentation: [crypt2 format, public key and local encryption examples](https://docs.smproxy.io/en/dev-docs/deep-links-smproxy/#crypt2-local-public-key-encryption).

## 2026-11-23 — Windows connections and tray menu

Windows/Linux 2.0.15 (367)

- Fixed VLESS and other TCP-based protocol connections on Windows while the VPN is active.
- Removed native tray-menu animations and redundant icon and tooltip updates.

Documentation: [Connection settings](https://docs.smproxy.io/en/settings/connection/).

## 2026-11-23 — System DNS for server addresses

Android 3.0.1 (594) · Windows/Linux 2.0.11 (363) · Apple 3.0.43 (458, TestFlight)

- Fixed connections to servers with domain names by adding system DNS resolution independent of the VPN.

Documentation: [Connection settings](https://docs.smproxy.io/en/settings/connection/).

## 2026-11-20 — Recovery after switching networks

Windows/Linux 2.0.2 (327)

- Added automatic VPN recovery when switching network adapters. Grouped font size and spacing settings into collapsible sections.

Documentation: [Settings](https://docs.smproxy.io/en/settings/connection/).

## 2026-11-20 — Download reliability

Android 3.0.1 (569–570) · Windows/Linux 2.0.2 (326) · Apple 3.0.39 (436, TestFlight)

- Improved subscription, geo database and routing profile downloads and update checks. Added safeguards against freezes on network errors and duplicate concurrent requests.

Documentation: [Settings](https://docs.smproxy.io/en/settings/).

## 2026-11-20 — Configuration import errors

Windows 2.0.2 (324)

- Fixed error messages when importing local configurations and individual server links.

Documentation: [Settings](https://docs.smproxy.io/en/settings/).

## 2026-11-20 — AmneziaWG connections and Windows responsiveness

Windows 2.0.2 (323)

- Fixed WireGuard/AmneziaWG connections and UI freezes when connecting fails.

Documentation: [Settings](https://docs.smproxy.io/en/settings/).

## 2026-11-19 — Network recovery

Windows/Linux 2.0.2 (322)

- Fixed VPN behavior when the network adapter disconnects and reconnects.

Documentation: [VPN settings](https://docs.smproxy.io/en/settings/).

## 2026-11-19 — Launch window and Settings navigation

Windows 2.0.2 (320–321)

- Fixed the app window opening on launch and preserved Settings scroll position when returning from subpages.

Documentation: [Settings](https://docs.smproxy.io/en/settings/).

## 2026-11-19 — Connection fixes and diagnostics

Apple 3.0.37 (432) · Android 3.0.1 (566) · Windows/Linux 2.0.2 (319)

- Fixed Hysteria 2 port hopping and QUIC connections through low-MTU VPNs. Connection errors now remain visible and can be copied.

On tvOS, share errors using a QR code.

Documentation: [Connection and errors](https://docs.smproxy.io/en/settings/connection/).

## 2026-11-18 — AnyTLS and core update

Apple 3.0.35 (421–430) · Android 3.0.1 (557–565) · Windows/Linux 2.0.2 (310–318)

- Added AnyTLS support, including plain, encrypted, and Base64 links. Updated the Xray core to 26.11.9.

Documentation: [AnyTLS, JSON, Base64 and encrypted links](https://docs.smproxy.io/en/dev-docs/link-formats/).

## 2026-11-18 — Optional app VPN access restrictions

Android 3.0.1 (555–556)

- Added optional VPN access restrictions for unselected apps. Enable them in the selected-apps-only VPN mode.

Documentation: [Split routing](https://docs.smproxy.io/en/settings/split-routing/).

## 2026-11-18 — Connection status after server selection

Apple 3.0.33–3.0.34 (419–420) · Android 3.0.1 (554) · Windows/Linux 2.0.2 (307–309)

- Selecting a server now opens Home with the connection status.

Documentation: [Subscriptions](https://docs.smproxy.io/en/settings/subscriptions/).

## 2026-11-17 — Windows / Android

Android 3.0.1 (552) · Windows/Linux 2.0.2 (305)

- Fixed chain and automatic selection save buttons on Android. Added automatic import from a file beside the Windows installer or app.

Documentation: [Android](https://docs.smproxy.io/en/settings/subscriptions/) · [Windows](https://docs.smproxy.io/en/settings/subscriptions/#windows-companion-import).

## 2026-11-17 — Automatic server selection

Apple 3.0.31 (417) · Android 3.0.1 (551) · Linux 2.0.2 (304) · Windows 2.0.2 (304)

- Added user-created automatic server selection profiles with latency-based selection and periodic availability checks.

Documentation: [Subscriptions](https://docs.smproxy.io/en/settings/subscriptions/) · [Connection](https://docs.smproxy.io/en/settings/connection/).

## 2026-11-16–17 — Server chains

Apple 3.0.29–3.0.30 (415–416) · Android 3.0.1 (549–550) · Linux 2.0.2 (302–303) · Windows 2.0.2 (302–303)

- Added a server chain builder with a route map. DNS, geo rules, and geo database sources are preserved from the first server—the entry.
- tvOS: Added support for ready-made server chains.

Documentation: [Server chains and links](https://docs.smproxy.io/en/dev-docs/deep-links-smproxy/) · [Subscriptions](https://docs.smproxy.io/en/settings/subscriptions/).

## 2026-11-16 — Server protocol filters

Apple 3.0.26 (412) · Android 3.0.1 (545) · Linux 2.0.2 (297) · Windows 2.0.2 (297)

- Added server filtering by protocol.

Documentation: [Subscriptions](https://docs.smproxy.io/en/settings/subscriptions/).

## 2026-11-15 — Full subscription update timestamps

Apple 3.0.23 (409) · Android 3.0.1 (541) · Linux 2.0.2 (295) · Windows 2.0.2 (295)

- Fixed subscription update dates and times being truncated on narrow screens.

Documentation: [Subscriptions](https://docs.smproxy.io/en/settings/subscriptions/).

## 2026-11-15 — Compact Home layout

Apple 3.0.22 (408) · Android 3.0.1 (540) · Linux 2.0.2 (294) · Windows 2.0.2 (294)

- Improved the Home screen layout. Unlimited traffic usage now takes up less space.

Documentation: [Subscriptions](https://docs.smproxy.io/en/settings/subscriptions/).

## 2026-11-15 — Latency feedback and compact Home

Apple 3.0.21 (407) · Android 3.0.1 (539) · Linux 2.0.2 (293) · Windows 2.0.2 (293)

- Tapping latency checks while the VPN is connected now shows an explanation. Compact Home now considers only the subscriptions displayed there.

Documentation: [Connection](https://docs.smproxy.io/en/settings/connection/) · [Subscriptions](https://docs.smproxy.io/en/settings/subscriptions/).

## 2026-11-14 — Application updates and first subscription favorites

Apple 3.0.20 (406) · Android 3.0.1 (538) · Linux 2.0.2 (292) · Windows 2.0.2 (292)

- Improved app updates. The first added subscription is automatically added to favorites, which users can then manage themselves.

Documentation: [Connection](https://docs.smproxy.io/en/settings/connection/) · [Subscriptions](https://docs.smproxy.io/en/settings/subscriptions/).

## 2026-11-14 — Compact Home and latency checks

Apple 3.0.19 (405) · Android 3.0.1 (537) · Linux 2.0.2 (291) · Windows 2.0.2 (291)

- Made Home and subscription cards more compact. Moved subscription refresh next to latency checks. Deleting a connected server now disconnects the VPN and clears the saved selection. Fixed latency checks for servers with automatic route selection.

Documentation: [Connection](https://docs.smproxy.io/en/settings/connection/) · [Subscriptions](https://docs.smproxy.io/en/settings/subscriptions/).

## 2026-11-14 — Subscription grouping

Apple 3.0.18 (404) · Android 3.0.1 (536) · Linux 2.0.2 (290) · Windows 2.0.2 (290)

- Fixed subscription grouping: multi-server lists imported from a URL or Base64 now appear as a separate group.

Documentation: [Subscriptions](https://docs.smproxy.io/en/settings/subscriptions/).

## 2026-11-13 — Windows MTU

Windows 2.0.2 (289)

- Fixed MTU application to the Windows VPN adapter.

Documentation: [Connection](https://docs.smproxy.io/en/settings/connection/).

## 2026-11-13 — Windows startup

Windows 2.0.2 (287)

- Fixed the app window opening on launch. Startup is delayed by 30 seconds, and auto-connect waits for network readiness.

Documentation: [Connection](https://docs.smproxy.io/en/settings/connection/).

## 2026-11-12 — Repeated latency checks

Apple 3.0.17 (403) · Android 3.0.1 (535) · Linux 2.0.2 (286) · Windows 2.0.2 (286)

- Fixed repeated latency checks and delays when checking server lists.

Documentation: [Connection](https://docs.smproxy.io/en/settings/connection/).

## 2026-11-12 — Compact subscription cards and pre-connection latency checks

Apple 3.0.16 (402) · Android 3.0.1 (534) · Linux 2.0.2 (285) · Windows 2.0.2 (285)

- Reduced spacing in subscription cards. Latency checks are now available only while the VPN is disconnected.

Documentation: [Subscriptions](https://docs.smproxy.io/en/settings/subscriptions/) · [Connection](https://docs.smproxy.io/en/settings/connection/).

## 2026-11-12 — Subscription HTTP and TLS compatibility

Apple 3.0.15 (401) · Android 3.0.1 (533) · Linux 2.0.2 (284) · Windows 2.0.2 (284)

- Improved subscription downloads over HTTP and HTTPS with self-signed certificates. Strict subscription certificate validation can be enabled in Advanced settings.

Documentation: [Subscriptions](https://docs.smproxy.io/en/settings/subscriptions/).

## 2026-11-09 — Routing header activation and Windows file import

Linux 2.0.2 (283) · Windows 2.0.2 (283)

- Fixed automatic application of routing profiles from subscription headers. Fixed dragging files from File Explorer on Windows.

Documentation: [Routing profiles](https://docs.smproxy.io/en/settings/routing-profiles/) · [Subscriptions](https://docs.smproxy.io/en/settings/subscriptions/).

## 2026-11-09 — Configuration file import and latency checks

Apple 3.0.14 (400) · Android 3.0.1 (532) · Linux 2.0.2 (282) · Windows 2.0.2 (282)

- Added dragging configuration files into the import dialog. Fixed WireGuard/AmneziaWG latency checks and provider buttons shown after deleting a server.

Documentation: [Subscriptions](https://docs.smproxy.io/en/settings/subscriptions/) · [Connection](https://docs.smproxy.io/en/settings/connection/).

## 2026-11-09 — Desktop list and WireGuard ping fixes

Linux 2.0.2 (281) · Windows 2.0.2 (281)

- Fixed list jumps when collapsing subscriptions, WireGuard/AmneziaWG latency checks, and provider buttons shown after deleting a server.

Documentation: [Subscriptions](https://docs.smproxy.io/en/settings/subscriptions/) · [AmneziaWG](https://docs.smproxy.io/en/dev-docs/wireguard-amneziawg/) · [Connection](https://docs.smproxy.io/en/settings/connection/).

## 2026-11-09 — Subscription routing profile import

Linux 2.0.2 (280) · Windows 2.0.2 (280)

- Fixed importing routing profiles from subscriptions.

Documentation: [Routing profiles](https://docs.smproxy.io/en/settings/routing-profiles/).

## 2026-11-09 — Base64 link import

Apple 3.0.13 (399) · Android 3.0.1 (531) · Linux 2.0.2 (279) · Windows 2.0.2 (279)

- Added importing Base64-encoded links and server lists, with or without the base64: prefix. Ping checks on Home now cover only the selected subscription’s favorite servers.

Documentation: [Link formats](https://docs.smproxy.io/en/dev-docs/link-formats/) · [Subscriptions](https://docs.smproxy.io/en/settings/subscriptions/).

## 2026-11-09 — Private server names

Apple 3.0.12 (397) · Android 3.0.1 (530) · Linux 2.0.2 (278) · Windows 2.0.2 (278)

- Fixed private server names displaying the server address.

Documentation: [Private configurations](https://docs.smproxy.io/en/dev-docs/hiding-the-subscription-url-hide-settings/) · [Link formats](https://docs.smproxy.io/en/dev-docs/link-formats/).

## 2026-11-07 — Geo database recovery and connection header

Apple 3.0.11 (396) · Android 3.0.1 (529) · Linux 2.0.2 (277) · Windows 2.0.2 (277)

- Improved subscription geo database preparation when downloads fail. Removed the duplicate server name from the main screen.

Documentation: [Geo databases](https://docs.smproxy.io/en/dev-docs/geoip-geosite/) · [Connection](https://docs.smproxy.io/en/settings/connection/).

## 2026-11-07 — Encrypted server link import

Apple 3.0.10 (395) · Android 3.0.1 (528) · Linux 2.0.2 (276) · Windows 2.0.2 (276)

- Fixed importing individual servers from encrypted SMProxy links.

Documentation: [Link formats](https://docs.smproxy.io/en/dev-docs/link-formats/) · [Private configurations](https://docs.smproxy.io/en/dev-docs/hiding-the-subscription-url-hide-settings/).

## 2026-11-07 — Logs and import navigation

Apple 3.0.9 (394) · Android 3.0.1 (527) · Linux 2.0.2 (275)

- Improved log handling. Fixed the bottom bar being obscured by Android system navigation. Imported subscriptions and servers now open automatically.

Documentation: [Connection](https://docs.smproxy.io/en/settings/connection/) · [Subscriptions](https://docs.smproxy.io/en/settings/subscriptions/).

## 2026-11-07 — REALITY server PQ priority

Apple 3.0.8 (393) · Android 3.0.1 (525) · Linux 2.0.2 (274) · Windows 2.0.2 (274)

- Server requirements for REALITY post-quantum key exchange now take precedence over app settings.

Documentation: [Censorship bypass](https://docs.smproxy.io/en/settings/censorship-bypass/).

## 2026-11-06 — Server link import

Apple 3.0.7 (392) · Android 3.0.1 (524) · Linux 2.0.2 (273) · Windows 2.0.2 (273)

- Fixed server link import to preserve encryption, REALITY, TLS, and transport settings.

Documentation: [Link formats](https://docs.smproxy.io/en/dev-docs/link-formats/).

## 2026-11-06 — Subscription and geo downloads

Apple 3.0.6 (391) · Android 3.0.1 (523) · Linux 2.0.2 (272) · Windows 2.0.2 (272)

- Improved subscription and geo database downloads by trying other available network interfaces when a connection fails.

Documentation: [Subscriptions](https://docs.smproxy.io/en/settings/subscriptions/) · [Geo databases](https://docs.smproxy.io/en/dev-docs/geoip-geosite/).

## 2026-11-01 — Favorite servers

Apple 3.0.5 (389) · Android 3.0.1 (520) · Windows/Linux 2.0.2 (271)

- Fixed favorite servers being lost when subscriptions update or server addresses change.

Documentation: [Subscriptions](https://docs.smproxy.io/en/settings/subscriptions/).

## 2026-10-31 — Quick Settings tile

Android 3.0.1 (519)

- Long-pressing the VPN Quick Settings tile now opens the app instead of system App Info.

Documentation: [Quick toggle](https://docs.smproxy.io/en/settings/quick-toggle/).

## 2026-10-29 — JSON subscription import

Apple 3.0.4 (388) · Android 3.0.1 (518) · Windows/Linux 2.0.2 (270)

- Fixed importing Hysteria2 and TUIC profiles from JSON subscriptions.

Documentation: [Link formats](https://docs.smproxy.io/en/dev-docs/link-formats/) · [Subscriptions](https://docs.smproxy.io/en/settings/subscriptions/).

## 2026-10-25 — XHTTP link import

Apple 3.0.3 (386) · Android 3.0.1 (516) · Windows/Linux 2.0.2 (268)

- Fixed XHTTP link import to preserve additional transport parameters required for connections.

Documentation: [Link formats](https://docs.smproxy.io/en/dev-docs/link-formats/).

## 2026-10-19 — Reconnect after subscription updates

Apple 3.0.2 (385) · Android 3.0.1 (514) · Windows/Linux 2.0.2 (267)

- Added automatic reconnection when the connected server’s settings change after a subscription update. Enabled by default and configurable through a subscription header.

Documentation: [Subscriptions](https://docs.smproxy.io/en/settings/subscriptions/) · [Connection](https://docs.smproxy.io/en/settings/connection/).

## 2026-10-17 — Cross-platform backups

Apple 3.0.1 (382) · Android 3.0.1 (511) · Windows/Linux 2.0.2 (265)

- Added cross-platform backups for settings and subscriptions, with subscription selection and optional password protection. Restore subscriptions by merging them or replacing existing ones.

Documentation: [Backups](https://docs.smproxy.io/en/settings/backups/).

## 2026-10-17 — Multi-hop latency checks

Apple 2.0.44 (380) · Android 2.0.6 (508) · Windows/Linux 2.0.2 (263)

- Fixed latency checks for servers using multi-hop connections.

Documentation: [Server chains and links](https://docs.smproxy.io/en/dev-docs/deep-links-smproxy/) · [Connection](https://docs.smproxy.io/en/settings/connection/).

## 2026-10-16 — Favorites reliability

Apple 2.0.43 (379) · Android 2.0.6 (507) · Windows/Linux 2.0.2 (262)

- Fixed favorites: subscription and individual server stars now stay in sync. Changing favorites no longer hides entries from the Servers tab.

Documentation: [Subscriptions](https://docs.smproxy.io/en/settings/subscriptions/).

## 2026-10-16 — Android TV identification

Android 2.0.6 (506)

- Android TV is now identified separately when fetching subscriptions.

Documentation: [Platforms](https://docs.smproxy.io/en/settings/system-requirements/) · [Subscriptions](https://docs.smproxy.io/en/settings/subscriptions/).

## 2026-10-16 — Configuration sharing

Apple 2.0.42 (378) · Android 2.0.6 (505) · Windows/Linux 2.0.2 (261)

- Added sharing for configuration contents and individual servers.

Documentation: [Link formats](https://docs.smproxy.io/en/dev-docs/link-formats/) · [Private configurations](https://docs.smproxy.io/en/dev-docs/hiding-the-subscription-url-hide-settings/).

## 2026-10-13 — REALITY compatibility

Apple 2.0.39 (375) · Android 2.0.6 (502) · Windows/Linux 2.0.2 (258)

- Added **Settings → Censorship bypass → REALITY: disable post-quantum key exchange**, off by default. Keeps the selected uTLS fingerprint and removes only X25519MLKEM768 from REALITY supported groups and key shares, matching sing-box's compatibility behavior. Ordinary TLS and other protocols are unchanged.
- This can reduce ClientHello size on networks where larger handshakes stall. Conventional X25519 remains; hybrid post-quantum key agreement is disabled. It does not guarantee successful bypass or a single TCP segment.
- Added subscription control: HTTP response header `s-reality-disable-pq`, first-line file metadata `#s-reality-disable-pq: true`, and URL query `s-reality-disable-pq=true`. Explicit false overrides the local toggle. No active Provider ID required.
- Added connection logs for enabled/disabled state, setting source and affected REALITY outbounds; toggle changes include a reconnect reminder.
- Rebuilt the embedded engines for all supported platforms.
- [Detailed configuration, precedence and examples](https://docs.smproxy.io/en/dev-docs/censorship-bypass/).

Documentation: [Censorship bypass](https://docs.smproxy.io/en/settings/censorship-bypass/).

## 2026-10-13 — Easier access to Help

Apple 2.0.38 (374) · Android 2.0.6 (501)

- Moved the assistant from the bottom navigation bar to the top bar next to notifications, with a clearer help icon and accessibility label.

Documentation: [App settings](https://docs.smproxy.io/en/settings/).

## 2026-10-12 — Privacy of in-app web content

Apple 2.0.37 (373) · Android 2.0.6 (500)

- Added `in_app=1` to browser links opened by the application.
- Embedded web views block cookies and analytics; offline Help no longer initializes analytics or cookie consent prompts.
- Updated Help caching so older embedded content is replaced.

Documentation: [Privacy and appearance](https://docs.smproxy.io/en/settings/privacy-data-appearance/).

## Apple 2.0.36 (370) — Return to the connected server

- Returning to the Servers tab scrolls to the connected server or the last connected server.

Documentation: [Subscriptions](https://docs.smproxy.io/en/settings/subscriptions/).

## Earlier recorded release notes

Documentation: [App settings](https://docs.smproxy.io/en/settings/).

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

Documentation: [AmneziaWG](https://docs.smproxy.io/en/dev-docs/wireguard-amneziawg/) · [Subscriptions](https://docs.smproxy.io/en/settings/subscriptions/) · [DNS](https://docs.smproxy.io/en/settings/dns/) · [Connection](https://docs.smproxy.io/en/settings/connection/).

### 2.0.2 — Android 328, Windows/Linux 158 (August 26)

- Moved to **smproxy.io** as the main domain. The old smproxy.com stays as a fallback, so
  nothing breaks for anyone who hasn't updated yet.

Documentation: [Subscription domain changes](https://docs.smproxy.io/en/dev-docs/moving-users-to-another-domain/).

### 2.0.2 — Android 327, Windows/Linux 157 (August 26)

- **Share a subscription link** — copy it or send it to another app straight from the
  subscription menu. Hidden subscriptions (encrypted links, or when the provider asked to
  hide the URL) don't offer it, since their address is deliberately not shown.
- Apple TV now shows an update banner when a newer version is on the App Store — it had
  none before.

Documentation: [Subscriptions](https://docs.smproxy.io/en/settings/subscriptions/) · [Private configurations](https://docs.smproxy.io/en/dev-docs/hiding-the-subscription-url-hide-settings/) · [Connection](https://docs.smproxy.io/en/settings/connection/).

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

Documentation: [App settings](https://docs.smproxy.io/en/settings/) · [DNS](https://docs.smproxy.io/en/settings/dns/) · [Routing profiles](https://docs.smproxy.io/en/settings/routing-profiles/).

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

Documentation: [AmneziaWG](https://docs.smproxy.io/en/dev-docs/wireguard-amneziawg/) · [Routing profiles](https://docs.smproxy.io/en/settings/routing-profiles/) · [DNS](https://docs.smproxy.io/en/settings/dns/) · [Censorship bypass](https://docs.smproxy.io/en/settings/censorship-bypass/) · [Connection](https://docs.smproxy.io/en/settings/connection/).

