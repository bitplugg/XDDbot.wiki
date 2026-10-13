# 🧩 Протокол

> [!NOTE]
> Раздел описывает формат обмена XDDBOT с **вашим** устройством. Никакой логики
> подбора здесь нет — только передача введённого вами кода и команд.

## Кадр

```text
A3 A4 len (rand+50) (devType^rand) (cmd^rand) payload^rand crc8
```

| Поле | Байт | Описание |
| --- | --- | --- |
| `A3 A4` | 0–1 | Магический заголовок |
| `len` | 2 | Длина payload (без маски) |
| `rand` | 3 | `(rand + 50) & 0xFF`, байт маски |
| `devType` | 4 | `deviceType ^ rand` |
| `cmd` | 5 | `command ^ rand` |
| `payload` | 6… | Байты `payload[i] ^ rand` |
| `crc8` | last | CRC8 по всем предыдущим байтам |

Полный размер кадра — `7 + len` байт.

## Контрольные суммы

| Алгоритм | Параметры | Проверочное `"123456789"` |
| --- | --- | --- |
| CRC8 | MAXIM/DALLAS | `0xA1` |
| CRC16 | MODBUS (poly `0xA001`, init `0xFFFF`) | `0x4B37` |

## Рукопожатие

- Опкод `1` (`COMMUNICATION_KEY`).
- payload — **сырой текст кода/ключа в UTF-8** (не hex!).
- запрос идёт с `deviceType = 0`;
- ответ устройства: `payload[0]` — реальный `deviceType`, дальше работаем с ним.

## Команды

| Код | Имя | Направление |
| --- | --- | --- |
| `1` | COMMUNICATION_KEY | ⇄ |
| `5` | UNLOCK | ⇄ |
| `21` | LOCK | ⇄ |
| `16` | ERROR | уведомление |
| `120` | FIND_CAR | → |
| … | полный список | `protocol/Opcode.kt` |

## BLE

Nordic UART Service (NUS):

| Роль | UUID |
| --- | --- |
| Сервис | `6e400001-b5a3-f393-e0a9-e50e24dcca9e` |
| Write / RX | `6e400002-b5a3-f393-e0a9-e50e24dcca9e` |
| Notify / TX | `6e400003-b5a3-f393-e0a9-e50e24dcca9e` |
| CCCD | `00002902-0000-1000-8000-00805f9b34fb` |

- после подключения запрашивается MTU, чанк = `max(20, mtu − 3)`;
- тип записи берётся из свойств характеристики (`WRITE` → с ответом, иначе без ответа);
- входящие notify-кадры собираются в буфер и проверяются по CRC8.

## Исходники

- `protocol/Frame.kt`, `protocol/Crc8.kt`, `protocol/Crc16.kt`, `protocol/Opcode.kt`
- `ble/ScooterBleClient.kt`, `ble/ScooterUuids.kt`

---

[← На главную](Home)
