# Kinetik Stats: taskbar system monitor, FPS counter and game overlay for Windows

![Kinetik Stats: the taskbar bar, game overlay, desktop widget and Settings window](screenshots/social-preview.png)

[![Latest release](https://img.shields.io/github/v/release/WastedDesigner/Kinetik?label=download)](../../releases/latest)
[![Downloads](https://img.shields.io/github/downloads/WastedDesigner/Kinetik/total)](../../releases)
![License: freeware](https://img.shields.io/badge/license-freeware-lightgrey)
![Windows 10 and 11](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4)

**Kinetik Stats** is a free, open-source system monitor for the Windows 11 and Windows 10 taskbar, with a game overlay and an FPS counter. It shows live **CPU and GPU temperature, usage, clock speed and power draw**, **RAM**, **network upload and download speed**, **ping**, **disk activity**, and **Bluetooth headphone and controller battery levels**, right next to the system tray.

Kinetik Stats is one of the **Kinetik** apps, alongside Kinetik Hub, Calendar, Clock, Dock, Feeds, Focus, Notes and Weather. Up to v3.2 it was called just Kinetik. Updating moves everything to the new name by itself: the exe becomes `KinetikStats.exe`, settings move to `HKCU\Software\KinetikStats`, and run at startup, profiles, screen time, the timeline and the `Documents\Kinetik Stats` folder come along. The first time it runs as administrator it also replaces the old `Kinetik` startup task.

For gaming, its always-on-top **FPS overlay** shows the frame rate with **1% lows**, a **frame-time graph**, **render latency** and the **base frame rate before DLSS or FSR frame generation**, for DirectX, Vulkan and OpenGL games, without hooking into them. There's also a desktop widget with live graphs, notifications when your PC runs hot, and benchmark recording to CSV.

Every stat can be switched on or off, reordered, restyled and grouped with dividers. It's a small portable app with no installer.

> **About this project:** I originally made this for my own personal use and decided to share it in case anyone else finds it useful. If you run into a bug or have an idea for a feature, please [open an issue](../../issues). I'll do my best to look into it and implement what I can.

![Kinetik Stats on the taskbar, one-line layout with dividers](screenshots/v6.1/bar.png)

**Latest version: v6.1.0.** [Download it from Releases](../../releases/latest).

### New in 6.1

Kinetik Stats 6.1 is the main application again: the executable is `KinetikStats.exe`, with the main settings, themes, profiles, media bridge and update packages. The big change since 6.0 is the **desktop widget**, now built from the dashboard's look:

- **Three new layouts:** Compact Stack, Mini Dashboard and Two-column Monitor, with condensed headings, big CPU and GPU usage blocks, outlined modules and segmented meters. Original dashboard, Swiss grid and Classic are still there, and your saved look is untouched until you pick one. Choose under **Settings → Widget → Look → Layout**, or right-click the widget.
- **Auto columns:** the widget adds columns as it reaches a height target (fit the screen, or your own) and keeps itself on the monitor.
- **Text size:** a separate 75–160% control for labels, values and headings, independent of Widget scale.
- **Big readings:** memory, network, storage, uptime, FPS and more use large condensed numbers, with units and totals kept small.
- **Now playing:** 64 px artwork, a bold title that wraps in full, and the artist underneath.
- **Borders and separators:** switch module outlines and your own dividers on or off; hidden separators keep their place.
- **Dashboard:** uses the same hardware icons, in each stat's colour, as the widget and taskbar.

### New in 6.0

- **A new look across the whole app:** the Signal and Runner themes, with the K logo on a brand-colour tile, condensed type and outlined modules, in the control centre, the dashboard, the widget, the overlay, menus and popups. Your earlier themes are still there, and the new look scales with the window.
- **Dashboard:** the overview scales to fit the window, and the Screen time, Crashes and Sensor status cards open full views inside it.
- **Settings:** search every setting with Ctrl+F, a first-run tour, and a live preview of the game overlay on its page.
- **Widget:** a two-column layout for more stats on screen, a Classic look, and a switch to list only the stats that are on.
- **Overlay:** pick the text colour (match theme, white with a drop shadow, or your own) and an optional dark outline, so it never blends into the game.
- **Tray:** the animated fan is back as a tray icon style.

Version 6.1 uses the main `KinetikStats.exe` identity, `HKCU\Software\KinetikStats` settings and `Documents\Kinetik Stats` data folder.

![The control centre in the Signal dark theme](screenshots/v6.1/settings-Signal-dark-Overview.png)
![The dashboard in the Signal dark theme](screenshots/v6.1/dashboard.png)

![Kinetik Stats at a glance: the dashboard, taskbar bar and game overlay, with the main features](screenshots/v6.1/overview.png)

## Contents

- [Features](#features)
- [Desktop widget](#desktop-widget)
- [Game overlay](#game-overlay)
- [Dashboard](#dashboard)
- [Now playing](#now-playing)
- [Screen time](#screen-time)
- [Timeline and Crashes](#timeline-and-crashes)
- [Themes](#themes)
- [Notifications](#notifications)
- [Download and use](#download-and-use)
- [Settings guide](#settings-guide)
- [Tips and shortcuts](#tips-and-shortcuts)
- [CPU temperature](#cpu-temperature)
- [Requirements](#requirements)
- [Known limitations](#known-limitations)
- [Version history](#version-history)
- [Building from source](#building-from-source)
- [Feedback](#feedback)
- [License](#license)

## Features

### Stats

Each one can be turned on or off. There are 44 in total.

| Category | What it shows |
|---|---|
| Network | Upload speed, download speed, total speed (upload + download), the app using the most network\*, ping to any website or IP address, Wi-Fi signal strength, VPN status, public IP address |
| CPU | Usage, per-core usage bars, clock speed (GHz), temperature\*, package power\* |
| Memory | RAM usage %, RAM used / total (GB), committed memory % (includes the page file), RAM temperature\* |
| GPU (NVIDIA, AMD, Intel) | Usage, temperature, hot spot temperature, memory temperature, clock speed (MHz), fan speed (% or RPM), VRAM used / total (GB), VRAM usage %, power draw. If you have more than one GPU, you can choose which one to show |
| Gaming\* | FPS of the game or app in front (DirectX, OpenGL and Vulkan), base FPS before DLSS / FSR frame generation, 1% and 0.1% lows, frame time with a graph, render latency |
| Storage | Disk activity %, read speed, write speed, free space on any drive, drive temperature\* |
| System | Running processes, uptime, time, date |
| Batteries | Laptop battery % (with a + while charging), laptop battery time left, and Bluetooth headphones, mice, keyboards and controllers (each with an icon for its device type) |

\* These need the app to run as administrator ([see below](#cpu-temperature)). CPU power also works without admin on most PCs. Base FPS and render latency come from NVIDIA Reflex, which every DLSS frame generation game has.

### Customisation

The same bar can look very different. Here it is in the compact two-line layout:

![Two-line layout](screenshots/v5.0/bar-two-line.png)

And with text labels instead of icons and dot-style dividers:

![Text labels and dot dividers](screenshots/v3.2/bar-text-labels.png)


- **Arrange page:** drag rows to set the left-to-right order. Rows follow the mouse, the others slide out of the way, and the page scrolls by itself when you drag near the edge. You can also use the ▲ / ▼ buttons, or select a row and press **Alt+↑ / Alt+↓**.
- **Icon picker:** click any stat's icon to choose one of 37 preset icons, **No icon**, or a short **Text label** such as `CPU`, `GPU` or `RAM`.
- **Per-stat colours:** in the same picker, give any stat or divider its own colour from 15 swatches or any custom colour.
- **Dividers:** add as many as you like to split stats into groups. Choose from four styles (line, dotted line, dot or blank space) and adjust their height.
- **Spacing:** sliders for the gap between stats, the gap between icon and value, edge padding, icon size, and line spacing in the two-line layout.
- **Layout:** one line, or a compact two-line layout that stacks stats in pairs.
- **Text:** any installed font and size. Monospace fonts keep numbers from jumping around.
- **Colours:** set colours for each group of icons, the value text, secondary text, the warning colour and the background. Or let the text match your light or dark taskbar automatically.
- **Background:** a rounded, see-through "pill" behind the stats, with adjustable colour, opacity and corner roundness.
- **Warning limits:** choose when values turn to the warning colour (CPU / RAM / GPU usage, CPU / GPU temperature, low battery, high ping, low disk space).
- **Live preview** at the top of the Settings window shows every change as you make it.

## Desktop widget

<img src="screenshots/v6.1/widget.png" alt="The desktop widget" align="right" width="300">

Alongside the taskbar bar, Kinetik Stats can show a floating panel on your desktop, similar to LibreHardwareMonitor's gadget but more polished. Turn it on from the bar's right-click menu (**Desktop widget**) or in **Settings → Widget**.

- **Grouped and labelled:** stats sit under headings (Processor, Graphics, Memory, Network, Storage, System, Battery), with your CPU and GPU model names next to them
- **Bars and graphs:** each stat can have a coloured usage bar and a scrolling history graph. CPU cores get a per-thread bar chart.
- **Six layouts:** Compact Stack, Mini Dashboard, Two-column Monitor, Original dashboard, Swiss grid or Classic, each with Bars, Graphs, Bars and graphs or Minimal
- **Columns and text size:** one, two or automatic columns that follow a height target, and a 75–160% text size independent of Widget scale
- **Your look:** dark, light or match-Windows theme, any background colour and opacity, size, width, corner roundness, shadow and an optional title
- **Placement:** on the desktop behind your windows, as a normal window, or always on top
- **Moving it:** drag it anywhere. It snaps to screen edges and remembers its position. Lock it in place, or make it click-through so clicks pass to whatever is underneath.
- **Its own contents:** choose which stats to show and drag them into any order, with optional dividers. Icons, colours and warning limits are shared with the bar.
- **Graph history:** 30 seconds, 1, 2 or 5 minutes
- **Right-click the widget** for Widget settings, Lock position and Hide widget

The widget costs nothing while it's switched off. Stats are only measured when the bar or the widget shows them.

<br clear="right">

![Three widget layouts side by side: Compact Stack, Mini Dashboard and Two-column](screenshots/v6.1/widget-layouts.png)

The layouts, side by side: Mini Dashboard and Two-column Monitor, and Now playing.

<p><img src="screenshots/v6.1/widget-mini-dashboard.png" alt="Mini Dashboard layout" height="420"> <img src="screenshots/v6.1/widget-two-columns.png" alt="Two-column Monitor layout" height="420"> <img src="screenshots/v6.1/widget-now-playing.png" alt="Now playing in the widget" height="200"></p>

Everything about the widget is set on the **Widget** page in Settings:

![The Widget page in Settings](screenshots/v6.1/settings-Signal-dark-Widget.png)

### Quality of life

- Matches a light or dark taskbar automatically
- Hides itself in fullscreen games, videos and presentations
- Left-click opens Task Manager
- Tray icon: click it for Settings, right-click it for the menu (even while the bar is hidden), hover for a CPU / RAM / GPU summary
- **Hover graphs:** hover over any stat on the bar for its last minute as a graph, its minimum, average and maximum, and the processes using the most CPU, memory, GPU, disk or network
- **Every monitor:** optionally put the bar on each monitor's taskbar
- **Profiles:** save setups such as Gaming and Work and switch between them from the right-click menu, or back up every setting to a file
- **Updates install themselves:** **Settings → About → Check for updates** downloads the new version, checks it against the checksum in the release notes, and restarts Kinetik Stats
- Optional run at startup. When it's running as admin, it's set up as an elevated scheduled task that runs a protected copy in `C:\Program Files\KinetikStats`, so there's no UAC prompt at login.
- Update interval from 0.5 to 5 seconds
- Shift the bar left if it overlaps other taskbar icons
- **About** tab with the version number, a **Check for updates** button and the copyright

### Light on resources

- About 15 MB of memory in use. v1.0 used about 100 MB.
- Only redraws when something on the bar has actually changed
- Sensors, performance counters, the Bluetooth battery scan and ping only run while their stats are switched on. The LibreHardwareMonitor sensor library only loads when a stat needs it, and unloads after a minute when nothing does.
- Hands unused memory back to Windows after startup and after closing Settings

## Game overlay

A slim strip that stays on top of your game so you can watch your stats while you play.

![The game overlay with text labels](screenshots/v6.1/overlay.png)

The same overlay with icons instead of text labels:

![The game overlay with icons](screenshots/v3.2/overlay-icons.png)

Turn it on from the bar's right-click menu (**Game overlay**), in **Settings → Overlay**, or with **Ctrl+Shift+F10**, which also works from inside a game.

- **FPS counter:** shows the frame rate of whichever app is in front. It counts the frames Windows' graphics system reports, the same way PresentMon does, so it works with DirectX 9–12, OpenGL and Vulkan games without hooking into them. It needs Kinetik Stats to run as administrator.
- **Its own contents:** choose which stats to show and drag them into any order, with optional dividers. The FPS counter can also go on the bar or the widget.
- **Your look:** text labels (`CPU`, `GPU`, `FPS`…) or icons, size, and background opacity. Text has a soft shadow so it stays readable over bright scenes.
- **Moving it:** drag it anywhere. It snaps to the screen's edges and top centre. **Lock position** makes it click-through, so your clicks go to the game. Unlock it from the bar's right-click menu.
- **Works in:** borderless and windowed games. Exclusive fullscreen owns the whole display, so no overlay can draw over it. Switch the game to borderless (often called "fullscreen windowed") to see it.
- **Frame generation aware:** **FPS** counts what reaches your screen, and **Base FPS** the frames the game renders itself, so you can see what DLSS or FSR frame generation adds. Base FPS and **render latency** work in games with NVIDIA Reflex.
- **Stutter you can see:** **1% and 0.1% lows** over the last 10 seconds, and a **frame-time graph** of the last 3 seconds where spikes are stutters.
- **Shows itself in games:** with **Show automatically in games** on, it appears while a fullscreen or borderless game is in front and hides when you leave. With several monitors it **moves to the game's monitor**, and it **closes with the game**.
- **Session summaries:** when a game closes, a notification shows how long you played, the average FPS, the 1% low and the peak GPU temperature. Each session is saved to `Documents\Kinetik Stats\Sessions.csv`.
- **Benchmarks:** **Ctrl+Shift+F11** records every stat, each update, to a CSV file in `Documents\Kinetik Stats\Benchmarks`, for comparing settings or drivers.

Everything about the overlay is set on the **Overlay** page in Settings:

![The Overlay page in Settings](screenshots/v6.1/settings-Signal-dark-Overlay.png)

## Dashboard

A full-screen view of everything Kinetik Stats measures, as a window or a web page. Both are off by default, and the extra readings are only measured while the window is open or a browser is showing the page.

- **Dashboard window:** cards for CPU, GPU, memory, network, disk, temperatures, power, game FPS, CPU cores and system, each with the current reading, average, peak and a graph of the last 1–10 minutes. Open it from the right-click menu, **Ctrl+Shift+F9** or `KinetikStats.exe --dashboard`. The grid fits the window and scales its text, gauges and graphs to match.
- **Web dashboard:** a phone-first page for watching your stats while you game, in a browser on this PC or, if you allow it, other devices on your network. It shows every stat as a tile, in pages you build on the device itself (Game, Network and All to start): tap the pencil to add, remove and reorder tiles, set columns per page, rename or add pages, and swipe between them. Settings has the theme, graph span, text size, row height, graphs on/off, keep screen on (needs HTTPS in most browsers) and full screen. Layout is saved per device, so the Layout editor only affects the window. Every request needs the secret key in the link shown in Settings, and **New link** replaces it. Profiles and backups leave the key out.
- **Layout editor:** **Settings → Dashboard → Layout** reorders cards and their stats and switches them on or off. All 44 stats are available.
- **Themes:** Modern, plus Terminal, Amber terminal and Yellow terminal looks.

<img src="screenshots/v5.0/web-dashboard.png" alt="The web dashboard on a phone, in the Yellow terminal theme" width="300">

## Now playing

Shows what's playing in Spotify, browsers and media players, with its cover art, read from Windows' media controls. By default it sits on its own in the taskbar's left corner, and it can also join the bar, the widget and the game overlay.

- Click to play or pause, middle-click for the next track, and scroll to change track
- Hover for a card with the cover, artist, album, progress and playback buttons
- Long titles scroll instead of being cut short

## Screen time

How long you used each app, day by day, and what each one asked of your PC. Open it from **Settings → Screen time**.

- **Today, yesterday, the last 7 or 30 days, or any earlier day:** total screen time, first and last use, the most used app, the busiest hour (or day), unlocks and how many apps you used
- **Hour by hour** for a day, or **day by day** for a range, as a bar chart. Hover a bar for its time.
- **Apps:** each app with its icon and how long it was in front, plus the processor time, average memory and disk reads and writes it used, in front or in the background. Sort by any of them.
- **How it counts:** Kinetik Stats notes the app in front every 5 seconds. After 5 minutes without keyboard or mouse input it stops counting, unless a video or game fills the screen, and it doesn't count while the PC is locked. Processor, memory and disk use are added up for every app once a minute.
- **What's kept:** app names and their exe paths only, never window titles or what's on screen. One small file a day in `%LocalAppData%\KinetikStats\ScreenTime`, deleted after 400 days. Switch it off or clear it on the same page.

## Timeline and Crashes

Two pages in Settings that help answer "what changed?" and "why did that crash?". Everything stays on your PC.

- **Timeline:** what was installed, updated, removed or switched on, day by day: apps, Windows updates, graphics, audio and network drivers, apps that start with Windows, BIOS, memory, drives, the power plan, Game Mode, hardware-accelerated GPU scheduling and Memory integrity. A **This PC now** card sums up the current Windows version, graphics driver, BIOS, memory and power plan, with when each last changed. Filter by kind or search.
  - Windows updates and Windows Installer apps come from Windows' own logs, with their exact time. Everything else is noticed by comparing a small snapshot of the PC (in `%LocalAppData%\KinetikStats\Timeline.json`) when Kinetik Stats starts and every 3 hours, so its time is approximate (shown with a `~`). Turn it off with **Notice changes** on the same page.
- **Crashes:** app crashes, apps that stopped responding, graphics driver resets, blue screens, sudden shutdowns and hardware (WHEA) errors from the last 60 days, read from Windows' event logs. Click one for what it means in plain words, what to try, and what changed on the PC in the 3 days before. A crash inside a graphics driver or an overlay (Steam, Discord, RivaTuner, OBS) says so. Neither page needs admin rights.

## Themes

**Settings → Theme** sets how Kinetik Stats' own windows, menus and hover cards look: **Match Windows**, Graphite, OLED black, Midnight, Nord, Mocha, Forest, Light or Paper, with a Sky, Violet, Mint, Amber, Rose or Coral accent, or your Windows accent colour. The title bar follows the theme too.

The theme is shared by every Kinetik app (the Hub, Calendar, Clock, Dock, Feeds, Focus, Notes and Weather), so picking it once changes them all. Each app's right-click menu also has **App theme**.

![The Theme page in Settings](screenshots/v6.1/settings-Signal-dark-Theme.png) Widgets keep their own themes, which now include **OLED black** and **Mocha**, plus **Match app theme**, which follows the app theme and accent colour.

## Notifications

Kinetik Stats can tell you when something needs attention, using Windows' own notifications (so Focus assist and Do not disturb apply). Pick them in **Settings → General → Notifications**:

- the CPU or GPU staying above its warning temperature for 30 seconds
- a Bluetooth device's battery, or the laptop's, dropping below its warning level
- the free-space drive running low
- ping staying high or timing out (off by default)

## Download and use

1. Download `KinetikStats.zip` from the [Releases](../../releases/latest) page and extract it to a folder of your choice. It contains `KinetikStats.exe`. Kinetik Stats needs the free [.NET 10 Desktop Runtime (x64)](https://dotnet.microsoft.com/download/dotnet/10.0) from Microsoft; Windows offers to get it the first time if it's missing.
2. Run `KinetikStats.exe`. The bar appears on your taskbar next to the tray icons.
3. **Right-click** the bar and choose **Settings…** to customise it, or **Arrange stats…** to go straight to the order and icons.

It's portable, with no installer: one exe, with the LibreHardwareMonitor library that reads CPU temperature and AMD / Intel GPUs built in. (If you turn on Run at startup as administrator, Kinetik Stats copies itself to `C:\Program Files\KinetikStats`, so the elevated startup task runs a copy only admins can change.) Settings are saved in the registry at `HKCU\Software\KinetikStats`.

**Updating:** from v3.0.0 on, use **Settings → About → Check for updates**, which installs the new version for you. Or right-click the bar, choose **Exit**, extract the new zip over your old folder (replacing `KinetikStats.exe`) and run it again. Your settings carry over; **Profiles → Restore** also imports a `.kinetik` export. The `lib` folder earlier versions needed can be deleted.

Windows SmartScreen may warn you because the exe isn't code-signed. Click **More info → Run anyway**.

## Settings guide

| Page | What's on it |
|---|---|
| **Stats** | Switch each stat on or off, grouped by Network, Processor, Memory, Graphics, Storage, System and Batteries. Also: the ping address, which GPU to show, which drive to measure free space on, and whether to show Bluetooth device names. |
| **Arrange** | The order of everything on the bar. Drag rows, click an icon to change it or its colour, **+ Add divider**, remove dividers with ✕, and **Reset order**. Turn off **Show switched-off stats** to list only what's on your taskbar. |
| **Appearance** | Font and size, one or two lines, spacing sliders (with **Reset spacing**), divider style and height, hover graphs, animated icons and their frame rate, and the background pill's opacity and corner roundness. |
| **Colours** | Match the taskbar theme, text and warning colours, a colour for each icon group, and the background colour. |
| **Overlay** | Turn the game overlay on, show it automatically in games, move it to the game's monitor, close it with the game, the Ctrl+Shift+F10 hotkey, lock (click-through), position, session summaries, benchmark recording (Ctrl+Shift+F11), text labels or icons, size, background opacity, and its own **Contents** list. |
| **Dashboard** | Turn the dashboard window and web dashboard on, share the web dashboard on your network, **New link**, theme, graph length, and the **Layout** editor for cards and their stats. |
| **Widget** | Turn the desktop widget on, and set its placement, lock, click-through and snapping, style, theme, colours, size, width, roundness, shadow, animated icons, title, headings and graph history. Its **Contents** list works like the Arrange page. |
| **Screen time** | Screen time for a day or a range, hour-by-hour or day-by-day chart, apps by screen time, processor, memory or disk, **Keep screen time** and **Clear history**. |
| **Timeline** | What changed on this PC, day by day, a **This PC now** summary, filters, search, **Check now**, and **Notice changes**. |
| **Crashes** | Crashes, freezes, driver resets, blue screens, sudden shutdowns and hardware errors from the last 60 days, each explained, plus a link to Windows' Reliability Monitor. |
| **Theme** | The theme and accent colour of every Kinetik app's windows and menus. |
| **General** | Update interval, shift left, left-click action, hide in fullscreen, show on all taskbars, tray icon (spinning, with a choice of backgrounds), taskbar button, desktop shortcut, warning limits, notifications, profiles and backup, run at startup, restart as administrator, and restore default settings. |
| **About** | Version number, **Check for updates** (installs a newer version for you), **Include test versions**, and copyright. |

### Screenshots

<table>
<tr><td width="50%" valign="top"><img src="screenshots/v6.1/settings-Signal-dark-Stats.png" alt="Stats page"><br><sub><b>Stats</b></sub></td><td width="50%" valign="top"><img src="screenshots/v6.1/settings-Signal-dark-Arrange.png" alt="Arrange page"><br><sub><b>Arrange</b></sub></td></tr>
<tr><td width="50%" valign="top"><img src="screenshots/v6.1/settings-Signal-dark-Appearance.png" alt="Appearance page"><br><sub><b>Appearance</b></sub></td><td width="50%" valign="top"><img src="screenshots/v6.1/settings-Signal-dark-Colours.png" alt="Colours page"><br><sub><b>Colours</b></sub></td></tr>
<tr><td width="50%" valign="top"><img src="screenshots/v6.1/settings-Signal-dark-Widget.png" alt="Widget page"><br><sub><b>Widget</b></sub></td><td width="50%" valign="top"><img src="screenshots/v6.1/settings-Signal-dark-Overlay.png" alt="Overlay page"><br><sub><b>Overlay</b></sub></td></tr>
<tr><td width="50%" valign="top"><img src="screenshots/v6.1/settings-Signal-dark-Dashboard.png" alt="Dashboard page"><br><sub><b>Dashboard</b></sub></td><td width="50%" valign="top"><img src="screenshots/v6.1/settings-Signal-dark-General.png" alt="General page"><br><sub><b>General</b></sub></td></tr>
<tr><td width="50%" valign="top"><img src="screenshots/v6.1/settings-Signal-dark-Theme.png" alt="Theme page"><br><sub><b>Theme</b></sub></td><td width="50%" valign="top"><img src="screenshots/v6.1/settings-Signal-dark-About.png" alt="About page"><br><sub><b>About</b></sub></td></tr>
</table>

## Tips and shortcuts

- **Tray icon:** click for Settings, right-click for the same menu as the bar. If it's hidden under the **^** arrow, drag it onto the taskbar.
- **Right-click menu:** Settings…, Arrange stats…, Desktop widget, Unlock desktop widget (when it's locked), Game overlay, Unlock game overlay (when it's locked), Record benchmark, Profiles, Refresh batteries now, Restart as administrator, Exit
- **Widget:** drag to move it, and right-click it for Widget settings, Lock position and Hide widget. If it's locked and click-through, unlock it from the bar's right-click menu.
- **Game overlay:** **Ctrl+Shift+F10** shows or hides it, even in a game. Right-click it (while unlocked) for Overlay settings, Lock position and Hide overlay.
- **Benchmarks:** **Ctrl+Shift+F11** starts and stops recording, even in a game
- **Arrange page keys:** ↑ / ↓ select a row, **Alt+↑ / Alt+↓** (or Ctrl) move it, **Space** switches it on or off, **Delete** removes a divider
- **Sliders:** click one first, then use the mouse wheel or ← / → keys for fine adjustments
- **Text labels instead of icons:** open the icon picker and choose **Text** for a compact, icon-free look
- **Grouping:** add dividers, then pick a divider style on the Appearance page. **Blank space** gives gaps without lines.
- **Command line:** `KinetikStats.exe --settings Arrange` opens Settings on a specific page (Stats, Arrange, Appearance, Colours, Widget, Overlay, Dashboard, Screen time, Timeline, Crashes, Theme, General or About; put "Screen time" in quotes)

## CPU temperature

Windows doesn't provide CPU temperatures to normal apps, so Kinetik Stats reads them through [LibreHardwareMonitor](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor)'s library, which is built into the exe. This requires:

- **Administrator rights:** right-click the bar and choose **Restart as administrator**. To have it start elevated automatically, turn on **Run at startup** while it's running as admin.
- **The PawnIO driver:** it's installed along with the LibreHardwareMonitor app, or you can get it from [pawnio.eu](https://pawnio.eu). If it's missing, **Settings → General** says so and has a **Get PawnIO** button. Restart Kinetik Stats after installing it.

Without these, Kinetik Stats falls back to what Windows provides itself:

- **CPU power** comes from Windows' built-in power meter, which works without admin rights or a driver on most PCs.
- **CPU temperature** comes from the ACPI thermal zone on PCs that report a believable one, which most laptops do. It's approximate, and the bar's tooltip says so. Desktops usually report a fixed dummy value, which is ignored.

Hover over the bar to see what's missing if the temperature shows `--°C`.

The **FPS counter**, its lows, frame times and latency, game detection, the top network app, and drive and RAM temperatures also need administrator rights. The gaming stats come from Windows' graphics event tracing, the same data PresentMon uses.

While Base FPS or render latency is shown, games with NVIDIA Reflex measure their own latency a few times a second, as they do with NVIDIA FrameView.

## Requirements

- Windows 10 / 11 (64-bit)
- The [.NET 10 Desktop Runtime (x64)](https://dotnet.microsoft.com/download/dotnet/10.0)
- An up-to-date graphics driver for GPU stats. NVIDIA cards are read through the driver's `nvml.dll`, and AMD / Intel cards through LibreHardwareMonitor. Neither needs admin rights.

### Choosing a GPU

On PCs with more than one GPU (for example, a desktop card plus the processor's built-in graphics), go to **Settings → Stats → Graphics card**. **Auto** picks the NVIDIA card if there is one, and otherwise the card with the most video memory.

## Known limitations

- Some stats aren't available on every GPU. Integrated graphics often don't report temperature, power, clock or fan speed.
- GPU fan speed shows 0% when the card's fans have stopped at idle, which many cards do.
- Batteries of devices on proprietary USB dongles (Razer HyperSpeed, Logitech Lightspeed, SteelSeries, etc.) are only visible to their vendor apps, so they aren't shown. The same devices connected over Bluetooth do work.
- The widget's "On the desktop" placement keeps it behind your windows, but Windows' Show desktop (Win+D) may hide it. If it does, choose **Always on top** instead.
- The game overlay can't appear over games in exclusive fullscreen. Use borderless or windowed mode.
- The FPS counter measures the app in front, so it shows `--` on the desktop or in apps that aren't drawing new frames. Browsers draw in a separate process, so they show `--` too.
- Base FPS and render latency need a game with NVIDIA Reflex. Other games show `--` for them.
- Showing the overlay automatically, session summaries and moving to the game's monitor recognise games that fill their screen (fullscreen or borderless), not windowed ones.
- The public IP stat asks api.ipify.org for your address every 5 minutes while it's shown. It's off unless you switch it on.
- Ping uses ICMP, which some networks and servers block. If it always shows the warning colour, try another address such as `8.8.8.8`.

## Version history

### v6.1.0

- The main release: `KinetikStats.exe`, with the main settings, theme, profile, media-bridge and update-package identities.
- Widget: Compact Stack, Mini Dashboard and Two-column Monitor layouts, Auto columns, an independent text size, large condensed readings, separate switches for module borders and separators, and a Now playing row with large artwork and wrapped titles.
- Dashboard: hardware icons in each stat's colour, darker on light themes.

### v6.0.0

- The Signal and Runner presentation across the control centre, dashboard, widget, overlay, menus and popups, with a Classic widget look.
- Dashboard overview that scales to fit the window; full Screen time, Crashes and Sensor status views inside it.
- Settings search (Ctrl+F), first-run tour, live overlay preview, text that scales with the window, keyboard focus outlines and clearer empty states.
- Two-column widget, "show switched-off stats" on the Arrange, Widget and Overlay pages, overlay text colour and outline.
- Animated fan tray icon, snappier window resizing and lower memory use.
- Uses its own settings, profiles and data folders; nothing is migrated from Kinetik 5. Updates now come from this repository's releases.

### v5.0.0

- **Now on .NET 8:** Kinetik Stats is one exe with the sensor library built in, so the `lib` folder is gone. It needs the free [.NET 10 Desktop Runtime (x64)](https://dotnet.microsoft.com/download/dotnet/10.0), which Windows offers to get if it's missing. Settings, startup entries and data carry over.
- **New web dashboard:** a phone-first page for watching your stats while you game ([see above](#dashboard)). Every stat is a tile, in pages you build on the device itself (Game, Network and All to start): add, remove and reorder tiles, set columns per page, rename or add pages and swipe between them. The page has its own theme, graph span, text size, keep-screen-on and full-screen settings, and its layout is saved per device.
- **Smoother Now playing:** a scrolling title moves at 60 fps, whatever the animation rate.

### v4.1.0

- **Rounded menus:** right-click menus match the window's rounded corners, with a little more room around each item and a soft accent-tinted highlight under the mouse.

### v4.0.2

- **Fixed: AMD and Intel GPUs could go missing** when running as administrator if another sensor failed to start. The graphics card is now read even then.

### v4.0.1

- **QR code** for the web dashboard link, next to **Copy link** in Settings → Dashboard.

### v4.0.0: Kinetik Stats

- **New name:** Kinetik is now the name of the suite, and this app is **Kinetik Stats**: `KinetikStats.exe`, settings in `HKCU\Software\KinetikStats`, a `KinetikStats` startup task and `C:\Program Files\KinetikStats`. Updating carries everything over by itself; the old startup task is replaced the first time it runs as administrator.
- **Redesigned Settings:** grouped sidebar, page titles, settings that join into cards, and themed drop-downs, buttons and text boxes.
- **Themes** for the windows of every Kinetik app ([see above](#themes)), and new **OLED black**, **Mocha** and **Match app theme** widget themes.
- **Screen time:** daily screen time per app with processor, memory and disk use ([see above](#screen-time)).
- **Timeline** of what changed on the PC, and **Crashes** explained in plain words ([see above](#timeline-and-crashes)).
- **Restart as administrator** always closes the old copy, and a new **Graphite glass** app icon (the tray icon is unchanged).

### v3.1.3

- Fixed Settings reopening as soon as you closed it while Kinetik Stats' taskbar button was on.

### v3.1.2

- **Desktop widget:** dividers are now crisp and visible on every theme, a new **Divider thickness** setting (1–8 px), more options in the widget's right-click menu, and right-click menus close when you click elsewhere.
- **Safer updates:** the updater stages and checks the new files before swapping them in, and rolls back if anything fails.
- **Safer settings:** out-of-range values are backed up and corrected at startup, and settings that can't be read are never saved over.
- Default widget background opacity is now 95%.

### v3.1.0: dashboard and Now playing

- **Dashboard** as a window and a web page, with a layout editor and four themes ([see above](#dashboard)).
- **Now playing** on the taskbar, with cover art and playback controls ([see above](#now-playing)).
- **Settings backup** saved next to the exe, offered for restore on a fresh Windows install. Any installed font for the widget.
- **Companion apps** (such as a USB sensor-panel driver) can read Kinetik Stats' stats through shared memory that only your Windows account can open.
- **Faster:** bar frames take about 40% less time and full widget repaints about 45% less. Animations pause while the screen is off, the PC is locked or the widget is covered.
- **Fixed:** a window leak in the Profiles menu, a notification timer leak, and a crash when launching normally while an elevated copy was running.

### v3.0.0: gaming update

- **Game overlay:** base FPS before frame generation, 1% and 0.1% lows, a frame-time graph and render latency. It can show itself in games, move to the game's monitor and close with the game.
- **Session summaries** when a game closes, and **benchmark recording** to CSV with Ctrl+Shift+F11.
- **Notifications** for a hot CPU or GPU, low batteries, a full drive and high ping.
- **Hover graphs** on the bar with the top processes, and the bar on **every monitor's taskbar**.
- **14 new stats:** GPU hot spot and memory temperature, drive and RAM temperature, top network app, VPN status, public IP, time and date, plus the gaming stats above.
- **Profiles**, **backup and restore**, and **updates that install themselves** after checking the download's checksum.

### v2.0.4: zip download

- The download is now `Kinetik.zip`, with `Kinetik.exe` and a `lib` folder. The LibreHardwareMonitor DLLs are no longer packed inside the exe, a pattern antivirus software is wary of.
- Each DLL in `lib` is checked against the version Kinetik Stats was built with before it loads.

### v2.0.3: game overlay and FPS counter

- **New game overlay:** a slim, always-on-top strip of stats for gaming, with its own contents, text labels or icons, click-through lock, and a **Ctrl+Shift+F10** hotkey.
- **New FPS counter** for DirectX, OpenGL and Vulkan games, on the overlay, the bar or the widget (needs admin).
- **Fixed CPU power and temperature missing on some laptops:** they now fall back to Windows' own power meter and ACPI thermal zones, and Settings says when the PawnIO driver is missing.

### v2.0.2

- Fixed the widget's Background colour setting being cut off in Settings.

### v2.0.1: security fixes and update check

- Elevated startup now runs a protected copy in `C:\Program Files\Kinetik`, so other programs can't swap the exe to gain admin rights. Run Kinetik Stats once as administrator after updating to move an existing startup entry over.
- Native DLLs and helper programs load only from System32, and startup tasks are registered through the Task Scheduler API rather than a temporary file.
- New **Check for updates** button in Settings → About.

### v2.0.0: Kinetik Stats

- **New name: PC Stats Bar is now Kinetik Stats**, with a new logo. Your settings are carried over automatically the first time Kinetik Stats runs. If you had **Run at startup** on, start Kinetik Stats once as administrator (right-click → **Restart as administrator**) so it can replace the old startup entry.
- **Animated icons** on the bar and the widget: fans spin with fan speed, arrows stream with throughput, thermometers fill up, bolts crackle, gauges swing and more, all driven by live readings. Turn them on or off separately for the bar and the widget, and pick 15, 30 or 60 fps.
- **Tray icon:** the fan logo spins faster the busier your CPU is (can be turned off), and you can pick from 11 backgrounds. Optional taskbar button and desktop shortcut.
- **Fullscreen hiding is now per monitor:** a fullscreen game only hides the bar or widget on its own screen.

### v1.4.1: tray icon
- **New: tray icon.** PC Stats Bar now has an icon in the system tray, next to the clock.
  - Click it to open Settings
  - Right-click it for the same menu as the bar, so the menu is still reachable when the bar is hidden (for example by a fullscreen app)
  - Hover over it for a quick CPU / RAM / GPU summary
  - Turn it off in **Settings → General → Show tray icon**
  - Windows 11 puts new tray icons under the **^** arrow at first. Drag it onto the taskbar to keep it visible.

### v1.4.0: desktop widget
- **New: desktop widget.** A floating panel for your desktop, like LibreHardwareMonitor's gadget but more polished. Turn it on from the bar's right-click menu (**Desktop widget**) or **Settings → Widget**.
  - Stats are grouped under headings (Processor, Graphics, Memory, Network, Storage, System, Battery) with your CPU and GPU model names
  - Each stat has a coloured usage bar and/or a scrolling history graph, and CPU cores get a per-thread bar chart
  - Four styles: Bars, Graphs, Bars and graphs, Minimal
  - Dark, light or match-Windows theme, with custom background colour, opacity, size, width, corner roundness, shadow and an optional title
  - Place it on the desktop behind your windows, as a normal window, or always on top
  - Drag it anywhere. It snaps to screen edges and remembers its position, and can be locked or made click-through.
  - Has its own list of stats and order (drag to rearrange, with dividers), while sharing icons, colours and warning limits with the bar
  - Graph history of 30 seconds to 5 minutes
- Stats are measured only when the bar or the widget shows them, so the widget costs nothing while it's off.

### v1.3.1
- **Run at startup no longer uses PowerShell.** The startup task is now created with Windows' built-in `schtasks` tool, so antivirus programs (such as Bitdefender) no longer flag it as suspicious. It works the same as before: it starts elevated at sign-in with no UAC prompt, runs on battery, and has no time limit. If you already had Run at startup on, you don't need to change anything.

### v1.3.0: license change
- PC Stats Bar is now free software under the **GNU General Public License v3.0** (or later). Versions up to and including v1.2.1 were released under the MIT License.
- The About tab shows the new license.

### v1.2.1
- The license and the exe's company details name Akila Sella Hennedige as the copyright holder.

### v1.2.0: About tab
- New **About** tab in Settings with the app icon, version number and copyright.
- The version shown at the bottom of the Settings sidebar includes the patch number (e.g. v1.2.0).

### v1.1.0: customisation and efficiency update

**Icon and colour picker**
- Click any stat's icon on the Arrange page to open a picker with 37 preset icons
- Choose **No icon** or a short **Text** label instead of an icon
- Give any single stat, or any divider, its own colour from 15 swatches or a custom colour

**Dividers**
- Add as many dividers as you want with **+ Add divider**, and remove them with ✕ or the Delete key. v1.0 had three fixed dividers.
- Four styles (line, dotted line, dot, blank space), plus an adjustable height
- Dividers keep a little space either side even at the tightest spacing

**Spacing and shape**
- Spacing sliders: between stats, between icon and value, edge padding, icon size, and two-line line spacing
- Corner roundness slider for the background pill
- **Reset spacing** button

**A better Arrange page**
- Rows follow the mouse when dragged, and the other rows slide out of the way
- Auto-scrolls when you drag near the top or bottom
- Keyboard support: ↑/↓ to select, Alt+↑/↓ to move, Space to switch on/off, Delete to remove a divider
- **Show switched-off stats** switch, and a **Reset order** button

**11 new stats**
- Network: total speed, and ping to an address you choose
- Memory: committed memory %
- GPU: clock speed, fan speed, VRAM usage %
- Storage: disk read speed, disk write speed, free space on any drive
- System: running processes, uptime
- Battery: laptop battery time left

**Warning limits**
- New **General → Warnings** section for CPU / RAM / GPU usage, CPU / GPU temperature, low battery, high ping and low disk space

**Lower memory use**
- Measured side by side with the same settings: memory in use went from about 100 MB to about 15 MB, the app's own memory from 31 MB to 20 MB, and CPU time was roughly halved
- The bar is only redrawn when something has changed, into one reusable image instead of a new one every second
- LibreHardwareMonitor only loads when needed and unloads when idle
- Performance counters, the battery scan and ping only run while their stats are shown
- The network adapter list, installed-font list and fonts are cached
- Unused memory is handed back to Windows after startup and after closing Settings
- Settings are saved once you stop adjusting, instead of on every slider movement

**Other**
- **Arrange stats…** shortcut in the right-click menu
- 5-second update interval option
- Version shown in the Settings window
- Settings from v1.0 carry over. Dividers that were switched on are kept, and the rest are removed.

### v1.0.0: first release
- Taskbar overlay with network, CPU, RAM, GPU, disk and battery stats
- Arrange page with drag-and-drop and ▲ / ▼ buttons, and three dividers
- One or two lines, font picker, colour picker, see-through background
- Light/dark taskbar matching, warning colours, fullscreen hiding, Task Manager on click, run at startup

## Building from source

The source for v5.x and earlier is in this repository's history. From v6.0.0 the source is kept in a private repository, and this repository carries the releases, the documentation and the screenshots.

## Feedback

Found a bug or want a feature? [Open an issue](../../issues) and include your Windows version, CPU/GPU, and a screenshot if possible. Pull requests are welcome too.

## License

Copyright © 2026 Akila Sella Hennedige. All rights reserved.

**Kinetik Stats 6.0.0 and later** is free to download and use for personal and commercial purposes, with no warranty. The source code for these versions is not published. You may share the unmodified release zip, but you may not sell it, modify or repackage it, or reverse engineer it except where the law allows.

**Earlier versions (up to v5.x).** The source code of v5.x in this repository remains available under the [GNU General Public License v3.0](LICENSE) (GPL-3.0-or-later), and the LICENSE file applies to that code only. Versions up to and including v1.2.1 were released under the MIT License. Those licences were granted for the code already published and are not withdrawn.

Third-party components bundled in the release exe keep their own licenses. [LibreHardwareMonitorLib](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor) is licensed under MPL-2.0, and HidSharp under Apache-2.0.
