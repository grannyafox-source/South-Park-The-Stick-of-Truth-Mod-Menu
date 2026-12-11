# Stick of Truth In-Game Menu

An in-game cheat menu for **South Park: The Stick of Truth** (PC, Steam, 32-bit DirectX 9).
Drop one file into the game folder, press **F1** or **Insert**, and the menu opens inside the game.
You don't need Cheat Engine or an external trainer.

![Player tab](docs/screenshots/player.png)

> Screenshots are rendered off-screen by `tools/test.sh` with fake game data, not captured in-game.

> **Status: early / untested in-game.** It builds and passes the off-screen tests, but it hasn't had wide testing on real
> installs yet. Back up your save folder first. If something misbehaves, please [open an issue](#reporting-problems) with your `SoTMenu.log`.

## Features

| Tab | What it does | Source |
|---|---|---|
| **Player** | Heal now, god mode, keep health topped up, buddy god mode (battles), infinite money, infinite PP, ghost mode, walk speed slider, set max health *(experimental)* | CE table |
| **Level** | +XP presets and custom amounts, +ability points, +perk points, ignore the 50-ability limit | CE table |
| **Items** | All 993 items with search, categories and quantities; "give all 30 Chinpokomon" | CE table item list |
| **Enemies** | Live list of battle enemies with health; one-hit enemies (stay at 1 HP); drop all to 1 HP; set any object's health; battle HUD with enemy health bars | SOTTRAINER |
| **World** | Your coordinates, 3 saved spots, teleport to coordinates, teleport to any object, Ctrl+arrow-key free movement | SOTTRAINER |
| **Misc** | Energy and currency values *(experimental)*, dump the object list to the log for bug reports | SOTTRAINER |
| **Console** | Send commands to the game's developer console (`infinite_currency`, `infinite_resource`, ...) | CE table |
| **Guides** | All 50 achievements, all 30 Chinpokomon locations, 19 side quests | - |
| **Status** | Which game functions and offsets were found in your copy of the game | - |
| **Settings** | Menu size 100-200%, startup banner, controls | - |

| | |
|---|---|
| ![Enemies](docs/screenshots/enemies.png) | ![World](docs/screenshots/world.png) |
| ![Items](docs/screenshots/items.png) | ![Battle HUD](docs/screenshots/battle-hud.png) |

## Install

1. Download `dinput8.dll` from the [latest release](../../releases/latest).
2. In Steam, right-click the game, then **Manage → Browse local files**.
3. Put `dinput8.dll` next to `South Park - The Stick of Truth.exe`.
4. Keep DirectX 11 off (`use_directx_11 = false` in `Documents\My Games\South Park - The Stick of Truth\user.ini`, the default).
5. Start the game. A banner says *"press F1 or Insert"*.

To uninstall, delete `dinput8.dll`, `SoTMenu.ini` and `SoTMenu.log`.

### Controls

| Key | Action |
|---|---|
| F1 / Insert | Open or close the menu |
| Esc | Close the menu |
| Mouse | Click; drag the title bar; the wheel scrolls |
| Up/Down, Tab | Move between controls |
| Left/Right | Change tabs and sliders |
| Enter | Press the focused button |
| Ctrl + arrows, Ctrl + PgUp/PgDn | Move the player when "Move with the keyboard" is on and the menu is closed |

While the menu is open, the game doesn't see your keyboard or mouse.

## Why `dinput8.dll` and not `d3d9.dll`?

The game imports `DINPUT8.dll` normally, so a copy in the game folder gets loaded. It loads Direct3D 9 itself from the
**full system path** (`GetSystemDirectoryA` + `\d3d9.dll`), so a `d3d9.dll` proxy in the game folder is never used.
The menu therefore:

1. loads as `dinput8.dll` and forwards every DirectInput call to the real one in `System32`;
2. patches the game's import of `GetProcAddress`, so the game's lookup of `Direct3DCreate9` returns a wrapper;
3. hooks `IDirect3D9::CreateDevice`, then the device's `Present` and `Reset`, and draws the menu right before each frame is shown.
   A fallback creates a tiny hidden device and hooks `Present` through it, in case the game skips step 2.

More detail, including every signature and offset: [docs/HOW_IT_WORKS.md](docs/HOW_IT_WORKS.md).

## Building

It needs only **clang**, **lld** and **llvm** tools. No Visual Studio, Windows SDK or MinGW is required: the Win32 and Direct3D
declarations it uses are in `src/winmin.h`, and the few C runtime functions come from Windows' own `msvcrt.dll`.

```sh
# Debian/Ubuntu (or WSL)
sudo apt install clang lld llvm python3
tools/build.sh          # -> build/dinput8.dll
tools/test.sh           # thunk test + off-screen screenshots of every tab
```

`tools/gen_data.py` regenerates `src/font_data.h` (DejaVu Sans glyph atlas) and `src/items_data.h` (from
`data/SouthParkItemList.txt`). It needs Pillow and the DejaVu fonts (`python3-pil fonts-dejavu-core`). The generated
headers are committed, so a normal build doesn't need them.

## Project layout

```
src/
  overlay.cpp    dinput8 proxy, GetProcAddress/Direct3D hooks, renderer, input, settings, log
  game.cpp       CE-table cheats: signature scan, crash-safe calls, worker thread
  world.cpp      Enemies / World / Misc: object list, position, teleport (SOTTRAINER offsets)
  menu.cpp       every tab of the menu, the startup banner and the battle HUD
  ui.cpp/.h      small immediate-mode UI that outputs textured triangles (platform independent)
  winmin.h       minimal Win32 / D3D9 / DirectInput declarations
  *_data.h       generated: font atlas, items, guide text
tools/           build.sh, test.sh, gen_data.py, gen_implibs.py
test/            call_any_test.cpp (x86 thunk), render_menu.cpp (off-screen renderer)
data/            SouthParkItemList.txt (item hashes and names)
```

## Reporting problems

Please attach `SoTMenu.log` from the game folder, or `%TEMP%\SoTMenu.log` if the game folder isn't writable. It records each
loading step, which signatures matched and where, and whether the object list and position offsets checked out. For
problems with enemies or objects, press **Misc → Write the object list to SoTMenu.log** first.

## Credits

- **cfe**: the Cheat Engine table these game-function cheats and the item list come from.
- **SOTTRAINER / "South-Park-SOT-mutlicheat"** (2022): the entity list, position, energy and currency offsets used by the Enemies, World and Misc tabs.
- Guide text paraphrased from GamesRadar, GosuNoob and SuperCheats guides.
- Font: DejaVu Sans. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Disclaimer

Unofficial fan project for single-player use. Not made by or affiliated with Ubisoft, Obsidian Entertainment or
South Park Studios. Use at your own risk and keep backups of your saves.

## License

[MIT](LICENSE) for this project's own code. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for the font and credited sources.
