# Third-party notices — BenchScanHK

This file covers `BenchScanHK 0.8.3` and `BenchScanHKMap 0.1.0` for Hollow Knight.

## Benchwarp

The fixed bench table (`Data/fixed_benches.json`, embedded in the plugin DLL) is derived from **Benchwarp BaseBenchList** by homothety.

- Project: https://github.com/homothetyhk/HollowKnight.BenchwarpMod
- License: GNU Lesser General Public License v2.1 (LGPL-2.1)

The table is used as data. BenchScanHK does not link against, bundle, or require Benchwarp at runtime. Installing Benchwarp is optional; BenchScanHK always uses its own embedded fixed table.

The full LGPL-2.1 text is included in `LICENSE-LGPL-2.1.txt`. Source and license links are in `SOURCE_OFFERS.md`.

## BepInEx and UnityDoorstop

- **BepInEx 5.4.23.2** — https://github.com/BepInEx/BepInEx
- **UnityDoorstop** — https://github.com/NeighTools/UnityDoorstop
- License: GNU Lesser General Public License v2.1 (LGPL-2.1)

The All-in-One package bundles BepInEx and UnityDoorstop binaries. The plugin-only package does not bundle them; it expects an existing BepInEx 5 installation.

## HarmonyX, MonoMod and Mono.Cecil

- **HarmonyX** — https://github.com/BepInEx/HarmonyX
- **MonoMod** — https://github.com/MonoMod/MonoMod
- **Mono.Cecil** — https://github.com/jbevain/cecil
- License: MIT

These libraries are distributed as part of BepInEx; they are not separately bundled outside the BepInEx folder.

## Newtonsoft.Json

- Project: https://github.com/JamesNK/Newtonsoft.Json
- Version: 11.0.1-beta2
- License: MIT
- Copyright (c) 2007 James Newton-King

The full MIT text is included in `LICENSE-Newtonsoft-MIT.txt`.

## Hollow Knight and Team Cherry assets

Hollow Knight and its assets are the property of Team Cherry. This package is a non-commercial fan project. It includes in-game screenshots for identification and uses the game's UI/map visuals at runtime. The Hollow Knight title flourish is used for identification only.

No game executable, game data archive, audio, or Steam DRM file is included. This mod is not affiliated with or endorsed by Team Cherry.

## BenchScanHK code

The original code of this mod is licensed under the MIT License; see `LICENSE`.

BenchScanHK is a Hollow Knight port of the BenchScan / Bench Warp interface originally built for Hollow Knight: Silksong by the same author. The Silksong version and its assets remain subject to their own notices.
