# HeresyApps

This repository is used by Heresy to manage software releases and distribution.

## Distribution channels

This repository provides a Homebrew Tap and a custom Scoop bucket.

## Available apps

The Homebrew Tap currently contains one app:

- **Facebook Messenger App** — unofficial macOS desktop app. Its cask is maintained in [`Casks/facebook-messenger-app.rb`](Casks/facebook-messenger-app.rb).

Install it with Homebrew:

```bash
brew tap KHeresy/apps https://github.com/KHeresy/HeresyApps
brew install --cask KHeresy/apps/facebook-messenger-app
```

After installation or upgrade, the cask clears the app's Gatekeeper quarantine attribute with `xattr`. The app's GitHub Actions workflow updates the cask's version and SHA256 after a release is published.

## Scoop bucket

The Windows package uses a portable ZIP managed by Scoop; the NSIS installer remains available from GitHub Releases. The bucket manifest is added automatically when the next Scoop-compatible release is published.

```powershell
scoop bucket add heresyapps https://github.com/KHeresy/HeresyApps
scoop install heresyapps/facebook-messenger-app
```

Update it with `scoop update` followed by `scoop update facebook-messenger-app`.
