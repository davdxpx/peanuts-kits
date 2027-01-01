# Theatrhythm Final Bar Line

<!-- games table row: sdk=13.3.5 | engine=Unity 2021.2.19f1 IL2CPP -->

Theatrhythm Final Bar Line for Nintendo Switch, built from the player's own dump. This kit targets update
**1.0.5 (v327680)**; the base game (1.0.0) has not been tested.

## What works

Device-tested on an **AYN Thor** (Adreno 740, Android 13) with **TurnipZ_v0.6.0**:

- Boot to the title screen and **MAIN MENU**.
- The opening movie, menus, and a **DLC song**.
- The **system Vulkan driver** was also reported to boot a stage; no log from that driver is attached yet.
- All **18 add-ons** are recognised. The run log reports `aoc: reporting 18 add-on contents {1,2,…,18}`.
  Add-on content is the player's own and is not part of this kit.
- An **on-device build** in the development app with the local IL2CPP rewriter fix (using the same
  profile and shaders without the patch table) completed in 6 min 49 s: rewrite, shader split,
  shader translation and pack all exited 0. The pack launched from the on-device files and reached
  Series Quests. The first run reached the frame loop at median 59.2 fps, p50 16.86 ms, with no
  `CRASH`, `FATAL` or `[RED]` lines.

## Performance

From the Turnip DLC run:

- median **59.3 fps**, frame time p50 **16.87 ms**, p95 **18.05 ms**
- **15,584** frames presented, **469** dropped
- memory peak about **1.55 GB**, GPU memory 450 MB
- thermal status 0; no `CRASH`, `FATAL`, or `[RED]` lines

## Draft status

This is a draft kit for live app 0.2.3:

- The 0.2.3 rewriter cannot process two terminal `br x18` vtable tail calls in `main`;
  `profile/patches.tsv` carries six cuts that keep their method pointers in x9. The pinned 0.2.3
  rewriter completes `main` with exit 0 using these cuts.
- Live 0.2.3 accepts a kit with `patches.tsv` only when it is signed by an official or
  trusted-creator key. This kit is not signed yet, and the live 0.2.3 signed-kit test is pending.
- The verified on-device run used a development app with the local app-side rewriter fix. It used
  the same profile and shaders without the patch table. A 10-minute-per-driver play test and the
  `tests.toml` reports are still needed.
- `mem_reserve` and `mem_alias` in `profile/game.tsv` still carry values from the provisional survey.
- A full stage completion is not yet recorded.

This README is not part of the `.pnk`. The manifest currently reports the build as `untested`.
