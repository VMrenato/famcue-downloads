# Famcue downloads

Installers for **Famcue**, a media player for your own IPTV lists (M3U, Xtream) and Stremio addons.

Get them from **https://famcue.app/baixar**, or directly here:

| Platform | File | Notes |
| --- | --- | --- |
| Samsung TV (Tizen 4+, 2018 models and newer) | [Famcue.wgt](https://github.com/VMrenato/famcue-downloads/releases/latest/download/Famcue.wgt) | Install with Apps2Samsung or Tizen Studio. |
| LG TV (webOS 4+, 2018 models and newer) | [Famcue.ipk](https://github.com/VMrenato/famcue-downloads/releases/latest/download/Famcue.ipk) | Install in LG Developer Mode with webOS Dev Manager (see below). |
| Android 7+ | [Famcue.apk](https://github.com/VMrenato/famcue-downloads/releases/latest/download/Famcue.apk) | Allow installing apps from this source when asked. |
| Windows 10 / 11 | [Famcue-Setup.exe](https://github.com/VMrenato/famcue-downloads/releases/latest/download/Famcue-Setup.exe) | Not code-signed: if SmartScreen warns, choose *More info* > *Run anyway*. |

All versions are on the [Releases](https://github.com/VMrenato/famcue-downloads/releases) page.

Check a file against [SHA256SUMS.txt](https://github.com/VMrenato/famcue-downloads/releases/latest/download/SHA256SUMS.txt), for example on Windows:

```
Get-FileHash .\Famcue-Setup.exe -Algorithm SHA256
```

### Installing on an LG TV

1. On the TV, install **Developer Mode** from the LG Content Store and sign in with a free LG developer account (webostv.developer.lge.com). Turn Dev Mode on; the TV restarts.
2. On your computer, install **webOS Dev Manager** and add the TV with the IP and passphrase shown in the Developer Mode app.
3. Install `Famcue.ipk` from webOS Dev Manager. Dev Mode lasts 50 hours: extend it in the Developer Mode app before it runs out, or the TV removes the app.

What changed in each version: https://famcue.app/novidades

## About this repository

This repository only hosts the installers. Famcue's source code is not public.
Famcue does not provide any content: it plays the lists and addons you add yourself.
Only add lists and addons you have the right to use.

Famcue is free to use under the terms in [LICENSE](LICENSE). Third-party software
included in the apps is listed in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

Contact: contato@famcue.app
