# Ys IX: Monstrum Nox (`0100E390124D8000`)
<!-- games table row: sdk=11.4.3 | engine=Nihon Falcom -->

*Ys IX: Monstrum Nox* (US release, NIS America), SDK `11.4.3`, NVN. The game runs on the engine of Falcom's Ys VIII and IX (`.it3` models, `.xtx` textures) in NIS America's Switch port, which has its own engine layer (`VfsArchive`, FAudio). It is not the fdk engine of Ys X: Nordics. The 25 add-ons hold small data files (`dlc.xai`, `init_en.txt`, `init_fr.txt`): no code and no shaders.

## Status

Played on Android with the Vulkan host, on one phone, with Turnip: New Game through Balduq Prison and into the Depths below it, its boss, the escape, the city of Balduq by night and day (Main Gates, Central District, Agricultural District), two Nox battles and the Tranquil Underpass, into chapter 2. Fights, scenes drawn in real time, a death and Retry, saves and loads. No crash, no `[RED]` and no missing shader in play. **The open field outside the city and later chapters have not been reached.**

**GPU times of Turnip T30 are corrected here.** On this phone T30 states 33.11 ns for one tick of the GPU timestamps, Turnip 27.0.0-R2 states 52.08 ns (19.2 MHz). The second one is right: only with it do the GPU times agree with the frame times where the GPU is the limit. The app corrects T30 for the Adreno 650 only, so its log gives GPU times too low by a factor of 1.573. The T30 figures below are the log's, multiplied by 1.573; the logs themselves are unchanged. Frame rates and frame times are not affected.

The long play of 2026-12-26 on T30, whole starts with loads and scenes, from frame 1500:

| Setting | One start of | fps | Frame time p50 / p95 / longest | GPU busy p50 / p90 | Slowest 5 s |
|---|---|---|---|---|---|
| Docked, 30, Full resolution on (recommended) | 89.5 min | 29.59 | 33.39 / 33.48 / 1530 ms | 17.8 / 19.8 ms | 13.2 fps |
| Docked, 60, Full resolution off | 25.5 min | 54.30 | 16.70 / 17.13 / 543 ms | 11.3 / 13.1 ms | 29.5 fps |
| Handheld, 30, Full resolution on | 8.3 min | 29.75 | 33.39 / 33.63 / 186 ms | 7.8 / 8.2 ms | 18.5 fps |

- The p95 is the median of the log's 5 s windows. The ten frames over 250 ms of the first start fall, by the times of the play, at a change of area or scene, a door or a load.
- The first start had input for about 60 of its 90 minutes, short waits included: walking 29, fights 4, scenes 23, menus and loads 4. The second had about 13 minutes of walking and fights, the third about 4.
- **Docked with Full resolution on, the wheat field of the Agricultural District runs at 26.7 fps, not 30** (45 s standing still on T30; GPU busy 37.0 ms, frame time 37.4 ms), and at 27.7 on 27.0.0-R2 (GPU busy 35.6 ms, frame time 35.9 ms). The GPU is the limit there. Handheld it holds 29.9 on both.
- **60 does not always hold**, also with Full resolution off: the wheat field gave 35.3 fps, and about a third of the 5 s windows of that start were below 57.
- **Memory grows as new areas are visited** and is given back only by a restart: total PSS 1,917 MiB after 9 minutes, 2,849 after 34, 3,423 after 72, 3,491 at most. The same save loaded after a restart took 2,544 MiB instead of 3,466. Going back to a visited area or loading a save again added little. A slow leak is not ruled out.

One fixed spot in the prison, standing still for 40 s and then walking for 20 s (2026-12-25, `.pnk` `0d0fb139`):

| Cap | 3D scene | fps (still / walk) | Frame time p50 / p95, still | GPU busy p50 / p90, still |
|---|---|---|---|---|
| 30 (default) | 1920x1080 | 29.90 / 29.90 | 33.39 / 33.54 ms | 26.9 / 27.1 ms |
| 40 | 1920x1080 | 36.52 / 38.45 | 27.33 / 33.19 ms | 26.9 / 27.1 ms |
| 60 | 1920x1080 | 36.50 / 39.58 | 27.40 / 33.14 ms | 26.9 / 27.1 ms |
| 30 | 1280x720 | 29.90 / 29.95 | 33.40 / 33.52 ms | 18.2 / 18.2 ms |
| 40 | 1280x720 | 39.90 / 39.90 | 25.05 / 25.10 ms | 18.1 / 18.2 ms |
| 60 | 1280x720 | 59.85 / 59.90 | 16.70 / 16.76 ms | 14.9 / 14.9 ms |

- 1920x1080 is **Full resolution** on (recommended), 1280x720 is the option off. With it on, only 30 fps holds at this spot. The phone lowers its GPU clock under a light load, so GPU times of different rows do not compare.
- The load depends on the place: in the Depths, with Full resolution on, 60 held (59.8 fps over 20 minutes) and so did 40 (39.9 fps over 12 minutes). Most of these two runs was a scripted walk.
- In 35 minutes at 30 in the prison and the Depths the total PSS stayed at 2,318 to 2,359 MiB.

