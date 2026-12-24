# Famcue downloads

Famcue plays your own M3U and Xtream lists and Stremio addons. It includes live TV, a programme guide, films, series and scheduled events. Famcue supplies no content. Only use sources you have the right to access.

**Using 3.0.8 or an earlier v3 test build?** Install the [latest stable version](https://github.com/VMrenato/famcue-downloads/releases/latest) manually once to receive future update notices.

## Latest stable downloads

| Device | Download | Installation |
| --- | --- | --- |
| Android | [Famcue.apk](https://github.com/VMrenato/famcue-downloads/releases/latest/download/Famcue.apk) | Open the signed APK to install or update the public app. The separate beta app uses a different package ID. |
| Windows 10 or 11 (x64) | [Famcue-Setup.exe](https://github.com/VMrenato/famcue-downloads/releases/latest/download/Famcue-Setup.exe) | Run the unsigned installer. It includes mpv. [Windows guide](https://famcue.app/en/windows) |
| Linux (x86-64) | [Famcue.AppImage](https://github.com/VMrenato/famcue-downloads/releases/latest/download/Famcue.AppImage) | Run `chmod +x Famcue.AppImage`, then `./Famcue.AppImage`. [Linux guide](https://famcue.app/en/linux) |
| Samsung TV (Tizen 4+) | [Famcue.wgt](https://github.com/VMrenato/famcue-downloads/releases/latest/download/Famcue.wgt) | Use Apps2Samsung or Tizen Studio to sign the package for your TV and install it in Developer Mode. [Samsung guide](https://famcue.app/en/samsung-tv) |
| LG TV (webOS 4+) | [Famcue.ipk](https://github.com/VMrenato/famcue-downloads/releases/latest/download/Famcue.ipk) | Enable Developer Mode and install with webOS Dev Manager or `ares-install`. [LG guide](https://famcue.app/en/lg-tv) |

[Read the 3.0.10 release notes](https://github.com/VMrenato/famcue-downloads/releases/tag/v3.0.10).

Some devices still display “Famcue v3 beta” or “Famcue v3 teste”. The stable release keeps the same v3 app identities. Check the version number to identify your build.

## How updates work

Starting with 3.0.9, Famcue checks [GitHub’s latest stable release](https://github.com/VMrenato/famcue-downloads/releases/latest) when you start the app. It caches the result for 12 hours. You’ll see a notice only if the release is newer and includes an installer for your device.

Choose **Later** to hide that version for three days. When you’re ready, download the new package and install it using the same method as before. Famcue does not install updates automatically.

## Verify a download

Compare the SHA-256 hash of your file with its entry in [SHA256SUMS.txt](https://github.com/VMrenato/famcue-downloads/releases/latest/download/SHA256SUMS.txt). For older versions, use the checksum file from the [matching release](https://github.com/VMrenato/famcue-downloads/releases).

On Windows, run this in PowerShell from the download folder.

```powershell
Get-FileHash .\Famcue-Setup.exe -Algorithm SHA256
```

On Linux, run this from the download folder.

```sh
sha256sum Famcue.AppImage
```

## About this repository

This public repository hosts installers and [release notes](https://github.com/VMrenato/famcue-downloads/releases). Famcue’s source code is private. Visit [famcue.app](https://famcue.app) to manage your lists, profiles and devices.

Famcue is free to use under the terms in [LICENSE](LICENSE). See [third-party notices](THIRD-PARTY-NOTICES.md) for software included in the apps.

[Contact Famcue](mailto:contato@famcue.app)
