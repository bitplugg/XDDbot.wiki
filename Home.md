<div align="center">

<img src="https://raw.githubusercontent.com/bitplugg/XDDbot/main/docs/assets/banner.svg" alt="XDDBOT" width="760">

[![Android CI](https://github.com/bitplugg/XDDbot/actions/workflows/android.yml/badge.svg)](https://github.com/bitplugg/XDDbot/actions/workflows/android.yml)
[![Release](https://img.shields.io/github/v/release/bitplugg/XDDbot?include_prereleases&sort=semver)](https://github.com/bitplugg/XDDbot/releases)

**BLE-компаньон для вашего собственного электросамоката**

</div>

> [!IMPORTANT]
> XDDBOT — только для устройств, которыми вы владеете или на которые у вас есть явное
> разрешение. Здесь **нет** подбора/генерации ключей и обхода замков.

---

## Быстрый старт

1. **Установите APK** из [Releases](https://github.com/bitplugg/XDDbot/releases) или соберите
   сами — см. [Сборка и релиз](Build-and-Release).
2. Откройте **Настройки → Добавить ключ** и введите код своего самоката
   (или **Загрузить файл** со списком кодов).
3. Перейдите на вкладку **Скан**, найдите устройство и нажмите на него.
4. Дальше — команды **Открыть / Закрыть / Сигнал** на вкладке **Устройство**.

Без железа: включите **Настройки → Демо-режим**.

---

## Навигация

| Страница | О чём |
| --- | --- |
| 🧩 [Протокол](Protocol) | Кадры, CRC8/CRC16, опкоды, рукопожатие, BLE-сервис |
| 🛠 [Сборка и релиз](Build-and-Release) | Gradle, подпись, GitHub Actions, Pages, Worker |
| 🔒 [Приватность](Privacy) | Что (не) отправляет телеметрия, opt-in, хранение |
| ❓ [FAQ](FAQ) | Частые вопросы и решение проблем |
| 🗺 [Roadmap](Roadmap) | Что сделано и что в планах |

---

## Возможности

| Раздел | Что умеет |
| --- | --- |
| 🔐 Ключи | Ручной ввод, импорт из файла, профили с `deviceType`, шифрованное хранение |
| 🔎 BLE | Скан, подключение (NUS), MTU, чанковые записи, notify + CCCD, CRC кадров |
| 🛴 Команды | Открыть / Закрыть / Сигнал + полная таблица опкодов |
| 📜 Журнал | Живой лог обмена TX/RX/INFO/ERROR |
| 🎭 Демо | Полный UI без железа |

---

<div align="center">

<img src="https://raw.githubusercontent.com/bitplugg/XDDbot/main/docs/assets/logo.svg" alt="logo" width="64">

**Make by bitplugg XD**

</div>
