# HeresyApps

This repository is used by Heresy to manage software releases and distribution.

## Distribution channels

Currently, this repository provides a Homebrew Tap.

## Available apps

The tap currently contains one app:

- **Facebook Messenger App** — unofficial macOS desktop app. Its cask is maintained in [`Casks/facebook-messenger-app.rb`](Casks/facebook-messenger-app.rb).

Install it with Homebrew:

```bash
brew tap KHeresy/apps https://github.com/KHeresy/HeresyApps
brew install --cask KHeresy/apps/facebook-messenger-app
```

After installation or upgrade, the cask clears the app's Gatekeeper quarantine attribute with `xattr`. The app's GitHub Actions workflow updates the cask's version and SHA256 after a release is published.