# Yorben's Scoop bucket

[![Tests](https://github.com/Yvsleyen00941/scoop-bucket/actions/workflows/ci.yml/badge.svg)](https://github.com/Yvsleyen00941/scoop-bucket/actions/workflows/ci.yml) [![Excavator](https://github.com/Yvsleyen00941/scoop-bucket/actions/workflows/excavator.yml/badge.svg)](https://github.com/Yvsleyen00941/scoop-bucket/actions/workflows/excavator.yml)

Free, open-source Windows apps by [Yorben Vander Sleyen](https://github.com/Yvsleyen00941), for [Scoop](https://scoop.sh).

```pwsh
scoop bucket add yorben https://github.com/Yvsleyen00941/scoop-bucket
scoop install yorben/frostline
scoop install yorben/hup
```

## Apps

| App | What it does |
| --- | --- |
| [Hup](https://yorben.me/hup/) | A little study buddy for your laptop. Open TikTok, Instagram, YouTube Shorts or another feed while you should be studying and he peeks over your browser; stay, and he smashes the tab shut. Works in Chrome, Edge, Brave, Firefox and Opera. [Source](https://github.com/Yvsleyen00941/Hup) |
| [Frostline](https://yorben.me/frostline/) | Snow on your Windows desktop. It piles up on top of every open window and on the taskbar, and a little red snowplow comes to clear it. There's a 20-second blizzard and a set of winter folder icons too. [Source](https://github.com/Yvsleyen00941/Frostline) |

Both install as the portable build and get a Start menu shortcut. They aren't signed yet, so SmartScreen may ask once: click More info → Run anyway.

Mac versions of these apps are in the Homebrew tap: [Yvsleyen00941/homebrew-tap](https://github.com/Yvsleyen00941/homebrew-tap).

Manifests update themselves through the Excavator workflow when a new release comes out.
