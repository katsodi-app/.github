<div align="center">

<img src="https://raw.githubusercontent.com/katsodi-app/katsodi-web/main/public/icons/icon-192.png" alt="Katsodi" width="96" />

# Katsodi

**Watch, listen and spend time together.**

Rooms for films, music and conversation: a shared player, voice, chat and screen demos, on the web, Windows, Linux and Android.

[![Website](https://img.shields.io/badge/website-katsodi.watch-c6f36b?style=flat-square&labelColor=0d0d10)](https://katsodi.watch)
[![Platforms](https://img.shields.io/badge/platforms-Web%20·%20Windows%20·%20Linux%20·%20Android-2ec4b6?style=flat-square&labelColor=0d0d10)](#apps)
[![Discord](https://img.shields.io/badge/Discord-community-5865f2?style=flat-square&logo=discord&logoColor=white&labelColor=0d0d10)](https://discord.gg/hDpZq49wCU)
[![Telegram](https://img.shields.io/badge/Telegram-@katsodi-26a5e4?style=flat-square&logo=telegram&logoColor=white&labelColor=0d0d10)](https://t.me/katsodi)
[![License](https://img.shields.io/badge/license-MIT-534dff?style=flat-square&labelColor=0d0d10)](https://github.com/katsodi-app/katsodi-web/blob/main/LICENSE)

[Open Katsodi](https://katsodi.watch) • [Download the apps](https://katsodi.watch/overview) • [Discord](https://discord.gg/hDpZq49wCU)

<br/>

<img src="https://raw.githubusercontent.com/katsodi-app/katsodi-desktop/main/.github/assets/windows/room.webp" alt="A Katsodi room: the shared player, the chat and the people in it" width="100%" />

<sub>A room in the Windows app. The film is <a href="https://peach.blender.org/">Big Buck Bunny</a> © Blender Foundation, CC BY 3.0; the chat is sample text.</sub>

</div>

---

## What Katsodi is

Katsodi is a place to spend an evening with your people when you are not in the same room. Someone opens a room, puts on a film, an episode, a stream or a playlist, and everyone watches the same moment: play, pause and seek reach the whole room at once. Next to the player there is a chat and a voice channel, so the conversation happens where the film is.

Katsodi never hosts or downloads films or music. It plays them through the providers' own players (YouTube, VK Video, Twitch, Kick, Vimeo, Rutube, SoundCloud, Spotify and others), each person's own subscription for Netflix, HBO Max, Prime Video, Disney+ and Crunchyroll, and live screen sharing for everything else.

## Features

- **Rooms.** Public and private rooms with invitations, owner and moderator roles and a shared queue. Rooms that nobody uses tidy themselves away.
- **Shared player.** One timeline for the whole room wherever the provider's player allows it; a link check tells in advance what will sync.
- **Voice and chat.** LiveKit voice with echo cancellation and per-person volume; chat with replies, stickers, pictures and spoilers.
- **Screen demos.** Share a tab, a window or a screen with its sound, and draw on top together: pen, arrows, boxes, text and stamps.
- **Shared browser.** The host opens a browser for the room and decides who may click and type in it.
- **Music.** The most-streamed songs of all time, weekly Spotify and YouTube charts, collections, synced lyrics and music rooms.
- **Fandoms.** 150 worlds of film, anime, games, books, music and sport, to find rooms and people who get your references.
- **People.** Profiles, friends, achievements and time spent together.
- **Polish.** Russian and English, several themes, an installable web app, a low-resource mode and WCAG 2.1 AA checks.

## Apps

One account works everywhere. The website is also the server: the apps call its versioned `/api/native/v1` API, so rooms, friends, chat and voice are shared between every device.

<table>
  <tr>
    <td align="center" width="33%"><img src="https://raw.githubusercontent.com/katsodi-app/katsodi-web/main/.github/assets/home.webp" alt="Katsodi on the web" /><br/><sub><b>Web</b></sub></td>
    <td align="center" width="33%"><img src="https://raw.githubusercontent.com/katsodi-app/katsodi-linux/main/.github/assets/linux/music.webp" alt="Katsodi Music on Linux" /><br/><sub><b>Linux</b></sub></td>
    <td align="center" width="33%"><img src="https://raw.githubusercontent.com/katsodi-app/katsodi-desktop/main/.github/assets/windows/search.webp" alt="Katsodi search on Windows" /><br/><sub><b>Windows</b></sub></td>
  </tr>
</table>

| Platform | Repository | Built with | Get it |
| --- | --- | --- | --- |
| Web and server | [katsodi-web](https://github.com/katsodi-app/katsodi-web) | Next.js 16, React 19, TypeScript, Supabase, LiveKit | [katsodi.watch](https://katsodi.watch) |
| Windows | [katsodi-desktop](https://github.com/katsodi-app/katsodi-desktop) | C++20, Qt 6 Quick, LiveKit, WebView2 | [Katsodi-Setup.exe](https://github.com/katsodi-app/katsodi-desktop/releases/latest) |
| Linux | [katsodi-linux](https://github.com/katsodi-app/katsodi-linux) | C++20, Qt 6 Quick, Wayland and X11 | [AppImage](https://github.com/katsodi-app/katsodi-linux/releases/latest) (beta) |
| Android | [katsodi-mobile-android](https://github.com/katsodi-app/katsodi-mobile-android) | Kotlin, Jetpack Compose, LiveKit | [Katsodi.apk](https://github.com/katsodi-app/katsodi-mobile-android/releases/latest) (beta) |
| iOS | — | Swift, SwiftUI | in development |

The Linux and Android apps are in active development, so their downloads are beta tests.

Windows and Linux are one Qt code base: screens, QML and texts are shared, and the differences between systems sit behind platform interfaces. Interface texts for every app come from the website's single dictionary, so a string is translated once.

## How it fits together

```
                 ┌──────────────────────────────┐
   Browser  ───▶ │  katsodi-web (Next.js)       │ ──▶ Supabase: Postgres + RLS, Auth, Storage
                 │  pages · API · /api/native/v1│ ──▶ LiveKit: voice and screen sharing
   Windows  ───▶ │                              │
   Linux    ───▶ │                              │ ──▶ Providers' players: YouTube, VK, Twitch,
   Android  ───▶ └──────────────────────────────┘     Vimeo, SoundCloud, Spotify…
```

- **Authorization lives in the database.** Row-level security decides who sees and changes what; the API and the apps cannot bypass it.
- **Rooms sync by state, not by stream.** The server keeps the room's playback state and the clients follow it with their own players, so nobody relays video.
- **Open source.** Every public repository is MIT-licensed and builds from source; CI runs lint, type checks, unit, database and end-to-end tests with accessibility checks.

## Get involved

- **Use it:** [katsodi.watch](https://katsodi.watch), or the apps from [katsodi.watch/overview](https://katsodi.watch/overview).
- **Talk to us:** [Discord](https://discord.gg/hDpZq49wCU) and [Telegram](https://t.me/katsodi).
- **Report a bug or suggest an idea:** open an issue in the repository of the app it concerns.
- **Contribute:** each repository's README explains how to build and test it. Small, focused pull requests are welcome.

<div align="center">
<br/>
<sub>Watch. Listen. Belong.</sub>
</div>

<!-- Katsodi monorepo: org-profile/, published to katsodi-app/.github as profile/README.md (the organization page) and README.md. Obsidian vault index: [[docs/Home]] -->
