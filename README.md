# wmport — Wangan Midnight Maximum Tune 6RR on Windows and macOS

Downloads are on the [Releases](../../releases) page; what changed in each one is in [CHANGELOG.md](CHANGELOG.md).

- **Windows** 10 / 11, x64: `wmport-win64-<version>.zip` — unzip anywhere and start `wmport.exe`. Windows SmartScreen may
  warn about an unknown publisher the first time: "More info" → "Run anyway".
- **macOS** 14 or newer, Apple silicon: `wmport-macos-<version>.dmg` — drag `wmport.app` to Applications. It is not
  notarized: the first time, right-click it → Open (or System Settings → Privacy & Security → Open Anyway).

## The game data is not included

wmport plays from the original game's files: the `W6W10JPN05` folder (`data`, `data_jp`, `Wg6Enma_Release_IDL0.dll`;
24,374 files, 12.4 GiB; the original Japanese dump or the English-patched one). Put it next to the program (or one
folder up), or choose it when wmport asks at the first start. Every start checks that each file is there; if something
is missing wmport lists it and asks for another folder instead of starting (files of an unknown size, a patch or mod,
are only reported).

## Online

The launcher's Online mode plays on the public server `https://play.dyrox.cat` (ghosts of other players, crowns,
events); Offline keeps the card on this computer. Online, each start sends the server a description of the computer
(a random id made at the first start, the computer's name, OS, CPU, GPU, memory, screens, locale, the program's
version and folders, the settings and the card number), and the server keeps the time and address of each request.
Offline nothing is sent.

Each package has a `README.txt` with the keys, the settings file and more.
