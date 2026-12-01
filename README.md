# Famcue downloads

Installers for **Famcue**, a media player for your own IPTV lists (M3U, Xtream) and Stremio addons.

Get them from **https://famcue.app/baixar**, or directly here:

| Platform | File | Notes |
| --- | --- | --- |
| Samsung TV (Tizen 4+, 2018 models and newer) | [Famcue.wgt](https://github.com/VMrenato/famcue-downloads/releases/latest/download/Famcue.wgt) | Install with Apps2Samsung or Tizen Studio. |
| LG TV (webOS 4+, 2018 models and newer) | [Famcue.ipk](https://github.com/VMrenato/famcue-downloads/releases/latest/download/Famcue.ipk) | Install in webOS Developer Mode (webOS Dev Manager or ares-install). |
| Android 7+ | [Famcue.apk](https://github.com/VMrenato/famcue-downloads/releases/latest/download/Famcue.apk) | Allow installing apps from this source when asked. |
| iPhone and iPad (iOS 15+) | [Famcue.ipa](https://github.com/VMrenato/famcue-downloads/releases/latest/download/Famcue.ipa) | Not signed: install it with AltStore or SideStore (see below). |
| Windows 10 / 11 | [Famcue-Setup.exe](https://github.com/VMrenato/famcue-downloads/releases/latest/download/Famcue-Setup.exe) | Not code-signed: if SmartScreen warns, choose *More info* > *Run anyway*. |
| Linux x86_64 (Ubuntu 22.04, Debian 12, Fedora 38 or newer) | [Famcue.AppImage](https://github.com/VMrenato/famcue-downloads/releases/latest/download/Famcue.AppImage) | Make it executable and open it; if it does not start, install libfuse2. |

### iPhone and iPad

The iPhone app is installed with [AltStore](https://altstore.io) or [SideStore](https://sidestore.io),
which sign it on your phone with your own Apple ID (free) and renew it every 7 days.
Add the Famcue source in AltStore or SideStore (Sources > +):

```
https://raw.githubusercontent.com/VMrenato/famcue-downloads/main/apps.json
```

New versions then show up in AltStore or SideStore by themselves.

All versions are on the [Releases](https://github.com/VMrenato/famcue-downloads/releases) page.

Check a file against [SHA256SUMS.txt](https://github.com/VMrenato/famcue-downloads/releases/latest/download/SHA256SUMS.txt), for example on Windows:

```
Get-FileHash .\Famcue-Setup.exe -Algorithm SHA256
```

What changed in each version: https://famcue.app/novidades

## About this repository

This repository only hosts the installers. Famcue's source code is not public.
Famcue does not provide any content: it plays the lists and addons you add yourself.
Only add lists and addons you have the right to use.

Famcue is free to use under the terms in [LICENSE](LICENSE). Third-party software
included in the apps is listed in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

Contact: contato@famcue.app