## Tested on

Retroid Pocket Nova, Qualcomm QCS8550 (Snapdragon 8 Gen 2 class, Adreno 740), 8 GB RAM, Android 13. Turnip T30 (`26.3.0-T30-1.4.359`) for the first two rows, Turnip 27.0.0-R2 (Mesa 27.0.0-devel `git-2648b2059f`) for the third.

| Build | What ran |
|---|---|
| Test app of 2026-12-25 on Peanuts Native `dev` `4c2f71a9`, with the reader of `data.vfs` below; the earlier `.pnk` `0d0fb139` of this kit (the same rows, other option texts), imported from a file and built on the phone from the `.nup` | Prepare (46 s, 127 shaders, no `[RED]`), then 72 minutes in four starts: about 20 minutes of steered play and scenes, about 39 minutes of a scripted walk, the rest standing. The three caps, the options below, Console mode Docked and Handheld |
| Test app of 2026-12-26 on the same base, with the reader and this profile; `.pnk` `87caf933`, imported from a file (unsigned) and built on the phone | Prepare (127 shaders, tables equal byte for byte), then 132 minutes in six starts: the three of Status and three short ones for the options. Not run with it: the 40 cap, 60 with Full resolution on, and Draw distance High and Very high |
| The same app, `.pnk` and pack, on 27.0.0-R2, 2026-12-26 | 21 short starts for measurements: the wheat field, one spot each in the city and the Depths, scripted walks in the field. 0 crashes, 0 missing shaders. Many of these starts carried test switches or test words that are not in the kit; no long play and no fight |

The `.pnk` are named by the start of their sha256. An unsigned kit takes its options from the app's own list, so these runs show that the options work, not that they are read out of the kit.

## Builds

| Version | Display | `main` | `subsdk0` (`NintendoSDK_movie`) | `sdk` |
|---|---|---|---|---|
| `v131072` | `1.0.2` | `2b2967745a4c4098c199076868f52320` | `507f19d1240d09d00992248e8a0fd77e` | `2d369d9999e3e10e665106f840ffff9b` |

Only the update 1.0.2 was run; the base game (`v0`) is not listed. `subsdk1` is GLSLC, which `main` does not import, so it is not loaded.

## Shaders and Fast Prepare

Nearly all game data is in one RomFS file, `data.vfs` (2.68 GB, 30,463 members), a VFS3 archive in Falcom's layout ([Falcom VFS3 archives without dictionaries](https://github.com/igawa6/peanuts-native/blob/dev/peanuts-docs/reference/shaders.md#falcom-vfs3-archives-without-dictionaries)). An app without that reader finds no shader in this game.

The shaders are its 189 `.shd` members (`nxshader/` with `usershd/`, `custom/` and `custom/hanabi/`), one GLSLC output each: 127 distinct shaders (vertex 68, pixel 59, no compute), 121 from the game's folders and 6 from the engine's, and 68 vertex/pixel pairs. `shader_files.tsv` lists the one file. On a PC the full split reads 187 files in 3 s and the targeted split (`DM_SPLIT_TARGETED=1`) one file in 1 s; both write `shader_map.tsv`, `shader_facts.tsv`, `shader_pairs.tsv` and `pso_pairs.tsv` byte for byte the same.

## Memory

The NPDM declares no system resource (no virtual address memory) and a 39-bit address space. `main` sets a heap (`QueryMemoryInfo`, `SetMemoryHeapSize`). The profile uses the usual partition for such a game (`games/profile_guess.py`): a 4 GB reservation with a 3,328 MB heap region. These are reservation sizes; the physical size is in Status.

## Frame rate

The game paces itself only by the present interval it sets: 2 (30 fps) in the field and in cutscenes, 1 (60 fps) on the title and in menus (18 `nvnWindowSetPresentInterval` sites, for example `main+0x36dee4` and `+0x371f98`). It has no frame limiter of its own and no target-rate variable, so there is no engine value to write and no code to change.

Its clock is the measured time. The frame-end function (`main+0x4a3904`) takes the time since the last frame in whole milliseconds and clamps it to 1 to 100 ms. The field loop (`main+0x28273c`) runs 2 logic ticks of 1/60 s on a 30 fps frame, 1 and 2 in turn at 40, and 1 at 60: 60 ticks a second at each cap. A frame of 39.6 ms or more runs only 1 tick, so the profile does not offer 20 fps (`fps_limit_min 30`).

