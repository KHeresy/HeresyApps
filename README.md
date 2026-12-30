# HeresyApps

This repository is used by Heresy to manage software releases and distribution. It provides a Homebrew Tap for macOS and a custom Scoop bucket for Windows.

## Available apps

### macOS — Homebrew

The Homebrew Tap contains one app:

- **Facebook Messenger App** — unofficial macOS desktop app ([project](https://github.com/KHeresy/FacebookMessengerApp)). Its cask is maintained in [`Casks/facebook-messenger-app.rb`](Casks/facebook-messenger-app.rb).

Install it with Homebrew:

```bash
brew tap KHeresy/apps https://github.com/KHeresy/HeresyApps
brew install --cask KHeresy/apps/facebook-messenger-app
```

After installation or upgrade, the cask clears the app's Gatekeeper quarantine attribute with `xattr`. The app's GitHub Actions workflow updates the cask's version and SHA256 after a release is published.

### Windows — Scoop

The Scoop bucket contains:

- **Facebook Messenger App** — unofficial desktop app ([project](https://github.com/KHeresy/FacebookMessengerApp)). Its manifest is [`bucket/facebook-messenger-app.json`](bucket/facebook-messenger-app.json).
- **YouTube Music** — desktop app for Windows ([project](https://github.com/KHeresy/WinYouTubeMusic)). Its manifest is [`bucket/win-youtube-music.json`](bucket/win-youtube-music.json).
- **Windows Explorer Selector** — a Windows Explorer enhancement tool ([project](https://github.com/KHeresy/WindowsExplorerSelector)). Its manifest is [`bucket/explorer-selector.json`](bucket/explorer-selector.json).
- **ShellBagCleanup** — selectively cleans Windows Explorer ShellBag records ([project](https://github.com/KHeresy/ShellBagCleanup)). Its manifest is [`bucket/shellbagcleanup.json`](bucket/shellbagcleanup.json); installation becomes available after its first release updates the manifest.
- **ClipboardAssistant** — Windows clipboard manager with customizable multi-step pipelines and plugins ([project](https://github.com/KHeresy/ClipboardAssistant)). Its manifest is [`bucket/clipboardassistant.json`](bucket/clipboardassistant.json); installation becomes available after its first release updates the manifest.

Add the bucket and install either app:

```powershell
scoop bucket add heresyapps https://github.com/KHeresy/HeresyApps
scoop install heresyapps/facebook-messenger-app
scoop install heresyapps/win-youtube-music
scoop install heresyapps/explorer-selector
scoop install heresyapps/shellbagcleanup
scoop install heresyapps/clipboardassistant
```

The Windows packages use portable ZIPs managed by Scoop; the Facebook Messenger NSIS installer is also available from GitHub Releases. Update Scoop and the apps with `scoop update` followed by `scoop update facebook-messenger-app`, `scoop update win-youtube-music`, or `scoop update explorer-selector`.

## 中文

此儲存庫由 Heresy 用於管理軟體發行與散佈，提供 macOS 的 Homebrew Tap，以及 Windows 的自訂 Scoop bucket。

### macOS — Homebrew

Homebrew Tap 目前提供以下應用程式：

- **Facebook Messenger App** — 非官方 macOS 桌面應用程式（[專案連結](https://github.com/KHeresy/FacebookMessengerApp)）。其 cask 維護於 [`Casks/facebook-messenger-app.rb`](Casks/facebook-messenger-app.rb)。

使用 Homebrew 安裝：

```bash
brew tap KHeresy/apps https://github.com/KHeresy/HeresyApps
brew install --cask KHeresy/apps/facebook-messenger-app
```

安裝或升級後，cask 會使用 `xattr` 清除應用程式的 Gatekeeper 隔離屬性。應用程式的 GitHub Actions 工作流程會在發佈新版後更新 cask 的版本與 SHA256。

### Windows — Scoop

Scoop bucket 提供以下應用程式：

- **Facebook Messenger App** — 非官方桌面應用程式（[專案連結](https://github.com/KHeresy/FacebookMessengerApp)）。其 manifest 維護於 [`bucket/facebook-messenger-app.json`](bucket/facebook-messenger-app.json)。
- **YouTube Music** — Windows 桌面應用程式（[專案連結](https://github.com/KHeresy/WinYouTubeMusic)）。其 manifest 維護於 [`bucket/win-youtube-music.json`](bucket/win-youtube-music.json)。
- **Windows Explorer Selector** — Windows 檔案總管增強工具（[專案連結](https://github.com/KHeresy/WindowsExplorerSelector)）。其 manifest 維護於 [`bucket/explorer-selector.json`](bucket/explorer-selector.json)。
- **ShellBagCleanup** — 選擇性清理 Windows 檔案總管的 ShellBag 記錄（[專案連結](https://github.com/KHeresy/ShellBagCleanup)）。其 manifest 維護於 [`bucket/shellbagcleanup.json`](bucket/shellbagcleanup.json)，首次發佈更新 manifest 後即可安裝。
- **ClipboardAssistant** — 支援多步驟處理流程與外掛擴充的 Windows 剪貼簿管理工具（[專案連結](https://github.com/KHeresy/ClipboardAssistant)）。其 manifest 維護於 [`bucket/clipboardassistant.json`](bucket/clipboardassistant.json)，首次發佈更新 manifest 後即可安裝。

新增 bucket 並安裝任一應用程式：

```powershell
scoop bucket add heresyapps https://github.com/KHeresy/HeresyApps
scoop install heresyapps/facebook-messenger-app
scoop install heresyapps/win-youtube-music
scoop install heresyapps/explorer-selector
scoop install heresyapps/shellbagcleanup
scoop install heresyapps/clipboardassistant
```

Windows 套件使用由 Scoop 管理的免安裝 ZIP；Facebook Messenger 的 NSIS 安裝程式也可從 GitHub Releases 取得。更新 Scoop 後，可使用 `scoop update facebook-messenger-app` 或 `scoop update win-youtube-music` 更新對應應用程式：

```powershell
scoop update
scoop update facebook-messenger-app
scoop update win-youtube-music
scoop update explorer-selector
scoop update shellbagcleanup
scoop update clipboardassistant
```
