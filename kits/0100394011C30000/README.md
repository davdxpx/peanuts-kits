# Scott Pilgrim vs. The World: The Game (`0100394011C30000`)
<!-- games table row: build=v196608 | sdk=10.6 | engine=Onyx (Ubisoft), native NVN -->

The Complete Edition, update v196608 over the base game. Ubisoft's Onyx engine, native NVN, SDK 10.6. Modules `main` and `sdk`; `subsdk0` (GLSLC) is not loaded. The build is named by its package version, because the display version was not in the files this kit was made from.

## Status

Tested on a Galaxy S20 FE (SM-G780G, Adreno 650, Android 13) with Turnip T31v2 and a test app built from Peanuts Native `dev` 15348bac7:

- The intro, the menus, character select, the map and the start of the first level: walking, jumping and attacks. No fight was played.
- 60 fps, median frame time 16.6 to 17.0 ms and p95 about 20 to 21 ms in the level, while the screen was being recorded and the phone was warm. Loads show single long frames, the longest 4.7 s.
- About 0.9 GB of memory during the intro. No crash.

All 34 shaders are converted: 30 from `main`, 4 from `enginedata`.

## Frame rate

The kit leaves the game at its own 60 fps. The game steps once per drawn frame, so a higher cap alone makes it run too fast: at 120 fps Scott walks at 818 to 851 px/s instead of about 415, and his standing animation loops in 0.32 s instead of 0.63 s.

## Open

1. Fights, bosses, later levels, long sessions, co-op and online play.
2. Other GPUs and Qualcomm's own driver.
3. The memory keys are the survey's guesses. They were enough for what was played.
