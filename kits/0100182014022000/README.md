# Grand Theft Auto: Vice City - The Definitive Edition
<!-- games table row: sdk=10.4.1 | engine=Unreal Engine 4.26.1, NintendoSDK_movie -->

Update 1.0.8 (`v524288`) of the Switch release. Unreal Engine 4.26.1 (project "Gameface", `FMallocBinned3`), SDK 10.4.1, NVN. `subsdk0` is the movie module.

## Status

Starts and plays on one device, 11 minutes in two runs so far. The profile and the shader tables come from a survey of the game on a computer.

App 0.2.3 cannot build this kit on the phone: it needs [peanuts-native #2557](https://github.com/igawa6/peanuts-native/pull/2557), which is in no release yet. On an AYN Thor Max a build stayed at "Finding the shaders" and was stopped after 29 minutes. The fix has no feature name yet, so `kit.toml` cannot ask for it.

Version 1.0.0 was converted from an older profile and marked as untested. 1.0.1 has the settings of the runs below: the 30 fps limit, the memory values of San Andreas and the 39-bit address space. The 6,545 shaders are the same in both.

## Tested on

- AYN Thor Max (Snapdragon 8 Gen 2, Android 13), Turnip 27.0.0-R2, app 0.2.3, 2026-12-26: from a new save into play, 4 minutes, stopped by the player. 29.6 fps on average, 1 % low 21, with frame generation on. Small picture faults that went away quickly. No `[RED]` line, no pipeline failed. The game was built on a computer with #2557 and imported, not built on the device. The recorded shader pairs, see Shaders, were not in it yet.
- The same device and driver, a second run on the same day: 7 minutes, 29.4 fps on average, 1 % low 20, frame generation on. A save of the first run was loaded and the game saved again. No `[RED]` line.

Game speed at 30 fps: normal. By the clock and the frame counter in two saves written 26.7 s apart, the game made 777 frames and 22.5 s of game time in between. A frame moves it on by 33.0 ms.

## Builds

| Version | Display | `main` | `subsdk0` | `sdk` |
|---|---|---|---|---|
| `v524288` | 1.0.8 | `9151e53ee514b03aa85bb950ead11e09` | `84e50460493a12f26100e5150fbff271` | `d9add76fc264863d85fbbd1d70076c76` |

The base game without the update was not tried and has no `build` row.

## Shaders

The shaders are inline in the cooked packages of `pakchunk0-Switch.pak` and `pakchunk1-Switch.pak`, beside the engine's `GlobalShaderCache-GLSL_SWITCH.bin`; there are no shader code archives. The split finds 6,545: 1,529 vertex, 4,187 pixel, 803 compute and 26 geometry (game 3,958, global 1,780, engine 807).

The split needs the block size fix of [peanuts-native #2557](https://github.com/igawa6/peanuts-native/pull/2557). Without it 30,135 files of the two paks do not decode and 312 of the 6,545 shaders are missing, all of them pixel and vertex shaders of materials.

The tables were made with the `unoodle` worker, not with the game's own decoder.

`pso_manifest.tsv` has the 560 recorded shader pairs of kit 1.0.0, unchanged. The runs above were without them.

## Memory

`mem_reserve` and `mem_alias` are the usual values for Unreal 4 games, the same as in San Andreas from the same trilogy (`010065A014024000`). `sys_resource` and `address_space` are what the NPDM declares. In play the app's memory reached 2,644 MiB in the first run and 2,988 MiB in the second, which was longer.

## Open

- A longer run without frame generation: picture, sound, memory and heat (the chip reached 94 °C in both runs).
- Whether the short picture faults are only draws the app leaves out while it makes a pipeline in the background, on a first run with an empty cache.
- The game's own decoder has not checked the shader tables.
- `smoke.tsv` is not written yet.
