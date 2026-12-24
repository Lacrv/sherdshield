<div align="center">

# SherdShield

**Лёгкий VPN-клиент для Android и Windows (Beta) на собственном зашифрованном транспорте**

Тонкий клиент без сторонних оболочек · Умная автотуннелизация · Windows без прав администратора

![Android](https://img.shields.io/badge/Android-7.0%20--%2015%2B-4CC38A?style=flat-square&labelColor=18191C)
![Windows](https://img.shields.io/badge/Windows-10%2F11%20Beta-4CC38A?style=flat-square&labelColor=18191C)
![Release](https://img.shields.io/badge/Release-v2.9.0--beta-EDEDED?style=flat-square&labelColor=18191C)
![Wave](https://img.shields.io/badge/Beta%20Wave-10%20keys%20%C3%97%20100%20GB-E5A93C?style=flat-square&labelColor=18191C)

[**Скачать APK (Android)**](https://sherdnet.xyz/dl/SherdShield-latest.apk) · [**Скачать EXE (Windows Beta)**](https://sherdnet.xyz/dl/SherdShield-windows-beta.exe) · [**GitHub Releases**](https://github.com/Lacrv/sherdshield/releases/latest) · [**Ключ в @sherdvpn_app**](https://t.me/sherdvpn_app)

</div>

---

## О проекте

**SherdShield** — самостоятельный VPN-клиент для **Android** и **Windows (Beta)** для стабильной работы в условиях фильтрации. Happ, Hiddify и V2Ray не требуются: одна подписка, две прямые локации (**Riga · Germany**) + на Android встроенный режим **Белые списки (MRTT · VK / MAX TURN)**.

> **Публичная бета:** **10 готовых подписок по 100 ГБ** лежат прямо ниже — можно забрать и тестировать без Telegram.
>
> **Навсегда и безлимит:** кнопка **«Получить ключ для апк (бета)»** сразу после `/start` в боте [@sherdvpn_app](https://t.me/sherdvpn_app) выдаёт личную бессрочную подписку с бесконечным трафиком (`1 Telegram = 1 ключ`, до 2 IP).

---

## Ключевые возможности (v2.9.0)

| Возможность | Что делает |
| --- | --- |
| **Встроенный режим «Белые списки» (MRTT)** | Скользящий нижний переключатель `VPN` \| `Белые списки`: встроенный движок `MRTT` (`libmrttclient.so` + `libmdtt.so`, GPL v3) работает поверх TURN-серверов звонков VK/MAX прямо внутри SherdShield без отдельного приложения |
| **Тонкий клиент + умный сервер** | Боевые списки маршрутизации и параметры сессии (тайминги idle, ротация, объём, TTL DNS-кэша) больше не зашиты в APK — они прилетают с сервера внутри **HMAC-подписанного профиля** после авторизации ключа |
| **Умная автотуннелизация (`SmartRouter`)** | Домены `.ru`, `.рф`, `.su`, локальные сети и ~65 российских приложений (банки, MirPay, Госуслуги, маркетплейсы, Яндекс, VK, 2GIS, операторы) автоматически идут напрямую с авто-возвратом в туннель при недоступности |
| **Автовыбор и failover** | Параллельный прямой TCP-пинг всех серверов подписки (даже при активном VPN) и автопереключение на резервную локацию, если узел не отвечает дольше 10 секунд |
| **Автообновляемые подписки** | Ссылка `https://sherdnet.xyz/s/...` открывается прямо из Telegram и синхронизирует список серверов в фоне каждые 6 часов |
| **Полноценный транспорт** | `X25519` + `HKDF-SHA256` + `AES-256-GCM` / `ChaCha20-Poly1305`, TCP-потоки с изоляцией ошибок, UDP-релей (звонки / игры) и IPv6 без утечек |
| **Обновления поверх текущей версии** | Постоянная подпись `v2/v3` и тихий баннер обновления внутри приложения без потери ключей |
| **Windows-клиент (Beta, без прав админа)** | Один переносимый `.exe` (`8.1 МБ`, манифест `asInvoker`, без установки драйверов и UAC — запускается даже под обычной учёткой в колледже/офисе и с флешки). Системный прокси `HKCU` + `SOCKS5`, детектор конфликта с другими VPN, автооткат прокси при выходе |
| **Быстрая оболочка Android** | Графитовый интерфейс без визуального шума, адаптация под вырезы Android 15, плитка быстрых настроек в шторке (Quick Settings Tile) |

---

## 10 открытых бета-подписок (по 100 ГБ)

Можно копировать прямо отсюда без захода в Telegram. В каждой ссылке сразу активные локации (**Riga · Germany**) + встроенный MRTT для белых списков на Android. Лимиты на каждый ключ: `100 ГБ`, `30 дней`, до `100 Мбит/с`, до `2 одновременных IP`, `4 канала`.

| # | Ссылка подписки | Квота | Устройств (IP) |
| --- | --- | --- | --- |
| 01 | `https://sherdnet.xyz/s/kgzW8M5kYvQO7kbs34jCp63D` | 100 ГБ | до 2 |
| 02 | `https://sherdnet.xyz/s/fXO-ajA8M_tpfFspb54BpG8X` | 100 ГБ | до 2 |
| 03 | `https://sherdnet.xyz/s/QgmRFuFnT1hMlLnDlsiKunmI` | 100 ГБ | до 2 |
| 04 | `https://sherdnet.xyz/s/H416bpyy9Yv-sWZKfeML795i` | 100 ГБ | до 2 |
| 05 | `https://sherdnet.xyz/s/i1H6OtXhppsNwJoekFiSZgAy` | 100 ГБ | до 2 |
| 06 | `https://sherdnet.xyz/s/wQJYAPbXiqTtpdeLtQBDol39` | 100 ГБ | до 2 |
| 07 | `https://sherdnet.xyz/s/-Z82gQ1Wq1NUoNEOxFA1f82I` | 100 ГБ | до 2 |
| 08 | `https://sherdnet.xyz/s/v5z7uvfF7d2aoGi3T4EmPKwy` | 100 ГБ | до 2 |
| 09 | `https://sherdnet.xyz/s/nvUzd83DGFH9GyTjtdvH8sWt` | 100 ГБ | до 2 |
| 10 | `https://sherdnet.xyz/s/HS6P2eUl2vxD-TlJ-Vlt9gVB` | 100 ГБ | до 2 |

Нужен **личный бессрочный ключ с бесконечным трафиком**? Открой [@sherdvpn_app](https://t.me/sherdvpn_app) и нажми верхнюю кнопку **«Получить ключ для апк (бета)»** после `/start`.

---

## Быстрый старт (3 шага)

1. **Возьми подписку:** скопируй любую из 10 ссылок выше (100 ГБ) или забери бессрочный безлимитный ключ в [@sherdvpn_app](https://t.me/sherdvpn_app) кнопкой **«Получить ключ для апк (бета)»**.
2. **Скачай клиент:**
   - **Android:** [SherdShield-latest.apk](https://sherdnet.xyz/dl/SherdShield-latest.apk) (`SherdShield-v2.9.0-universal.apk` в [Releases](https://github.com/Lacrv/sherdshield/releases/latest)). На Samsung/Xiaomi может появиться стандартное предупреждение Play Защиты для приложений не из Google Play — это нормально, хэш проверяется ниже.
   - **Windows (Beta):** [SherdShield-windows-beta.exe](https://sherdnet.xyz/dl/SherdShield-windows-beta.exe) (`SherdShield-v2.9.0-windows-beta-amd64.exe` в [Releases](https://github.com/Lacrv/sherdshield/releases/latest)). Не требует прав администратора и установки (для portable-режима на флешке положи рядом пустой файл `sherdshield.portable`). Перед подключением отключи другие VPN-клиенты.
3. **Подключайся:** вставь ссылку подписки (кнопка «Вставить из буфера») и нажми кнопку питания.

### Проверка подлинности сборок

```bash
sha256sum -c releases/SHA256SUMS.txt
```

- **Windows Beta EXE SHA-256:** `27902cf4dc0c9e10901ac28848f63bf8f917c51507ac23c1a9b9a6ae50c57c8f`
- **Android APK Signer DN:** `CN=SherdShield, O=SherdVPN, C=XX`
- **Android APK Certificate SHA-256 (`v2/v3`):** `efd41b42364807e1a001bee4a737f0e175d9c3a375d5613a58c16cb26d40c3f8`

---

## Документация

- [**docs/HOW_IT_WORKS.md**](docs/HOW_IT_WORKS.md) — подробная схема работы, поток данных, архитектура «тонкий клиент + умный сервер» и модель защиты от абуза.
- [**docs/PROTOCOL.md**](docs/PROTOCOL.md) — верхнеуровневая спецификация криптографии, потоков и приватности.
- [**docs/index.html**](docs/index.html) — статическая страница проекта под **GitHub Pages** (`Settings → Pages → main / /docs`).
- [**CHANGELOG.md**](CHANGELOG.md) — история версий с `v2.1.0` по `v2.9.0`.
- [**THIRD_PARTY_NOTICES.md**](THIRD_PARTY_NOTICES.md) — лицензии сторонних компонентов (`MRTT` / `GPL-3.0`, `MasterDnsVPN` / `MIT`).
- [**SECURITY.md**](SECURITY.md) — политика безопасности и приватная связь по уязвимостям.

---

## Как сообщить о баге

1. Нажми в приложении **«Диагностика»** — отчёт улетит на сервер с HMAC-подписью и скопируется в буфер (без ключей, IP серверов и трафика).
2. Создай тикет во вкладке **Issues → Bug Report** и вставь диагностику.
3. Укажи оператора (МТС, МегаФон, Билайн, Tele2, Ростелеком и др.), город и что именно не открылось.

---

## Ограничения и приватность

- **Платформа:** Android (`7.0–15+`) и Windows 10/11 (`amd64`, **публичная бета**, без прав администратора, режим системного прокси / SOCKS5; режим «Белые списки» пока только на Android).
- **Квота волны:** 10 ключей × 100 ГБ, привязка `1 TG = 1 ключ`, до `2 IP` одновременно.
- **Закрытое ядро:** исходники серверной части, панели, нативного транспортного ядра и боевые профили намеренно не публикуются, чтобы не упрощать преждевременное снятие сигнатур. Подлинность сборки подтверждается постоянной подписью APK и `SHA256SUMS.txt`.
- **Поддержка:** [@SherdVPNsupp](https://t.me/SherdVPNsupp)
