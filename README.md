# 🎧 Spotishy

**A fast, colorful, offline music player for your own MP3s on Windows, vibe coded in a day.**

![Windows 10 and 11](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4)
![.NET 10](https://img.shields.io/badge/.NET-10-512BD4)
![Avalonia 12](https://img.shields.io/badge/UI-Avalonia%2012-8B5CF6)
![96 tests](https://img.shields.io/badge/tests-96%20passing-2EA44F)
![Vibe coded](https://img.shields.io/badge/vibe%20coded-Claude%20Code-D97757)

![Spotishy showing the song library and the now-playing panel in the Sunset skin](docs/screenshot.webp)

I wanted a music player for the files I already own: light on memory, quick to show covers and song
info, styled the way I like, and happy to keep playing in the background. So I described it to an AI
coding agent and built it by conversation.

## ✨ What it does

| | |
|---|---|
| 🏠 **Home** | Liked songs, playlists, recently played albums, shuffled artist mixes |
| 📚 **Library** | Songs, albums, artists, playlists, queue, likes, and search that ignores accents and works with Arabic |
| ▶️ **Playback** | MP3, OGG, WAV, AIFF · gapless track changes · shuffle and repeat · resumes where you left off |
| 🎤 **Lyrics** | From `.lrc` files or song tags · the current line is highlighted · click a line to jump to it |
| 🌙 **Background** | Tray icon · Windows media controls and media keys · keeps the PC awake · optional start with Windows |
| 🎨 **Your look** | 5 skins, 3 layouts including a mini player, colors pulled from cover art |
| 🛠️ **Tweakable** | Skins and layouts are plain text files. Save one and the app updates at once |
| 🔒 **Private** | No account, no ads, no internet requests in the app's code. Your music files are never modified |

## 💸 Spotishy vs. paid streaming apps

Different tools for different jobs. If you own your music, here is where Spotishy wins:

| | Spotishy | Typical paid streaming app |
|---|---|---|
| Price | Free for personal use | Monthly subscription |
| Account | None | Required |
| Ads | None | None when you pay, often present on free tiers |
| Internet | Not needed | Needed, except for downloaded songs |
| Your own MP3s | The whole point | Usually an afterthought |
| Your music | Files stay yours | Access usually ends with the subscription |
| Listening data | Stays on your PC | Usually collected by the service |
| Customization | Edit colors, fonts and panel layout | Limited |

**Where paid apps still win:** millions of songs to discover, personal recommendations, phone apps and
syncing between devices. Spotishy plays the music *you* have, on Windows.

## ⚡ Performance

Measured on one Windows 11 PC with a generated library of **2,001 short silent MP3s with cover art**.
Real libraries will differ.

| Measure | Result |
|---|---|
| First scan | about 5 s |
| Rescan with nothing changed | about 0.2 s |
| Startup | about 1.3 to 1.9 s |
| Memory in Task Manager, window open | about 65 to 90 MB |
| Memory in Task Manager, playing in the tray | about 55 to 70 MB |
| Total working set, including shared libraries | about 180 to 220 MB |
| CPU when paused | about 0% |
| CPU playing in the tray | under 2% of one core |
| Searching 2,000 songs | under 50 ms (automated test) |

**How it stays light**

- The cached library appears first; only new or changed files are read again.
- Each album cover is shrunk once, stored once and loaded only when it is on screen.
- Long lists only build the rows you can see.
- Closing to the tray throws away the interface and the loaded covers.

## 🧱 Tech stack

| Layer | Choice |
|---|---|
| Language | C# on .NET 10 |
| Interface | [Avalonia 12](https://avaloniaui.net/) with CommunityToolkit.Mvvm |
| Audio | [BASS and BASSmix](https://www.un4seen.com/) through ManagedBass |
| Tags and lyrics | ATL.NET (`z440.atl.core`) |
| Images | SkiaSharp |
| Storage | JSON files with source-generated `System.Text.Json`, no database |
| Windows features | Tray, System Media Transport Controls, power management, named pipes |
| Tests | xUnit and Avalonia Headless |
| Installer | Inno Setup 6 |

```mermaid
flowchart LR
    A[Your music files] --> B[Scanner]
    B --> C[(Library cache<br/>and thumbnails)]
    C --> D[Avalonia interface]
    D --> E[Playback controller<br/>and queue]
    E --> F[BASS mixer] --> G[Speakers]
    E <--> H[Tray and Windows<br/>media controls]
```

## 🤖 How it was vibe coded

Built with **Claude Code** (Claude Sonnet 5.5). I set the goals and made the choices; the agent wrote
the code, tested it and reported back.

| Round | What I asked (lightly tidied) | What came out |
|---|---|---|
| 1 | *"I want my own local music player for Windows: RAM efficient, fast at loading covers and MP3 info, with my own UI customization and background playing with no limits."* | It checked my PC, asked about the tech stack, customization and library size, and wrote a plan. After I approved it: scanning, playback, tray, skins and layouts |
| 2 | *"I want the UI to be more professional, like this, with more vibrant colors."* (plus a reference screenshot) | New title bar, home page, cover-based colors, liked songs |
| 3 | *"Yes, add lyrics."* | A lyrics preview card and a full page that follows the song |
| 4 | *"Name it Spotishy, and how can I give an installer to friends?"* | Rename that keeps existing data, and a one-file installer |

**What made it work**

- **Plan before code.** Choices were agreed up front.
- **Tests alongside features.** 96 of them, including the real audio engine on a silent device and the
  whole interface rendered without a screen.
- **Screenshots as feedback.** The agent looked at the rendered screens and fixed what looked wrong.
- **Measure, don't guess.** Memory, startup and CPU were measured on release builds, including the
  results that missed a target.

**It wasn't all smooth.** An interface test hung forever because the test harness was shutting itself
down from its own thread. A new lyrics button pushed the full-screen button off the smallest window.
The nicer interface cost some extra memory. Each was tracked down, then fixed or reported plainly.

## 📊 In numbers

- About **9,300** lines of C# and XAML, plus about **1,700** lines of tests
- **96** automated tests
- **5** skins and **3** layouts
- A **49 MB** installer that needs nothing else installed (64-bit Windows 10 version 2004 or later, or Windows 11)

## 🗺️ Status

This repository is the project showcase; the source code and installer are not published here.
Ideas for later: equalizer, crossfade, tag editor, online lyrics search and a drag-and-drop layout editor.

## 📄 Notes

- A personal, non-commercial project. The BASS audio library is free for non-commercial use only.
- Spotishy is not affiliated with, endorsed by or connected to Spotify.
- Album artwork and song titles in the screenshot belong to their respective owners.
