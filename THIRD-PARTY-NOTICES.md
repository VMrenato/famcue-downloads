# Third-party notices

The Famcue apps include the following open-source software. Each component
remains under its own license.

## Windows app: mpv (player)

The Windows installer includes `mpv.exe`, an unmodified official Windows build
of the mpv media player (build `mpv-x86_64-20261101-git-48fca90e8c`, from
https://sourceforge.net/projects/mpv-player-windows/). It runs as a separate
program and is not linked into Famcue.

- mpv is free software licensed under the GNU General Public License,
  version 2 or later (this Windows build includes components that make the
  build as a whole GPL version 3). License texts:
  https://www.gnu.org/licenses/gpl-3.0.html and
  https://github.com/mpv-player/mpv/blob/master/Copyright
- A copy of that exact build archive is kept in this repository at
  `third-party/mpv/` (SHA-256 `7a887a10b74c1a4a7e8c29ead8300cfc610c466c4686bf9dcb92ca2f224ba110`).
- Source code of mpv: https://github.com/mpv-player/mpv
  (commit `48fca90e8c`).
- Build scripts and sources of the bundled libraries (FFmpeg and others):
  https://github.com/shinchiro/mpv-winbuild-cmake
- On request to contato@famcue.app we will send the complete corresponding
  source code of the mpv build we distribute, for at least three years after
  the last release that includes it.

## All apps

| Component | License |
| --- | --- |
| React, React DOM | MIT |
| hls.js | Apache-2.0 |
| fflate | MIT |
| qrcode-generator | MIT |
| core-js | MIT |
| Capacitor (Android app) | MIT |
| Tauri (Windows app) | MIT / Apache-2.0 |
| Microsoft Edge WebView2 (Windows app, system component) | Microsoft Software License |

The full license texts of the MIT and Apache-2.0 components are available at
https://opensource.org/license/mit and https://www.apache.org/licenses/LICENSE-2.0.
