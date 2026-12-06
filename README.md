# wmport — Wangan Midnight Maximum Tune 6RR on Windows, macOS and Linux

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

## Online

The launcher's Online mode plays on the public server `https://play.dyrox.cat` (ghosts of other players, crowns,
events); Offline keeps the card on this computer. Online, each start sends the server a description of the computer
(a random id made at the first start, the computer's name, OS, CPU, GPU, memory, screens, locale, the program's
version and folders, the settings and the card number), and the server keeps the time and address of each request.
Offline nothing is sent.

When wmport crashes (or was force-quit or hung the last time), it writes a crash report in `~/.wmport/`
(`%USERPROFILE%\.wmport\` on Windows): the error, where in the program it happened, the version, the system, the
folders, the card number, the machine's random id, the screen and the end of the log. At the next start the report
goes to the server when playing online; offline wmport asks first (Send / Don't Send) whether to send it to
`play.dyrox.cat`. `crash_reports = off` under `[network]` in `wmport.ini` keeps the reports on the computer only.

Each package has a `README.txt` with the keys, the settings file and more.
