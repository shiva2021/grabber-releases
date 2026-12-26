# Grabber releases

Release builds of Grabber for macOS 13 (Ventura) or later, on Apple silicon and Intel Macs, and an experimental, unsigned build for Windows.

**[Download the latest version](https://github.com/shiva2021/grabber-releases/releases/latest)**: on a Mac, open the `.dmg` and drag Grabber to Applications; on Windows, run the `.exe`. Later versions install from inside Grabber.

| Your computer | Download |
| --- | --- |
| Mac with Apple silicon (M1 or later) | `Grabber-<version>-apple-silicon.dmg` |
| Mac with Intel | `Grabber-<version>-intel.dmg` |
| Windows PC (64-bit), experimental, unsigned | `Grabber-<version>-windows-setup.exe` |

Not sure which Mac you have? Open the Apple menu and choose About This Mac. "Chip" means Apple silicon; "Processor" means Intel. If Grabber "is not supported on this Mac", you have the other download.

## Windows (experimental, unsigned)

Grabber needs Windows 11, or Windows 10 version 1809 or later, on a 64-bit Intel or AMD processor. 32-bit Windows does not work, and Arm PCs are not tested. To see what you have, open Settings, System, About.

- **Experimental** means the Windows version is new and has been used far less than the Mac one, so expect some faults.
- **Unsigned** means the app does not carry a Windows code signature yet, so Windows cannot tell who made it.

### Install

1. Download `Grabber-<version>-windows-setup.exe` from the [latest release](https://github.com/shiva2021/grabber-releases/releases/latest) and run it. It installs for your account only and does not ask for an administrator.
2. If Windows says "Windows protected your PC", choose "More info", then "Run anyway".

A Windows 11 PC with Smart App Control on can block Grabber with no way past. Grabber cannot be installed there yet.

### Check your download

In PowerShell, in the folder of the download:

```powershell
Get-FileHash .\Grabber-<version>-windows-setup.exe
```

The result should match the SHA-256 on the release page. Later updates are checked by Grabber itself, which installs only updates that carry our update signature.

### Sites that need you to be signed in

Import your cookies from Firefox. Chrome and browsers built like it lock their cookies on Windows, so Grabber often cannot read them.

## Signed and notarised by Apple

From version 0.28.0, every Grabber release for Mac is:

- **Signed with an Apple Developer ID** so macOS can tell the app comes from us and has not been changed since it was built.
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

- `Grabber-<version>-apple-silicon.dmg` and `Grabber-<version>-intel.dmg`: the installers for a new install.
- `Grabber-darwin-arm64-<version>.zip` and `Grabber-darwin-x64-<version>.zip`, their `.sig` files, `appcast.xml` and `appcast-intel.xml`: used by Grabber's own updater on a Mac. You do not need to download these.
- `Grabber-<version>-windows-setup.exe`: the Windows installer.
- `Grabber-<version>-full.nupkg` and `update-windows.json`: used by Grabber's own updater on Windows. You do not need to download these.

Only the latest version keeps its downloads.
