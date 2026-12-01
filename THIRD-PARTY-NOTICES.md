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

## iPhone and iPad app: libmpv and FFmpeg (player)

The iPhone app includes libmpv and FFmpeg, built under the GNU Lesser General
Public License (LGPL) by the MPVKit project (https://github.com/mpvkit/MPVKit,
release `1.1.0-n9.0.2`, its LGPL product `MPVKit`), together with the
libraries that build uses (libplacebo, libass, FreeType, FriBidi, HarfBuzz,
dav1d, MoltenVK and others, under LGPL, BSD, MIT, Apache-2.0 or similar
licenses). They are not modified by Famcue.

- mpv (libmpv): LGPL version 2.1 or later, https://github.com/mpv-player/mpv
- FFmpeg: LGPL version 2.1 or later, https://ffmpeg.org
- Build scripts and the sources they use: https://github.com/mpvkit/MPVKit
- These libraries are linked statically into the app. On request to
  contato@famcue.app we will provide the object files of Famcue needed to
  relink the app with a modified version of these libraries, and the
  complete corresponding source code of the libraries we distribute, for at
  least three years after the last release that includes them.
- License texts: https://www.gnu.org/licenses/old-licenses/lgpl-2.1.html

## All apps

| Component | License |
| --- | --- |
| React, React DOM | MIT |
| hls.js | Apache-2.0 |
| fflate | MIT |
| qrcode-generator | MIT |
| core-js | MIT |
| Capacitor (Android and iPhone apps) | MIT |
| Tauri (Windows app) | MIT / Apache-2.0 |
| Microsoft Edge WebView2 (Windows app, system component) | Microsoft Software License |

The full license texts of the MIT and Apache-2.0 components are available at
https://opensource.org/license/mit and https://www.apache.org/licenses/LICENSE-2.0.