The profile shows a frame on each refresh of the host's own tick (`present_interval display`) and lets the host's frame limit hold the cap: 30 (the default, the game's own field rate), 40 or 60. Menus and the title then run at the cap instead of their own 60. Game owned keeps the game's own interval.

How the game speed was checked: the same keys walked the same distance at 30, 40 and 60 (the game's own Distance Traveled), and over ten minutes at 60 the game's Play Time ran at 0.999 of real time.

30 fps is the recommended frame rate (`recommend any fps_cap=30`): with the 3D scene at 1920x1080 it held in the prison and in the measured spot of the city, but not in the wheat field (26.7 fps), while 40 and 60 fell to about 36 fps in the prison.

## Resolution

The game shows a 1920x1080 window docked and 1280x720 handheld. Its 3D scene is drawn at 1280x720 docked (960x540 handheld) and scaled up, the HUD and the menus at the window size. The size at `[main+0x77e158/15c]` is stored only at `main+0x485bc0` (mode change) and `+0x4963f0` (start). No dynamic resolution was found in `main`.

**Full resolution** (`DM_YS9_RES_NATIVE`, eight `option_patch` words, applied at the next start, recommended on) draws the 3D scene at the window size in both modes. Off, the game is as shipped. At the spot of Status, at 30 fps:

| Mode | 3D scene | fps | GPU busy p50 / p90 standing still | p90 walking |
|---|---|---|---|---|
| Docked, option on | 1920x1080 | 29.90 | 26.9 / 27.1 ms | 27.7 ms |
| Docked, option off | 1280x720 | 29.90 | 18.2 / 18.2 ms | 18.2 ms |
| Handheld, option on | 1280x720 | 29.90 | 17.5 / 17.5 ms | 17.6 ms |

The docked picture is clearly sharper with the option. At the measured spot in the city it held 29.9 fps (GPU busy 28.3 ms), in the wheat field 26.7 docked and 29.9 handheld. With the option off the wheat field holds 29.9 fps at 30 (27.0.0-R2, GPU busy 26.4 ms); at 60 it gave 35.3 (T30).

The comments above the `recommend` rows in `game.tsv` ("every frame at 33.3 ms", "p90 at most 19.4 ms") are from November, from the prison only, and the GPU time is the uncorrected one of T30. The figures here replace them.

## Graphics options

Applied at the next start (`option_patch` words in [game.tsv](game.tsv)):

- **Draw distance** (Default, High, Very high, Ultra): the level-of-detail base radius 10.0 at its three init sites (`main+0xfd528`, `+0x5261b4`, `+0x37e8f8`) times 1.5, 2 or 3. In the prison Ultra took 27.7 ms of GPU time instead of 26.9 and showed no visible change: there are no long sight lines.
- **Anisotropic 8x**: the sampler setup (`main+0x64bdbc`) asks for at least 8x on every sampler. In the prison 27.5 ms instead of 26.9; no visible change on the floor there.

In the city and in the wheat field, docked, 30, Full resolution on, one run of 40 to 45 s each:

| Option | City (Main Gates): fps, GPU busy p50, draws | Wheat field: fps, GPU busy p50 |
|---|---|---|
| None | 29.9, 28.3 ms, 2,958 | 26.7, 37.0 ms |
| Draw distance Ultra | 29.9, 29.7 ms, 3,075 | 27.6, 35.7 ms |
| Anisotropic 8x | 29.9, 28.5 ms, 2,958 | 26.4, 37.3 ms |

Ultra draws more, but the pictures of these two places show no clear difference. With Anisotropic 8x the paving looks slightly sharper at most. The field rows are too close for a ranking. High and Very high were not run with either `.pnk`.

## Audio

`audio_clock own`: the game steps by measured time, so the audio follower counts the real time between frames and the sound keeps real time also when frames come late ([Sound held 1 % slow in a game on an elapsed-time frame step](../../peanuts-docs/reference/audio.md#sound-held-1--slow-in-a-game-on-an-elapsed-time-frame-step-under-a-cap-android)). In 35 minutes at 30 the sound stayed within 63 ms of the game, in 20 minutes at 60 within 71 ms and in 12 minutes at 40 within 99 ms, with no underrun after the first 10 seconds. Without the row, at the 60 cap in the prison, the sound ran up to 383 ms ahead and then jumped back. In the long play each start had 4 underruns, all in its first seconds. These are figures of the log; nobody has listened yet.

## Open

- Draw distance High and Very high were not run with either `.pnk`.
- Not reached: the open field outside the city, and later chapters.
- The wheat field below 30 fps docked with Full resolution on: the GPU is the limit. On 27.0.0-R2 the wheat and grass take about half of its 35.6 ms (13 draws, 365 thousand vertices); their pixel shader (`00_p`) loops over all point lights for each pixel. The game's own control of the number of lights adds lights above 28 fps and removes them only below 26, so it stays at 10 lights and 27.7 fps. In a test with fewer lights the field held 29.9 fps; that change is not in this kit.
- Memory grows with new areas. Whether a slow leak is part of it needs an hour in one area.
- Nobody has listened to the sound.
- One phone (8 GB) and two Turnip builds only, the long play on T30 alone; Qualcomm's driver was not run.
- The smoke route ends at the title and has not been run by the harness.
- `address_space 39`, as the NPDM declares, and `baseline 3` are not set: neither was tried with this game, which keeps the older default gates until then.
- The base game `v0` was not run.
