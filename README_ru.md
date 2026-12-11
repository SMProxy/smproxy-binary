# SMProxy App

[English](README.md) · **Русский**

> **Основная площадка сборок SMProxy — GitLab.** Ссылки ниже и `versions.json` ведут на актуальные файлы. [Зеркало GitHub](https://github.com/SMProxy/smproxy-binary) обновляется вместе с GitLab.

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

**Все файлы релиза, размеры и контрольные суммы: [Package Registry](https://gitlab.com/smproxy/smproxy-binary/-/packages/68033650).**

| Платформа | Скачать |
|----------|---------|
| iOS · iPadOS · macOS · Apple TV | [**App Store**](https://apps.apple.com/ru/app/smproxy/id6783880283) |
| Android · Android TV | [**Google Play**](https://play.google.com/store/apps/details?id=com.smartvpnru.app) |
| Android APK, включая Android TV | [SMProxy.apk](https://gitlab.com/api/v4/projects/85891243/packages/generic/release/v1.2.0/SMProxy.apk) |
| Windows 10 и 11 · x64 | [SMProxy-Setup.exe](https://gitlab.com/api/v4/projects/85891243/packages/generic/release/v1.2.0/SMProxy-Setup.exe) |
| Linux · Debian/Ubuntu | [.deb (x86_64)](https://gitlab.com/api/v4/projects/85891243/packages/generic/release/v1.2.0/SMProxy-amd64.deb) · [.deb (ARM64)](https://gitlab.com/api/v4/projects/85891243/packages/generic/release/v1.2.0/SMProxy-arm64.deb) |
| Linux · Fedora/RHEL | [.rpm (x86_64)](https://gitlab.com/api/v4/projects/85891243/packages/generic/release/v1.2.0/SMProxy-x86_64.rpm) · [.rpm (ARM64)](https://gitlab.com/api/v4/projects/85891243/packages/generic/release/v1.2.0/SMProxy-aarch64.rpm) |

Установка в Linux из терминала:

```bash
sudo dpkg -i ./SMProxy-amd64.deb    # Debian / Ubuntu, x86_64
sudo rpm -U ./SMProxy-x86_64.rpm    # Fedora / RHEL, x86_64
```

Контрольные суммы — в [`SHA256SUMS.txt`](https://gitlab.com/smproxy/smproxy-binary/-/raw/main/SHA256SUMS.txt), текущие номера версий — в [`versions.json`](https://gitlab.com/smproxy/smproxy-binary/-/raw/main/versions.json). Актуальные сборки доступны по ссылкам GitLab выше.

## Последние изменения


### 2026-12-11 — Добавлены Sudoku, Snell 6, TrustTunnel и ShadowQUIC

Android 3.0.12 (660) · Windows/Linux 2.0.80 (432) · Apple 3.0.76 (511) · Lite iOS 1.0.4 (13) · Browser 0.1.10

- Добавлены Sudoku, Snell 6, TrustTunnel и ShadowQUIC. TrustTunnel поддерживает HTTP/3, Sudoku — HTTP/HTTPS- и WebSocket-маскировку. Добавлена поддержка Gecko для Hysteria 2. Новые протоколы работают с импортом ссылок, файлов, QR-кодов и шифрованных конфигураций.

Документация: [Протоколы](https://smproxy.io/protocols-ru.html), [Импорт ссылок](https://docs.smproxy.io/dev-docs/link-formats/).

### 2026-12-10 — Добавлены фильтры серверов по стране, протоколу и транспорту

Android 3.0.10 (657) · Windows/Linux 2.0.77 (429) · Apple 3.0.73 (508) · Lite iOS/tvOS 1.0.1 (10) · Browser 0.1.7

Apple / Lite / расширения: ревью в магазинах.

- Добавлены фильтры серверов по стране, протоколу и транспорту. [Docs](https://docs.smproxy.io/settings/subscriptions/)
- Windows/Linux: Исправлены переносы строк в объявлениях подписок.
- Lite iOS/tvOS: При первом запуске подписки автоматически копируются из установленного SMProxy.

### 2026-12-09 — Добавлено восстановление запуска при ошибке расшифровки сохранённых данных

Windows 2.0.76 (428)

- Добавлено восстановление запуска при ошибке расшифровки сохранённых данных. Перед созданием нового хранилища старые файлы сохраняются в резервной папке.

### 2026-12-06 — Для WireGuard и AmneziaWG добавлен keepalive 25 секунд, если он не указан в конфигурации

Windows/Linux 2.0.73 (425), Android 3.0.8 (654)

- Для WireGuard и AmneziaWG добавлен keepalive 25 секунд, если он не указан в конфигурации. Явные значения, включая отключение, сохраняются.

Документация: [Подключение](https://docs.smproxy.io/settings/connection/).

### 2026-12-06 — Добавлена тестовая поддержка NaiveProxy, Mieru и HTTP/HTTPS-прокси

Windows/Linux 2.0.72 (424), Android 3.0.7 (653)

- Добавлена тестовая поддержка NaiveProxy, Mieru и HTTP/HTTPS-прокси. Новые ссылки работают с QR-кодами и шифрованным импортом.
- Статус „Подключено“ появляется после проверки передачи данных через VPN. Добавлены состояния проверки и недоступности сервера с повторными попытками. Туннель и таймер сохраняются.

Документация: [Форматы ссылок](https://docs.smproxy.io/dev-docs/link-formats/).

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
- Проблемы со сборкой — [создать обращение](https://gitlab.com/smproxy/smproxy-binary/-/issues)

---

© RB Media FZC LLC · [smproxy.io](https://smproxy.io)


<!-- browser-extension-links -->
## Расширение браузера

[Chrome / Edge](https://chromewebstore.google.com/detail/smproxy/cjoagcphajeoichphainpmheoeadjlkp) · [Firefox](https://addons.mozilla.org/en-US/firefox/addon/smproxy/) · [Установка и возможности](https://smproxy.io/browser-extension-ru.html)

[Chromium ZIP · 0.1.6](https://gitlab.com/api/v4/projects/85891243/packages/generic/browser-extension/0.1.6/SMProxy-Browser-Chromium-Store-0.1.6.zip) · [Firefox ZIP · 0.1.6](https://gitlab.com/api/v4/projects/85891243/packages/generic/browser-extension/0.1.6/SMProxy-Browser-Firefox-Store-0.1.6.zip) · [SHA-256](https://gitlab.com/api/v4/projects/85891243/packages/generic/browser-extension/0.1.6/SHA256SUMS-browser-0.1.6.txt)

ZIP-пакеты предназначены для ручного тестирования и разработки; обычная установка Firefox — через магазин Add-ons.
<!-- /browser-extension-links -->
