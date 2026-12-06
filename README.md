# Grabber releases

Release builds of Grabber for macOS (Apple Silicon).

**[Download the latest version](https://github.com/shiva2021/grabber-releases/releases/latest)**: open the `.dmg` and drag Grabber to Applications. Later versions install from inside Grabber.

## Signed and notarised by Apple

From version 0.28.0, every Grabber release is:

- **Signed with an Apple Developer ID** (Team ID `QY9943BAB2`), so macOS can tell the app comes from us and has not been changed since it was built.
- **Notarised by Apple**, which means Apple has scanned that exact build and issued a ticket for it. Grabber opens like any other Mac app you download, with no "Open Anyway" step.
- **Updated only with builds we signed.** Grabber installs an update only when it carries both our update signature and the same Apple signature.

### Check your copy

```sh
spctl -a -vv /Applications/Grabber.app
codesign -dv --verbose=2 /Applications/Grabber.app
```

The first should report `source=Notarized Developer ID`. The second should show `TeamIdentifier=QY9943BAB2`. If either says something else, do not run that copy; download Grabber again from this page.

### Older versions

Versions before 0.28.0 were not signed with a Developer ID. If you have one, open Grabber and let it update itself, or download the latest version above.

## What is in a release

- `Grabber-<version>-arm64.dmg`: the installer for a new install.
- `Grabber-darwin-arm64-<version>.zip`, its `.sig` and `appcast.xml`: used by Grabber's own updater. You do not need to download these.

Only the latest version keeps its downloads.
