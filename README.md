# wmport — Wangan Midnight Maximum Tune 6RR on Windows, macOS and Linux

> **wmport is 100% free** — the program, its updates and the online server cost nothing, and nobody is allowed to
> sell it. If you paid anyone for it, you were scammed: ask for your money back and report the seller. This page is
> the only official download.
> **本软件完全免费**：wmport 本体、更新和联网服务器全部免费，任何人都无权出售；如果你为它付了钱，你被骗了。官方下载只有这个页面。
> **このソフトは完全無料です**：本体・アップデート・オンラインサーバーはすべて無料で、販売は認められていません。お金を払った場合は詐欺です。

Downloads are on the [Releases](../../releases) page; what changed in each one is in [CHANGELOG.md](CHANGELOG.md).

- **Windows** 10 / 11, x64: `wmport-win64-<version>.zip` — unzip anywhere and start `wmport.exe`. Windows SmartScreen may
  warn about an unknown publisher the first time: "More info" → "Run anyway".
- **macOS** 14 or newer, Apple silicon: `wmport-macos-<version>.dmg` — drag `wmport.app` to Applications. It is not
  notarized: the first time, right-click it → Open (or System Settings → Privacy & Security → Open Anyway).
- **Linux** x86-64 (Ubuntu 22.04 or newer, or any distribution with glibc 2.35+; an X11 desktop or Wayland with
  XWayland; OpenGL 4.5): `wmport-linux-x64-<version>.tar.gz` — `tar -xzf` it anywhere and start `./wmport`. The
  libraries it uses (libGL, X11, PulseAudio / PipeWire, libcurl) are on every desktop; the `README.txt` inside lists
  the packages if one is missing. zenity or kdialog shows the dialogs, ffmpeg plays the menu movies.

## The game data is not included

wmport plays from the original game's files: the `W6W10JPN05` folder (`data`, `data_jp`, `Wg6Enma_Release_IDL0.dll`;
24,374 files, 12.4 GiB; the original Japanese dump or the English-patched one). Put it next to the program (or one
folder up), or choose it when wmport asks at the first start (on Linux keep the dump's file names as they are: Linux
file names are case-sensitive). Every start checks that each file is there; if something
is missing wmport lists it and asks for another folder instead of starting (files of an unknown size, a patch or mod,
are only reported).

## Updates

At the start wmport asks GitHub once whether a newer release than itself is out (no data about you is sent; the answer
is kept for 6 hours). If there is one, the launcher shows it with **Download** (this system's file, in your browser)
and **What's new** (the release notes). wmport never downloads or replaces itself: unzip / open the new package over
the old one; your cards and `wmport.ini` stay in `~/.wmport/` (`%USERPROFILE%\.wmport\` on Windows).
`update_check = off` under `[network]` in `wmport.ini` turns the check off.

## Cards (saves)

Every card number is a save of its own: online the server's record of that number, offline the file
`~/.wmport/cards/<card number>.json`. The launcher's **Cards** button lists your cards: use one, add one by its
number, make a new card (a fresh save), give one a name, copy its number, or remove one from the list (this only
forgets it on this computer; nothing is deleted). Keep your card numbers somewhere safe: with the number you get the
online save back on any computer.

## Languages and language packs

Choose the language with `language = en | ja | zh-CN` under `[game]` in `wmport.ini`, or in the pause menu's
Settings → GAME → Language. `ja` is the game as it is (the original dump is Japanese). The Chinese texts come with
wmport and work on the original dump by themselves. Language packs hold game files, so they are not part of these
downloads and are given out separately:

- **English pack**: the English translation (texts, pictures, story). Without it, `en` on the original dump shows the
  Japanese (an English-patched dump is English by itself).
- **Chinese pack**: the Chinese words painted in the pictures (titles, buttons, race HUD). It needs only the original
  Japanese dump, not the English pack.

Put the pack's `.zip` (or its unpacked folder) into `~/.wmport/packs/` (`%USERPROFILE%\.wmport\packs\` on Windows)
or a `packs` folder next to the program; wmport unpacks a zip once, next to it, and uses the pack of the chosen
language. The language list shows "(no pack)" next to a language whose pack is missing.

## Online

The launcher's Online mode plays on the public server `https://play.dyrox.cat` (ghosts of other players, crowns,
events); Offline keeps the card on this computer. Online, each start sends the server a description of the computer
(a random id made at the first start, the computer's name, OS, CPU, GPU, memory, screens, locale, the program's
version and folders, the settings and the card number), and the server keeps the time and address of each request.
Offline nothing is sent.

When wmport crashes (or was force-quit or hung the last time), it writes a crash report in `~/.wmport/`
(`%USERPROFILE%\.wmport\` on Windows): the error and where in the program it happened (the CPU registers, the code
and stack memory there, every thread's call stack, the loaded modules), the version and build ids, the system, the
GPU and its driver, memory use, the settings, the last 256 events (screens, races, server calls, files that failed
to load, settings changed), the folders, the card number, the machine's random id, the screen and the last 1000
lines of the log. On Windows a minidump comes with it: a snapshot of the game process (every thread's stack and
registers, the memory those point at, the loaded modules), which can hold whatever the game had in that memory at
the time. At the next start the report (and the minidump, up to 4 MB compressed) goes to the server when playing
online; offline wmport asks first (Send / Don't Send) whether to send it to `play.dyrox.cat`. `crash_reports = off`
under `[network]` in `wmport.ini` sends nothing: the reports stay on the computer only.

Each package has a `README.txt` with the keys, the settings file and more.
