# Bench Warp (Chair Warp) 0.8.3 — Hollow Knight

A pause-menu bench ledger and map-pin teleport layer for Hollow Knight, ported from the Silksong BenchScan / Bench Warp interface.

Tested on **Hollow Knight 1.5.78.11833** (Steam, Windows, Unity 2020.2.2 / Mono).

## Downloads

| File | Use |
|---|---|
| `BenchScanHK-0.8.3-HK.zip` | All-in-One: BepInEx 5.4.23.2 + full plugin. Clean game folder. |
| `BenchScanHK-0.8.3-plugin-only.zip` | Full plugin only. For users who already have BepInEx 5. |
| `BenchScanHKMap-0.1.0.zip` | Map-only All-in-One. Mutually exclusive with the full build. |
| `BenchScanHKMap-0.1.0-plugin-only.zip` | Map-only plugin. For users who already have BepInEx 5. |

Do not install the full build and the map-only build together.

## Features

- 49 fixed vanilla benches across 19 areas
- Pause-menu bench drawer with list / grid / columns / minimal layouts
- Theme colors, preview cards and one temporary bench
- Per-save discovery memory
- Map pins on mapped rooms, hover label, click-to-warp
- Left-click map drag with a drag threshold
- Cursor unlock patch for the map screen
- 11 interface languages, with bench and area names localized in all of them (zh-Hans, zh-Hant, en, fr, de, it, es, ja, ko, pt-BR, ru)

## Installation

### All-in-One

1. Close the game.
2. Extract the ZIP outside the game folder.
3. Run `一键安装.bat` and confirm the game directory.
4. Start the game from Steam.

### Plugin-only

1. Close the game.
2. Copy `BepInEx\plugins\BenchScanHK\` into the game's `BepInEx\plugins\`.
3. Keep `Newtonsoft.Json.dll` in the same folder.
4. Start the game from Steam.

### Map-only

Install `BenchScanHKMap` instead. Press `I`, then `]` to open the map page. Remove `BepInEx\plugins\BenchScanHK` first if the full build is installed.

## Requirements

- Windows 10 / 11, 64-bit
- Steam Hollow Knight 1.5.78.11833 (tested)
- BepInEx 5.4.23.2
- No Benchwarp, Modding API, Satchel or HKMirror required
- BepInEx 6 is not supported

## Known limitations

- Pins are anchored to room map anchors, not exact bench pixel positions.
- Only mapped rooms show pins.
- The cursor patch needs a full game restart.
- Warping writes the destination bench as the current respawn point; back up your save first.
- Newer 1.5.12xxx builds may require a rebuild.

## Credits

- Team Cherry — Hollow Knight and its assets; unofficial fan project, not endorsed.
- homothety — Benchwarp BaseBenchList (LGPL-2.1); fixed bench data derived from Benchwarp.
- BepInEx, UnityDoorstop, HarmonyX, MonoMod, Mono.Cecil, Newtonsoft.Json.
- The BenchScan / Bench Warp interface was originally built for Hollow Knight: Silksong by the same author.

## License

Code: MIT. Fixed bench data: LGPL-2.1. BepInEx / UnityDoorstop: LGPL-2.1. HarmonyX / MonoMod / Mono.Cecil / Newtonsoft.Json: MIT. Game assets remain Team Cherry property.