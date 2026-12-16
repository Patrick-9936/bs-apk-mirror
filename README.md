# bs-apk-mirror

GitHub Actions mirror of the current Null's Brawl APK published at
`https://dnull.xyz/latest_bs`.

Каждый запуск:

1. резолвит редирект `latest_bs` → `nb_<version>_release_<build>.apk`,
2. скачивает файл с браузерным User-Agent,
3. проверяет zip-магию и наличие `AndroidManifest.xml`,
4. считает SHA-256 и размер,
5. публикует release с тегом `v<version>` и файлом APK,
6. коммитит `latest.json` и `HASHES` в `main`.

## Запуск вручную

```sh
gh workflow run "Mirror latest APK" -R Patrick-9936/bs-apk-mirror
gh run list -R Patrick-9936/bs-apk-mirror -L 3
```

Плюс расписание — раз в сутки в 04:00 UTC.

## latest.json

```json
{
  "version": "70.877",
  "build": "27b91f81",
  "file": "nb_70.877_release_27b91f81.apk",
  "sha256": "...",
  "size": 0,
  "source": "https://dnull.xyz/latest_bs",
  "resolved_url": "https://tempweb.nullsusercontent.com/fpapk/nb_70.877_release_27b91f81.apk"
}
```
