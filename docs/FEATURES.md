# SP Game's — feature list (v1.0.0)

100 features. Every one is in the code of this release.

## Game library
1. Finds **Steam** games in every library folder
2. Finds **Epic Games** games
3. Finds **GOG** games
4. Finds **Ubisoft Connect** games
5. Finds **EA app** games
6. Finds **Battle.net** games
7. Finds **Rockstar Games Launcher** games
8. Finds **Riot Games** titles (VALORANT, League of Legends)
9. Finds **Xbox / PC Game Pass** games
10. Add any other game by choosing its `.exe`
11. Or drag the `.exe` (or a shortcut) onto the window
12. Real cover art, read from Steam's own cache on your disk
13. Missing Steam covers can be downloaded (optional)
14. Games without a cover get a clean tile with their large icon
15. Search box
16. Filter by platform
17. Sort by recently played, name or most played
18. Favorites, always shown first
19. Hide games you never play (and a "Hidden" filter to bring them back)
20. Rescan button (F5)
21. A game installed through two launchers is shown once
22. Skips things that are not games (redistributables, SDKs, soundtracks)
23. Play time, last played and number of sessions for each game
24. Launch options for games started from their `.exe`
25. Desktop shortcut for a game that starts it straight in game mode
26. Open the game's folder

## Game mode
27. Closes every program except the game, its launcher and your keep list
28. Asks programs to close the normal way first; forces only what is left
29. Unsaved-work protection: if a program refuses to close you choose — wait, close anyway, or leave it open
30. Browsers come back with all their tabs
31. Microsoft Store apps are reopened too
32. Background scripts and tools come back hidden, with the same folder and arguments
33. File Explorer windows close and reopen at the same folders
34. Extreme mode: the taskbar and desktop close too, and come back afterwards
35. Extreme mode: pauses Windows Update, Delivery Optimization, BITS and Search, then starts them again
36. Optional standby-memory cleanup at the start
37. High performance power plan while you play, your own plan afterwards
38. Keeps the PC awake while you play
39. Guard: background programs that start by themselves during the game are closed; anything you open yourself is left alone
40. Anti-cheat safe: never opens, changes or closes the game; Easy Anti-Cheat, BattlEye, Vanguard, FACEIT and others always stay
41. Antivirus, VPN and ping-reducer tools are never closed
42. Mouse, keyboard and headset software stays (switch)
43. Discord is optional: keep it open and start it if needed
44. Companion programs: start with every game and stay open (OBS, Spotify, crosshair tools)
45. Keep list: add from the running programs or browse for a file
46. Keep one script (PowerShell, Python, ...) without keeping every script
47. Preview before closing, with tick boxes; untick a program to keep it from now on
48. Everything comes back by itself when the game closes, after a short wait that survives anti-cheat restarts
49. If the game never starts, everything is restored after a time you choose
50. "Restore everything now" button
51. Global restore hotkey
52. Starting the app again, or `--restore`, restores too
53. Crash safety net: a tiny guardian restores everything if the app is killed mid-session
54. After a power cut or sudden end, the app offers to reopen what was closed
55. Programs that run as administrator are handled by one helper
56. Balanced mode needs no administrator permission at all
57. The app itself shrinks to about 17 MB of memory and 0% CPU while you play
58. A plain-text log of every session

## Interface
59. Modern dark interface with its own window frame
60. Original logo and app icon
61. 16 languages, switched instantly: English, العربية, Español, Français, Deutsch, Italiano, Português, Русский, Türkçe, Polski, Bahasa Indonesia, Tiếng Việt, 简体中文, 日本語, 한국어, हिन्दी
62. Full right-to-left layout for Arabic
63. Community translations: drop an `.ini` file in a `lang` folder next to the program
64. First-run welcome: language and strength of game mode
65. Six accent colors
66. Game details panel with one big PLAY button
67. Live session screen: timer, memory freed, programs closed
68. "Welcome back" summary after each session
69. Activity page with history and totals
70. Live RAM meter
71. Short toast messages
72. Smooth animations on cards, pages, dialogs and switches
73. Keyboard: Ctrl+F search, F5 rescan, Enter play, Esc back
74. Tooltips on every icon button
75. Friendly empty states
76. Remembers window size and position
77. Tray icon with a menu; can hide to the tray while you play
78. Sharp on 4K and mixed-DPI monitors
79. Visible keyboard focus

## Settings and distribution
80. One portable `.exe`, about 0.4 MB, nothing to install
81. Export, import and reset settings
82. Start with Windows (optional)
83. Command line: `--play <game id>`, `--restore`, `--tray`
84. Only one copy runs; a second start talks to the first
85. No telemetry. The only network use is optional: missing covers and the update check
86. Update check through GitHub releases (switches on when `AppInfo.Repo` is set)
87. Builds with one script, using the C# compiler that ships with Windows
88. GitHub Actions workflow that builds and publishes releases
89. Clear rights and license
90. Extreme mode is unlocked with a key made for one PC (the app shows a device code to send to the developer)
91. Keys are signed and checked on the PC itself: no account, no server, nothing sent anywhere
92. Keys can be permanent or time-limited; a key for another PC, a changed key or an expired key is refused
93. Extreme mode also pauses the Windows services a game never needs (printing, diagnostics, notifications, clipboard history, mail and contact sync, maps, phone link) and starts them again afterwards
94. Programs that stay open (the launcher, Discord, your keep list) hand back the memory they are not using, 20 seconds after the game starts and every 10 minutes; they keep running
95. Clear cache: one click removes temporary files and the DirectX/NVIDIA/AMD/Intel shader caches (and, if you ask, the thumbnail cache and the Recycle Bin); a file in use is skipped. It never touches event logs, Prefetch, your files or your settings
96. Optional: clear those caches automatically before every game starts
97. After every session the program checks that each program and service it closed is running again, writes the answer to the log and tells you if something did not come back
98. A free crosshair in the middle of the screen: 60 ready-made shapes and 11 kinds you can tune (colour, length, thickness, gap, outline, centre dot, opacity, position)
99. A short code to share your crosshair with friends and use theirs
100. A see-through window that never touches the game and lets every click through; shown only while playing or always, Ctrl+Shift+X hides it

## Tested / not yet tested

Tested on Windows 11 with real runs: Steam detection (38 games) and covers, a real launch through Steam, close and reopen, Store app reopen, hidden background tool reopen, File Explorer windows, Extreme mode (taskbar and desktop closed and restored, services paused and restored), unsaved-work protection (both answers), crash safety net, restore from a second copy, single-script keep rule, Extreme mode keys (valid, other PC, changed, expired), memory and CPU of the app while playing, English and Arabic interface.

Written but not yet tried on a real install: Epic, GOG, Ubisoft, Battle.net, Rockstar, Riot and Xbox detection (none were installed on the test PC), the administrator prompt on PCs with UAC on, the restore hotkey, tray hide, drag and drop, shortcut creation, cover download, settings export/import, and the GitHub Actions workflow. Please report what you find.
