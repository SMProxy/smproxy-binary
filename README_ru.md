# SMProxy App

[English](README.md) · **Русский**

> **Основная площадка сборок SMProxy — GitLab.** Ссылки ниже и `versions.json` ведут на актуальные файлы. [Зеркало GitHub](https://github.com/SMProxy/smproxy-binary) сейчас не обновляется.

**Быстрый и простой VPN-клиент для VLESS, Reality, VMess, Trojan, Shadowsocks, WireGuard, AmneziaWG, Hysteria2, TUIC v5 и AnyTLS на всех ваших устройствах.**

### 🌐 Сайт — **https://smproxy.io**

SMProxy — клиент: приложение не предоставляет собственные серверы и встроенное подключение. Импортируйте конфигурацию своего провайдера по ссылке подписки, QR-коду или вручную, выберите сервер и подключитесь. Подключения обрабатывает ядро **Xray**.

Без платных подписок на приложение, встроенных покупок и регистрации.

## Протоколы

**VLESS** · **Reality** · **VMess** · **Trojan** · **Shadowsocks** · **WireGuard** · **AmneziaWG** · **Hysteria2** · **TUIC v5** · **AnyTLS** — поддержка разных протоколов на одном ядре Xray.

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

### 2026-11-19 — Исправления подключений и диагностика

Apple 3.0.37 (432) · Android 3.0.1 (566) · Windows/Linux 2.0.2 (319)

- Исправлены подключения Hysteria 2 со сменой портов и работа QUIC через VPN с малым MTU. Ошибки подключения теперь сохраняются и доступны для копирования.

На tvOS ошибка передаётся через QR-код.

Документация: [Подключение и ошибки](https://docs.smproxy.io/settings/connection/).

### 2026-11-18 — AnyTLS и обновление ядра

Apple 3.0.35 (421–430) · Android 3.0.1 (557–565) · Windows/Linux 2.0.2 (310–318)

- Добавлена поддержка AnyTLS, включая обычные, зашифрованные и Base64-ссылки. Ядро Xray обновлено до 26.11.9.

Документация: [AnyTLS, JSON, Base64 и шифрованные ссылки](https://docs.smproxy.io/dev-docs/link-formats/).

### 2026-11-18 — Дополнительный запрет использования VPN приложениями

Android 3.0.1 (555–556)

- Добавлен дополнительный запрет доступа к VPN для невыбранных приложений. Включается вручную в режиме VPN только для выбранных приложений.

Документация: [Раздельная маршрутизация](https://docs.smproxy.io/settings/split-routing/).

### 2026-11-18 — Состояние подключения после выбора сервера

Apple 3.0.33–3.0.34 (419–420) · Android 3.0.1 (554) · Windows/Linux 2.0.2 (307–309)

- После выбора сервера открывается главный экран с состоянием подключения.

Документация: [Подписки](https://docs.smproxy.io/settings/subscriptions/).

### 2026-11-17 — Windows / Android

Android 3.0.1 (552) · Windows/Linux 2.0.2 (305)

- Исправлено отображение кнопок сохранения цепочек и автовыбора на Android. В Windows добавлен автоматический импорт из файла рядом с установщиком или приложением.

Документация: [Android](https://docs.smproxy.io/settings/subscriptions/) · [Windows](https://docs.smproxy.io/settings/subscriptions/#windows-companion-import).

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
