# Changelog

## 0.3.0
- New **Enemies** tab: live battle-enemy list with health, one-hit enemies, drop all enemies to 1 HP, set any object's health.
- New **battle HUD**: enemy health bars while the menu is closed.
- New **World** tab: player coordinates, 3 saved spots, teleport to coordinates or to any object, Ctrl+arrow-key free movement.
- New **Misc** tab: energy and currency values (experimental), dump the object list to the log.
- Status tab shows whether the object-list and position offsets work in your copy of the game.
- All earlier cheats are unchanged.

## 0.2.0
- Loads as `dinput8.dll`. The game loads Direct3D 9 by full system path, so `d3d9.dll` was never picked up.
- Hooks the game's `GetProcAddress` lookup of `Direct3DCreate9`, with a hidden-device fallback.
- The log falls back to `%TEMP%` when the game folder isn't writable.

## 0.1.0
- First version as a `d3d9.dll` proxy: Player, Level, Items, Console, Guides, Status and Settings tabs, with cheats ported from the Cheat Engine table.
