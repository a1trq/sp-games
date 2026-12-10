# SP Game's

**Close everything except your game. Get it all back when you finish.**

SP Game's is a small Windows program. Pick a game, press Play: it closes every other program on your PC, starts the game, and when you quit it opens everything again exactly as it was. It never touches the game itself or its anti-cheat.

[**Download the latest version**](../../releases/latest) · [العربية](README.ar.md)

![Game mode](docs/screenshots/session.png)

## What the free app does

- Finds your games on Steam, Epic Games, GOG, Ubisoft Connect, EA app, Battle.net, Rockstar, Riot and Xbox. Any other game can be added by picking its `.exe`.
- Closes every program and folder window before the game starts, and reopens them afterwards (browsers come back with their tabs).
- A keep list for the programs you want to stay open, with Discord as a one-click option.
- Asks before closing a program with unsaved work.
- A free crosshair in the middle of the screen: 60 ready-made shapes, your own design, and a short code to share it. It is a separate see-through window and never touches the game.
- A safety net: if the program itself is closed or crashes during a session, everything still comes back.
- After each session it checks that everything it closed is running again and tells you if something is not.
- 16 languages: English, العربية, Español, Français, Deutsch, Italiano, Português, Русский, Türkçe, Polski, Bahasa Indonesia, Tiếng Việt, 中文, 日本語, 한국어, हिन्दी.

The full list of 100 features is in [docs/FEATURES.md](docs/FEATURES.md).

![Settings](docs/screenshots/settings.png)

## Paid features

Each feature has its own key, so you only pay for what you want. Everything is put back after the game.

| Feature | What it does |
|---|---|
| **Memory cleaner** | Shrinks the memory of the programs that stay open (Discord, Steam), clears temporary files and GPU shader caches, cleans standby memory. |
| **Pause services** | Pauses Windows Update, search, printing, sync and other programs' background services while you play. |
| **Close taskbar & desktop** | Closes the taskbar, the desktop and Windows extras (Start menu, Search, Widgets). |
| **Guard** | Closes any program that starts by itself while you play. |
| **Everything (Extreme)** | All four together, for less. |

A key is made for one PC and can be moved to a new PC. Prices, a free trial and the keys are in the Telegram bot: [@SPGamesKeys_bot](https://t.me/SPGamesKeys_bot).

## Install

1. Download `SP-Games-1.2.1.zip` from [Releases](../../releases/latest) and unzip it.
2. Double-click `SPGames.exe`. There is nothing to install.
3. Windows may show **"Windows protected your PC"** because the file is new and not signed. Click **More info**, then **Run anyway**.

Needs Windows 10 or 11 (64-bit).

## Privacy

- No account and no tracking.
- The program goes online for two things only. It looks at this page for a newer version (you can switch that off in Settings). And if you have an Extreme key, once a day it asks whether that key was cancelled, sending nothing but a fingerprint (SHA-256) of the key.
- Settings and the log stay on your PC, in `%AppData%\SPGames`.

## Something went wrong?

Open the **Activity** page, press **Save diagnostic report**, and send that file through the Telegram bot. The report leaves out your key and your user name.

## Rights

© 2026 Spandam Security. All rights reserved.
Free to use and share. Not for sale, and not to be re-published under another name. See [LICENSE](LICENSE).
