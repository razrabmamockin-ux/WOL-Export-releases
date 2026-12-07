# WOL Export Releases

Официальные готовые сборки десктопного приложения **WOL Export** для выгрузки статей и библейских стихов с `wol.jw.org` в Word (`.docx`), `.doc`, Markdown и текст.

- **Страница релизов:** https://github.com/razrabmamockin-ux/WOL-Export-releases/releases
- **Последняя версия:** https://github.com/razrabmamockin-ux/WOL-Export-releases/releases/latest
- **Манифест обновлений:** [`version.json`](https://raw.githubusercontent.com/razrabmamockin-ux/WOL-Export-releases/main/version.json)

## Установка на macOS (Apple Silicon / arm64)

1. Скачайте **`WOL-Export-macos-arm64-v*.zip`** из [последнего релиза](https://github.com/razrabmamockin-ux/WOL-Export-releases/releases/latest).
2. Распакуйте архив и перетащите **`WOL-Export.app`** в папку **`Программы` (`Applications`)**.
3. В каждом релизе публикуются контрольные суммы [`SHA256SUMS.txt`](https://github.com/razrabmamockin-ux/WOL-Export-releases/releases/latest).

### Первый запуск (без сертификата разработчика Apple)
Если macOS показывает предупреждение безопасности при первом открытии:
- Нажмите **правой кнопкой мыши по `WOL-Export.app` → Открыть**, либо выполните в Терминале:

```bash
xattr -cr /Applications/WOL-Export.app
```

## Автообновление внутри приложения

Начиная с `v1.8.0`, WOL Export проверяет свежие релизы напрямую в этом репозитории и загружает `app.asar` с проверкой контрольной суммы **SHA-256**.
