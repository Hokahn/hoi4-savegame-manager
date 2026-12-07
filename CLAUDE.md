# Notes for further development: HOI4 Savegame Manager

One Python file, standard library and tkinter only, Windows only. .exe in Releases (v1.11 at the time of writing).

## Layout (`SavegameManager.pyw`)

- `EN`, `tr()`, `install_i18n()`: German texts are the keys.
- `read_info()`: country, ingame date, Ironman flag, version from the save header. Mods and the DLC number exist only in text saves.
- `Store`: one folder per game, `quelle.txt` (restore target), notes, archive flag.
- `Worker`: watches the save folders, backs up, restores, hotkey jobs.
- `App`: tkinter UI. Setting defaults are in `DEFAULTS`.

## Test, build, release

1. `python SavegameManager.pyw --test`
2. `build_exe.bat`
3. Release: tag `vX.Y` with `HOI4SavegameManager.exe`.

Never run tests against the real save folder: the worker backs up whatever it finds. Patch `save_dirs` to a temporary folder.

## Compatibility

The settings folder (`%APPDATA%/HOI4IronmanSaver`), the autostart registry value `HOI4 Ironman Saver`, the tray class and the mutex keep their old names. Do not rename them.

## Open

- Loading while HOI4 runs (main menu only) is tested with files, not with the live game.
- `dlcs=NNNNN` in a save is a bit mask. Which bit is which DLC is unknown.
- Whether the mod order in a save is the load order is unverified.
- Binary saves show no mods or DLCs.

## Rules for this repository

- It is public (MIT). Publish only under the name Hokahn. Before every push, check files, images and built programs for real names, e-mail addresses and local user paths. Remove image metadata.
- Commit as `Hokahn <101795462+Hokahn@users.noreply.github.com>`.
- README text is plain English: short sentences, active voice, no dashes or semicolons.
- The owner writes in German (Swiss spelling) and likes to see a sketch or picture before a larger change.
