# PDD Переводчик — релизы

Готовые APK приложения «PDD Переводчик» для Android 11+.

- Скачать последнюю версию: [pdd-translator.apk](https://github.com/isJustDen/pdd-translator-releases/releases/latest/download/pdd-translator.apk)
- `version.json` читает встроенное автообновление приложения: номер версии, ссылка на APK и его SHA-256.

APK лежит только во вложениях [релизов](https://github.com/isJustDen/pdd-translator-releases/releases), в git его не добавлять.
Хранятся два релиза: текущий и предыдущий из розданных автообновлением, для отката. Остальные удаляет
`.github/workflows/keep-recent-releases.yml`.

Исходный код: репозиторий `pdd-translator`.
