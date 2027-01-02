# Terraria (`0100E46006708000`)
<!-- games table row: build=4.6.2 | sdk=18.3.5 | engine=Unity 2021.3.44f1 IL2CPP, FMOD | graphics=NVN -->

Update 4.6.2 (`v1703936`; the version was read in the game's menu), SDK 18.3.5, **Unity 2021.3.44f1** (IL2CPP), rendering with **NVN**. Modules `main`, `subsdk0` (NintendoSDK_movie) and `sdk`, plus the plugin `GNS_Wrapper.nro`, loaded through the game's NRR.

## Status

Kit 1.0.0 runs on an AYN Thor (Adreno 740, Android 13, Peanuts Native 0.2.3, Turnip v27.0.0-R1): a new medium world (6400x1800) was created, then about 10 minutes of play in it, in a run of 13 min 41 s. No crash and no fault seen in picture or sound; median 59.8 fps, p95 frame time 18.6 ms. The save was there after closing the game and starting it again.

The file played called the game version 4.6.1. Since then only that text, the comments and the status changed, not a setting or a shader table.

## Builds

| Module | Build ID |
|---|---|
| `main` | `70897f863250d8aada134a78126f78d6` |
| `subsdk0` | `8a72a4dcbfd375d2952288284259da94` |
| `sdk` | `6075151627016eef437c1312f2e3ed56` |

The converter of Peanuts Native 0.2.3 (`packer/patch_nso.py`, `v0.2.3-2`) rewrites the three modules and the plugin without an error.

## Memory

The memory keys are [nxnative's](https://github.com/seedds/nxnative/tree/main/dm/games/0100E46006708000) for 4.6.0 (MIT). There, on a Mac, world creation hung with the 4.375 GiB alias region; `stdalloc_cap 0x40000000` fixed it.

The NPDM declares 16 MB of system resource and a 39-bit address space (type 3), so this kit sets `address_space 39`, the Switch's 64 GB alias region, and leaves the cap out. On the Thor the region's high-water mark reached 4.75 GB when the world opened and stayed there, and world creation did not hang. The log shows no refused `SetHeapSize`; `mem_used` is not set. Memory peak: 2,053 MiB.

## Frame rate

The game's own pacing is kept: no `present_interval` and no `fps_limit`.

## Shaders

`shader_split.py` (0.2.3) on the update: 4,185. The Thor prepared 2,050 of 2,050 programs.

## Save

37 save commits in the long run, for the character and the world.

## Open

- Large worlds, multiplayer and sessions longer than 10 minutes in a world
- The Qualcomm driver and other frame rate caps
