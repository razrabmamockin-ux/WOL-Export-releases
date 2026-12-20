# WOL Export Releases

Официальные готовые сборки десктопного приложения **WOL Export** для выгрузки статей и библейских стихов с `wol.jw.org` в Word (`.docx`), `.doc`, Markdown и текст.

- **Сайт:** https://wol-export.antkeep-medi-3704.chatgpt.site
- **Страница релизов:** https://github.com/razrabmamockin-ux/WOL-Export-releases/releases
- **Последняя версия:** https://github.com/razrabmamockin-ux/WOL-Export-releases/releases/latest
- **Манифест обновлений:** [`version.json`](https://raw.githubusercontent.com/razrabmamockin-ux/WOL-Export-releases/main/version.json)

## Установка на macOS (Apple Silicon / arm64)

1. Скачайте **`WOL-Export-macos-arm64-v*.zip`** из [последнего релиза](https://github.com/razrabmamockin-ux/WOL-Export-releases/releases/latest).
2. Распакуйте архив и перетащите **`WOL-Export.app`** в папку **`Программы` (`Applications`)**.
3. В каждом релизе публикуются контрольные суммы [`SHA256SUMS.txt`](https://github.com/razrabmamockin-ux/WOL-Export-releases/releases/latest).

### Первый запуск на macOS (без сертификата разработчика Apple)
Если macOS показывает предупреждение безопасности при первом открытии:
- Нажмите **правой кнопкой мыши по `WOL-Export.app` → Открыть**, либо выполните в Терминале:

```bash
xattr -cr /Applications/WOL-Export.app
```

## Установка на Windows (10/11, 64-bit)

- **Установщик:** скачайте **`WOL-Export-Setup-v*-x64.exe`** из [последнего релиза](https://github.com/razrabmamockin-ux/WOL-Export-releases/releases/latest) и запустите (устанавливается в профиль пользователя без прав администратора, чтобы работало встроенное автообновление).
- **Portable-версия:** скачайте **`WOL-Export-win32-x64-v*.zip`**, распакуйте в любую папку и запустите `WOL-Export.exe`.
- **Microsoft Defender SmartScreen:** если для неподписанной сборки появится предупреждение, нажмите **«Подробнее» → «Выполнить в любом случае»**.

## Автообновление внутри приложения

WOL Export проверяет свежие релизы напрямую в этом репозитории и загружает `app.asar` с проверкой контрольной суммы **SHA-256**. На Windows замена файла выполняется безопасно после закрытия процесса через фоновый PowerShell-скрипт.
