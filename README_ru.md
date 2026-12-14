# SMProxy App

[English](README.md) · **Русский**

> **Сборки SMProxy на GitHub.** Ссылки ниже ведут на файлы GitHub Releases. [Основная площадка — GitLab](https://gitlab.com/smproxy/smproxy-binary). Автоматические обновления приложений продолжают использовать GitLab.

**Быстрый и простой VPN-клиент для VLESS, Reality, VMess, Trojan, Shadowsocks, WireGuard, AmneziaWG, Hysteria2, TUIC v5, AnyTLS, NaiveProxy, Mieru, Sudoku, Snell 6, TrustTunnel, ShadowQUIC, SOCKS и HTTP/HTTPS-прокси на всех ваших устройствах.**

### 🌐 Сайт — **https://smproxy.io**

SMProxy — клиент: приложение не предоставляет собственные серверы и встроенное подключение. Импортируйте конфигурацию своего провайдера по ссылке подписки, QR-коду или вручную, выберите сервер и подключитесь. Подключения обрабатывает ядро **Xray**.

Без платных подписок на приложение, встроенных покупок и регистрации.

## Протоколы

**VLESS** · **Reality** · **VMess** · **Trojan** · **Shadowsocks** · **WireGuard** · **AmneziaWG** · **Hysteria2** · **TUIC v5** · **AnyTLS** · **NaiveProxy** · **Mieru** · **Sudoku** · **Snell 6** · **TrustTunnel** · **ShadowQUIC** · **SOCKS** · **HTTP/HTTPS** — поддержка разных протоколов на одном ядре Xray.

**AmneziaWG** — WireGuard с маскировкой трафика: сохраняет скорость и простоту, затрудняя распознавание соединения. Сервер можно добавить по ссылке `wireguard://`, QR-коду или файлу; параметры маскировки предоставляет провайдер.

## Возможности

- **Все платформы:** iPhone, iPad, Mac, Apple TV, Android, Android TV, Windows и Linux.
- **Простой импорт:** ссылки, QR-коды и ручной ввод; автоматическое обновление подписок.
- **Раздельная маршрутизация:** по доменам, IP и CIDR, с правилами geoip/geosite; на Android — также по приложениям.
- **Обход блокировок:** маскировка AmneziaWG, фрагментация TLS и шумовые пакеты.
- **Без лишних накладных расходов:** приложение не замедляет соединение, предоставленное сервером.
- **Статистика трафика и отклик серверов** для выбора подходящего подключения.
- **Сопряжение телефона с ТВ:** настройка большого экрана без клавиатуры.
- **Встроенная автономная справка:** поиск по проблемам и настройкам даже без рабочего туннеля.
- **Светлая и тёмная темы**, русский и английский языки.

## Приватность

- Приложение не ведёт журнал вашей активности.
- Конфигурации остаются на вашем устройстве.
- Данные не передаются третьим лицам.

## Скачать

**Все файлы релиза, размеры и контрольные суммы: [GitHub Releases](https://github.com/SMProxy/smproxy-binary/releases/tag/v1.2.0).**

| Платформа | Скачать |
|----------|---------|
| iOS · iPadOS · macOS · Apple TV | [**App Store**](https://apps.apple.com/ru/app/smproxy/id6783880283) |
| Android · Android TV | [**Google Play**](https://play.google.com/store/apps/details?id=com.smartvpnru.app) |
| Android APK, включая Android TV | [SMProxy.apk](https://github.com/SMProxy/smproxy-binary/releases/download/v1.2.0/SMProxy.apk) |
| Windows 10 и 11 · x64 | [SMProxy-Setup.exe](https://github.com/SMProxy/smproxy-binary/releases/download/v1.2.0/SMProxy-Setup.exe) |
| Linux · Debian/Ubuntu | [.deb (x86_64)](https://github.com/SMProxy/smproxy-binary/releases/download/v1.2.0/SMProxy-amd64.deb) · [.deb (ARM64)](https://github.com/SMProxy/smproxy-binary/releases/download/v1.2.0/SMProxy-arm64.deb) |
| Linux · Fedora/RHEL | [.rpm (x86_64)](https://github.com/SMProxy/smproxy-binary/releases/download/v1.2.0/SMProxy-x86_64.rpm) · [.rpm (ARM64)](https://github.com/SMProxy/smproxy-binary/releases/download/v1.2.0/SMProxy-aarch64.rpm) |

Установка в Linux из терминала:

```bash
sudo dpkg -i ./SMProxy-amd64.deb    # Debian / Ubuntu, x86_64
sudo rpm -U ./SMProxy-x86_64.rpm    # Fedora / RHEL, x86_64
```

Контрольные суммы — в [`SHA256SUMS.txt`](https://github.com/SMProxy/smproxy-binary/raw/refs/heads/main/SHA256SUMS.txt), текущие номера версий — в [`versions.json`](https://github.com/SMProxy/smproxy-binary/raw/refs/heads/main/versions.json). Актуальные сборки доступны по ссылкам GitHub выше; URL автоматических обновлений в метаданных остаются на GitLab.

## Последние изменения










### 2026-12-14 — Подключение к VPN использует сохранённую конфигурацию и не ждёт обновления подписки. Исправлен запуск из плитки Android при переходе в приложение

Apple Full 3.0.84 (519) · SMProxy Lite 1.0.12 (21) · Android 3.0.17 (666) · Windows/Linux 2.0.87 (439) · Browser 0.1.14

- Подключение к VPN использует сохранённую конфигурацию и не ждёт обновления подписки. Исправлен запуск из плитки Android при переходе в приложение.

Документация: [Подключение](https://docs.smproxy.io/settings/connection/).

### 2026-12-13 — Расширена совместимость с заголовками подписок Mikan и других панелей: группы с квотами, разделы серверов, оформление, статусы устройств и кеша. Заголовки SMProxy сохраняют приоритет

Apple Full 3.0.83 (518) · SMProxy Lite 1.0.11 (20) · Android 3.0.16 (665) · Windows/Linux 2.0.86 (438) · Browser 0.1.13

- Расширена совместимость с заголовками подписок Mikan и других панелей: группы с квотами, разделы серверов, оформление, статусы устройств и кеша. Заголовки SMProxy сохраняют приоритет.

Документация: [Метаданные подписки](https://docs.smproxy.io/dev-docs/subscription-metadata/).

### 2026-12-13 — При копировании ошибки подключения добавляются краткая диагностика и последние события. Основные этапы сбоя доступны и при отключённом журнале

Apple Full 3.0.82 (517) · SMProxy Lite 1.0.10 (19) · Android 3.0.15 (664) · Windows/Linux 2.0.85 (437)

- При копировании ошибки подключения добавляются краткая диагностика и последние события. Основные этапы сбоя доступны и при отключённом журнале

Документация: [Проверка соединения](https://docs.smproxy.io/settings/connection/).

### 2026-12-12 — Проверки доступности сервера больше не выполняются постоянно в фоне. При открытии приложения проверка возобновляется

Apple Full 3.0.79 (514) · SMProxy Lite 1.0.7 (16)

- Проверки доступности сервера больше не выполняются постоянно в фоне. При открытии приложения проверка возобновляется

Документация: [Проверка соединения](https://docs.smproxy.io/settings/connection/).

### 2026-12-12 — Добавлена простая форма подключения HTTP, HTTPS и SOCKS-прокси с заполнением полей из готовой строки

Browser extension 0.1.12

- Добавлена простая форма подключения HTTP, HTTPS и SOCKS-прокси с заполнением полей из готовой строки

Документация: [Расширение браузера](https://docs.smproxy.io/browser-extension/).

## Начало работы

1. Получите конфигурацию у провайдера: ссылку подписки, QR-код или файл.
2. Добавьте её в приложение.
3. Выберите сервер и подключитесь.

Инструкции и ответы на вопросы: [smproxy.io](https://smproxy.io).

## Поддержать проект

SMProxy бесплатен, без рекламы и встроенных покупок. Пожертвования помогают продолжать разработку. **Предпочтительно USDT / USDC.**

| Сеть | Адрес |
|---------|---------|
| **USDT/USDC · TRC-20** (Tron) | `TAayuwHP1cz5VxsNmVTE2dtkEiPZnTjbeH` |
| **USDT/USDC · BEP-20** (BNB Smart Chain) | `0xa0C15221e3BA172CEC1D97a63a0bFCD6f81f19A2` |
| **USDT/USDC · ERC-20** (Ethereum) | `0xC408F74434A382BaB2b80f236997CfbA017e230A` |
| **USDT/USDC · Solana** | `D9kB6YrsPcrW1FrgqyuttaZRw3RHNeS5Dj28CqnsmRWh` |
| **BTC** (SegWit) | `bc1qjvlc30t8unn9k9dan284c0y0602a05ks3snwa8` |
| **LTC** (SegWit) | `ltc1qxg8qngw253885m0tm2w8luszmsag5yesh3k804` |

⚠️ Отправляйте средства только в соответствующей сети: перевод через другую сеть невозможно вернуть.

## Поддержка

- Сайт — [smproxy.io](https://smproxy.io)
- Проблемы со сборкой — [создать обращение](https://github.com/SMProxy/smproxy-binary/issues)

---

© RB Media FZC LLC · [smproxy.io](https://smproxy.io)


<!-- browser-extension-links -->
## Расширение браузера

[Chrome / Edge](https://chromewebstore.google.com/detail/smproxy/cjoagcphajeoichphainpmheoeadjlkp) · [Firefox](https://addons.mozilla.org/en-US/firefox/addon/smproxy/) · [Установка и возможности](https://smproxy.io/browser-extension-ru.html)

[Chromium ZIP · 0.1.14](https://github.com/SMProxy/smproxy-binary/releases/download/browser-extension-0.1.14/SMProxy-Browser-Chromium-Store-0.1.14.zip) · [Firefox ZIP · 0.1.14](https://github.com/SMProxy/smproxy-binary/releases/download/browser-extension-0.1.14/SMProxy-Browser-Firefox-Store-0.1.14.zip) · [SHA-256](https://github.com/SMProxy/smproxy-binary/releases/download/browser-extension-0.1.14/SHA256SUMS-browser-0.1.14.txt)

ZIP-пакеты предназначены для ручного тестирования и разработки; обычная установка Firefox — через магазин Add-ons.
<!-- /browser-extension-links -->
