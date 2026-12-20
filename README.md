<p align="center">
  <img src="assets/header.png" alt="Gökay: C++, GPU and video on PlayStation 4. I build V7 Player, an open-source 4K HDR media player for PS4." width="100%">
</p>

I write native software where every millisecond counts. My main project is **V7 Player**, a media player for jailbroken
PS4 consoles written in C++: it streams, decodes, enhances and draws 4K HDR video on a console from 2013, with an
interface made for the DualShock 4. It is free, open source (GPL-3.0) and used by thousands of players.

## Featured project

<p align="center">
  <a href="https://github.com/realityofai32-stack/PS4-IPTV-STREMIO">
    <img src="https://raw.githubusercontent.com/realityofai32-stack/PS4-IPTV-STREMIO/main/docs/screenshots/1.0.0/banner.png" alt="V7 Player: media player for jailbroken PS4" width="100%">
  </a>
</p>

<p align="center">
  <a href="https://github.com/realityofai32-stack/PS4-IPTV-STREMIO/releases/latest"><img src="https://img.shields.io/github/v/release/realityofai32-stack/PS4-IPTV-STREMIO?label=release&style=flat-square&color=b8924a" alt="Latest release"></a>
  <a href="https://github.com/realityofai32-stack/PS4-IPTV-STREMIO/releases"><img src="https://img.shields.io/github/downloads/realityofai32-stack/PS4-IPTV-STREMIO/total?label=downloads&style=flat-square&color=2ea043" alt="Total downloads"></a>
  <a href="https://github.com/realityofai32-stack/PS4-IPTV-STREMIO/stargazers"><img src="https://img.shields.io/github/stars/realityofai32-stack/PS4-IPTV-STREMIO?style=flat-square&color=e3b341" alt="Stars"></a>
  <a href="https://github.com/realityofai32-stack/PS4-IPTV-STREMIO/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-GPL--3.0-3b82f6?style=flat-square" alt="License: GPL-3.0"></a>
</p>

<p align="center">
  <a href="https://github.com/realityofai32-stack/PS4-IPTV-STREMIO/releases/latest"><b>Download V7 Player Lite (free)</b></a>
  &nbsp;·&nbsp;
  <a href="https://www.patreon.com/V7Player/posts/v7-player-178023646"><b>V7 Player Premium</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/realityofai32-stack/PS4-IPTV-STREMIO/blob/main/docs/USER-GUIDE.md">User guide</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/realityofai32-stack/PS4-IPTV-STREMIO/issues">Report a problem</a>
</p>

Live TV, films and series from Xtream Codes, M3U, Stalker / MAG, Jellyfin / Emby and Stremio add-ons, plus torrents,
local files and offline downloads, all in one app.

### Under the hood

| Area | What I built |
| --- | --- |
| **Motion Smoothing** | Own motion search and frame interpolation that turns 24 FPS films into 50 or 60 FPS, drawn by compute kernels on the PS4's GPU through hand-built command packets. |
| **Picture Restoration** | A custom FFmpeg filter that removes blocking and banding from low-bitrate streams in real time. |
| **Sound** | Dialogue Enhancement, Night Mode loudness control and a limiter, mixing Dolby and DTS surround to stereo. |
| **Decoding** | Hardware H.264 through the console's video decoder, wrapped as an FFmpeg decoder; HEVC 10-bit and HDR10 / HLG in software. |
| **Streaming** | A native Stremio client (QR sign-in, add-ons, library sync) and torrents that play while they download. |
| **Engineering** | Linux cross-toolchain, reproducible PKG builds, host test suites and on-console validation runs with frame-timing reports. |

## Tech

<p>
  <img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++">
  <img src="https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black" alt="C">
  <img src="https://img.shields.io/badge/CMake-064F8C?style=flat-square&logo=cmake&logoColor=white" alt="CMake">
  <img src="https://img.shields.io/badge/FFmpeg-007808?style=flat-square&logo=ffmpeg&logoColor=white" alt="FFmpeg">
  <img src="https://img.shields.io/badge/mpv-691F69?style=flat-square&logo=mpv&logoColor=white" alt="mpv">
  <img src="https://img.shields.io/badge/PlayStation_4-003791?style=flat-square&logo=playstation&logoColor=white" alt="PlayStation 4">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Linux-1f2328?style=flat-square&logo=linux&logoColor=white" alt="Linux">
  <img src="https://img.shields.io/badge/Java-b07219?style=flat-square&logo=openjdk&logoColor=white" alt="Java">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white" alt="SQL">
</p>

**Focus:** native applications · real-time video and audio · GPU programming · open-source software

## Support

V7 Player Lite is free and stays free. If you enjoy it, [V7 Player Premium on Patreon](https://www.patreon.com/V7Player/posts/v7-player-178023646)
is a one-time purchase that adds Motion Smoothing, Picture Restoration, Dialogue Enhancement and Night Mode, and it
funds the work on both editions. A ⭐ on [the repository](https://github.com/realityofai32-stack/PS4-IPTV-STREMIO)
helps other people find it.

<sub>V7 Player is a player only: it provides no channels, accounts or content. PlayStation is a trademark of Sony
Interactive Entertainment; V7 Player is not affiliated with Sony.</sub>
