# 🛠 Сборка и релиз

## Требования

- JDK 17
- Android SDK (platform `android-35`, build-tools `35.0.0`)
- `local.properties` с `sdk.dir=/path/to/Android/Sdk`

## Команды

```bash
./gradlew assembleDebug               # debug APK
./gradlew assembleRelease             # release APK (с R8)
./gradlew testDebugUnitTest           # unit-тесты
./gradlew lint                        # линт
./gradlew connectedDebugAndroidTest   # instrumented (нужен эмулятор/устройство)
```

## Подпись release

Через переменные окружения (или `keystore.properties`, который не коммитится):

```text
ANDROID_KEYSTORE_PATH
ANDROID_KEYSTORE_PASSWORD
ANDROID_KEY_ALIAS
ANDROID_KEY_PASSWORD
```

## Секреты GitHub

| Секрет | Значение |
| --- | --- |
| `ANDROID_KEYSTORE_BASE64` | `base64 -w0 release.jks` |
| `ANDROID_KEYSTORE_PASSWORD` | пароль хранилища |
| `ANDROID_KEY_ALIAS` | алиас ключа |
| `ANDROID_KEY_PASSWORD` | пароль ключа |

## CI

[`.github/workflows/android.yml`](https://github.com/bitplugg/XDDbot/blob/main/.github/workflows/android.yml)
запускает четыре задачи:

1. **build** — lint → unit → debug/release APK (артефакты);
2. **instrumented** — эмулятор API 30;
3. **worker** — `node --test` для Cloudflare Worker;
4. **pages** — публикация `docs/` на GitHub Pages (ветка `main`).

## Релиз

```bash
git tag v0.2.0
git push origin v0.2.0
```

По тегу `v*` APK автоматически попадают в **GitHub Releases** с сгенерированными
release notes.

## Сайт и Worker

- Сайт: `docs/` → <https://bitplugg.github.io/XDDbot/>
- Worker: см. [`worker/README.md`](https://github.com/bitplugg/XDDbot/blob/main/worker/README.md)

Чтобы вшить адрес сборщика телеметрии в сборку:

```bash
TELEMETRY_URL="https://xddbot-telemetry.<account>.workers.dev/v1/events" \
  ./gradlew assembleRelease
```

---

[← На главную](Home)
