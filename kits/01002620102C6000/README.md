# BioShock 2 Remastered (`01002620102C6000`)
<!-- games table row: sdk=9.3.1 | engine=Unreal Engine 2.5 (BioShock's branch), Havok, FMOD -->

Update 1.0.2 (`v65536`) over the base game (`v0`). Nintendo SDK 9.3.1, BioShock's own Unreal Engine 2.5 branch on NVN, with Havok physics and FMOD audio. Modules `main` and `sdk`.

## Status

Plays on Android with Turnip on a Retroid Pocket G2, with sound, at a 60 fps cap (`present_interval display`, `fps_limit 60`). The player saw no wrong picture and heard nothing wrong. The game's own rate is 30 fps (present interval 2), and it held that too.

| Cap | Resolution | Play | Mean | Slowest 5 s | Five-second windows, or GPU time |
|---|---|---|---|---|---|
| 60 | 1080p | 26.1 min | 59.4 fps, median 60.0 | 44.6 fps | 271 of 313 windows at 59.5 fps or more |
| 60 | 1080p | 10.3 min, with a boss fight | 59.7 fps | 54.1 fps | 111 of 124 windows at 59.5 fps or more |
| 60 | 1080p | 11.8 min, from the `.pnk` with baseline 3 | 58.0 fps, median 59.9 | 41.3 fps | 102 of 141 windows at 59.5 fps or more; more of it outside |
| 60 | 720p | about 2 min | 59.3 to 60.2 fps | 59.3 fps | GPU 9 to 13 ms a frame |
| Game owned (30) | 1080p and 720p | about 9 min | 30 fps | not taken | GPU 11 to 16 ms at 1080p, 5 to 10 ms at 720p |

At 1080p the large scenes outside in Rapture, with more to draw and more effects, run at 45 to 57 fps: the GPU takes 17 to 21.5 ms a frame there, at its highest clock (950 MHz), against about 12 ms indoors. At 720p the same view holds 60: one spot outside, camera still, about 1,130 draws, gave 49 to 50 fps at 1080p (GPU 19.5 ms) and 60.0 fps at 720p (GPU 13.1 ms) for 30 s. They took about four minutes of the 26.1-minute run: 29 of its 313 windows are under 58 fps.

The cap is marked experimental (`fps_limit_present 1`): the game speed at 60 felt normal in play and was not timed.

## Tested on

On a **Retroid Pocket G2** (SG6275P, Adreno 735, 8 GB RAM, Android 15), performance mode, a local test app at host commit `317d8af8d73a` (Peanuts Native `dev` `1cce6793b` with the `shadercache.nx` reader of igawa6/peanuts-native#3132):

- **Turnip 27.0.0-R2** (driver ID 18), update 1.0.2 (`PN_BUILD_ID 7D171427…`), 1080p, 60 fps cap, 2026-12-22: 96,600 frames, 3,399 graphics pipelines (0 failed), memory peak 3,231 MiB, no `[RED]` line, no crash.
- The same driver and settings, an earlier run: 10.3 minutes of play, ending in a boss fight. Changing between 1080p and 720p in play worked both ways.
- [The smoke route](profile/smoke.tsv), at 720p in the standard performance mode: played once from an empty save with no other input, to frame 10,669 in the first level, at 60 fps there, no `[RED]` line.

On the same device from the kit's own file, 2026-12-23: `01002620102C6000-1.0.0.pnk` (SHA-256 `67d7eeddd2c2bcac429d43f9d4dbe694b1a813a97e8045f66bb33fbd847781f9`), picked by hand in a local test build of Peanuts Native `dev` `a046ee3ef` with igawa6/peanuts-native#3132 merged. The app has no profile of this game; the kit added it.

- Built on the device in 1 min 44 s from the `.nup`, all 20,376 shaders.
- Turnip 27.0.0-R2, performance mode, 60 fps cap, 13.2 minutes with 12.3 of play, from the start of the game into the first parts outside: picture and sound right, no crash, no `[RED]` and no `[gate]` line, no missing shader. 42,389 frames, 1,401 dropped; 3,035 graphics pipelines (0 failed); 5 audio underruns in 798,000 callbacks; memory peak 3,199 MiB.
- The room was at about 30 °C, Android's thermal status 0 in every reading, the battery at 37 °C at the end.
- `baseline 3` was new in this run. It showed no clear change of the frame rate: outside, the GPU is the limit.

## Builds

- `v65536` (`1.0.2`): `main=7d1714279435589c22555da0762f2be0`, `sdk=ad3fdfbd62a5f4b082d385ffe420d440`. The packed version.
- The base game (`v0`) has another `main` (`3953274ef966b6b2fa56f43b18cd91d7`) and is not registered: it was not run.

## Memory

The NPDM declares 0 MB of system resource and a 39-bit address space. `mem_reserve`, `mem_alias` and `mem_used` are guesses that the game boots and plays with.

## Shaders

`shadercache.nx` (version 28, zlib blocks) holds all 20,376 NVN shaders the split finds: 18,281 pixel and 2,095 vertex, no compute. None are in `main` or in the other 643 RomFS files. The reader is igawa6/peanuts-native#3132, by EctoInkDev: without it the split does not find them. They become 22,020 SPIR-V modules, all valid.

[`shader_files.tsv`](shaders/base/shader_files.tsv) names the two `.nx` files. A targeted split reads only those, in 2.0 s on a PC against 19.8 s for all 645 files, and its tables are the full split's, byte for byte.

## Open

- **Reader:** the app needs igawa6/peanuts-native#3132 to find the shaders. `kit.toml` names it in `needs` (`reader.nxcache`), so an app without it does not take this kit. 0.2.3 does not have it. `min_app` is the release after it for now, and changes if the reader comes later. The runs above used a kit file from before these two lines; nothing else in it changed.
- **60 fps:** the game speed was not timed (10 game seconds in 10 s). The large scenes outside do not hold 60 at 1080p; which pass costs the GPU time is not known. Two five-second windows after them (44.6 and 50.3 fps) had the GPU at 8 ms; their cause was not looked for.
- **Memory:** the three guesses above.
- **Title and opening:** one game thread (`0x1005`) keeps the fastest CPU core busy there without a pause, and that core reads 89 to 101 °C (the battery 37 °C). In the first level the thread is not among the six busiest, and the hottest core reads 58 to 77 °C. What the thread waits for was not looked into.
- **Prewarm seed:** not made. The `vk_pipelines.keys` of the 2026-12-23 run is from a fresh cache.
- **Drivers and devices:** Qualcomm's driver and other phones were not run.
- **Import:** the app's own import of the NSPs was not run; the `.nup` was made on a PC.
- **Coverage:** the whole story and the DLC (Minerva's Den) were not played.
- **Other versions:** only 1.0.2 is registered.
