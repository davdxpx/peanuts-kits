# Grand Theft Auto: San Andreas - The Definitive Edition
<!-- games table row: sdk=10.4.1 | engine=Unreal Engine 4.26 / 4.27, NintendoSDK_movie -->

Update 1.0.8 (`v524288`) of the Switch release. Unreal Engine 4 (project "Gameface", `FMallocBinned3`), SDK 10.4.1, NVN. `subsdk0` is the movie module.

## Status

It plays from a new game at the game's own 30 fps on an AYN Thor. The run of 2026-12-24 started from an empty pipeline cache and lasted 21 minutes, about 16 of them in play past the introduction and outside menus: on foot, by bicycle, in a car, inside buildings, a death and the respawn at the hospital, and saving. The player saw no drawing fault and stopped the game in the app; no crash, no `[RED]` line.

- Frame times at the 30 fps cap: median 33.6 ms (p50 of the 300-frame windows), p95 38.8 ms. The slowest frame in play is 1772 ms, at a loading; 27 frames in play took more than 100 ms. The slowest of the whole run is 2334 ms, before the introduction. 52 of 37,788 frames dropped.
- Game speed: the game's clock (one game minute a second) went from 12:11 to 17:14, 303 game minutes, in 307.5 s: 98.5 % of real time, so 10 game seconds take 10.1 s.
- Memory: footprint peak 3422 MiB, GPU memory peak 2522 MiB.
- Heat, on the default fan mode: hottest chip sensor 54 °C on average and 78 °C at most.
- The game draws at 1280x720; the run used the app's handheld mode.

The default cap is 30 (`fps_target 30`), the game's own `t.MaxFPS`. Without the row the app raises an Unreal game to 60: the first 3D scene then ran at 49.6 fps on a cold pipeline cache and the chip went from 60 to 82 °C in 9 seconds, where the test was stopped. 60 fps was not measured in play.

The greenish sky and orange ground are the game's own look, not a drawing fault: its display option for the classic lighting (`ClassicAtmosphere`) is on by default. Turning it off (Options, Graphics) gives a bluer lighting, which the player of the run above much preferred, at almost no cost on the AYN Thor.

## Tested on

| Device | Driver | Build | Played |
|---|---|---|---|
| AYN Thor (Snapdragon 8 Gen 2, Adreno 740, 16 GB, Android 13) | Turnip T31v2 (Mesa 27.0.0-devel, git-4679de8e41) | `dev` `2ee0b865` with #2557 | 21 minutes, 37,788 frames, 2026-12-24 |

The pack of that run was made on a computer. The phone then built the game itself from this kit's `.pnk`, in an app that has no profile of the game: 6965 of 6965 shaders translated, no `[RED]` line. The rewritten modules and the shader library are the same bytes as the ones played; only comments of `game.tsv` changed after the run.

That build took 8 min 25 s with the app kept off the fastest core by hand (chip 63 °C on average, 76 °C at most). Without that, the first build put one core at full speed and the chip read 84 °C after about 4 seconds, where the test was stopped.

The game starts from the pack the phone built: a 3 minute run loaded a save into the street in Greenwood, at 29.8 fps, 65 °C at most, with no `[RED]` line.

## Builds

| Version | Display | `main` | `subsdk0` | `sdk` |
|---|---|---|---|---|
| `v524288` | 1.0.8 | `b898981d361d0201a88e084895209fe7` | `84e50460493a12f26100e5150fbff271` | `d9add76fc264863d85fbbd1d70076c76` |

The base game without the update was not tried and has no `build` row.

## Shaders

The shaders are inline in the cooked packages of `pakchunk0-Switch.pak` and `pakchunk1-Switch.pak` (Oodle and Zlib blocks), beside the engine's `GlobalShaderCache-GLSL_SWITCH.bin`; there are no shader code archives. The split finds 6,965: 1,566 vertex, 4,570 pixel, 803 compute and 26 geometry (game 4,378, global 1,780, engine 807).

The split needs the block size fix of [peanuts-native #2557](https://github.com/igawa6/peanuts-native/pull/2557). This game's paks store the block size of a one-block file as its raw size shifted right by 11, rounded down. Without the fix those files do not decode and 345 of the 6,965 shaders are missing.

The tables here come from a split on a computer with the `unoodle` worker, not with the game's own decoder (see Decoder check). The full split took 64 s and the targeted one 6 s; `shader_map.tsv`, `shader_facts.tsv`, `shader_pairs.tsv` and `pso_pairs.tsv` of the two are the same byte for byte.

### Decoder check

The tables were made with the open-source Oodle decoder. A second build on the phone read every file of the game with the game's own decoder (`DM_OODLE_OOZ_LIB=` in the build's `env.txt`) and gave the same rows in `shader_map.tsv`, `shader_facts.tsv`, `shader_pairs.tsv` and `pso_pairs.tsv`; only the title in the first comment line of `shader_map.tsv` is written with another dash.

For a game the app knows only from a `.pnk`, that decoder does not start by itself: the host stops with `no DM_PROFILE_PATH`. The check named the `profile.bin` of the first build in `env.txt`. A normal build is not affected, as it uses the open-source decoder and its tables are this kit's.

## Memory

`mem_reserve` and `mem_alias` are the usual values for Unreal 4 games. The run above mapped 2.0 GB of the 64 GB alias region, with a footprint peak of 3422 MiB. `sys_resource` and `address_space` are what the NPDM declares.

## Open

- Qualcomm's system driver: not run with this kit.
- Docked mode and 60 fps: not measured.
- `smoke.tsv` is written from the logs; the harness has not run it yet.
- Later missions, planes, boats and the other two cities were not played.
