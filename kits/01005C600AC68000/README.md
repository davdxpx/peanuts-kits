# Valkyria Chronicles 4 (`01005C600AC68000`)
<!-- games table row: sdk=4.5.0 | engine=Sega's Fenrir engine, CRIWARE -->

Base game 1.0.0 (v0), SDK 4.5.0. Sega's Fenrir engine on NVN, with CRIWARE (CPK archive, USM movies through NintendoSDK_movie). Modules `main`, `subsdk0` and `sdk`.

## Status

**This profile needs a shader reader that no released app has yet.** The game keeps nearly all its shaders in a package format of its own (HSPK). igawa6/peanuts-native#2617 adds the reader (`ssr_hspk.py`, `ssr_nsgz_main.py`). An app without it finds no shaders for this game and cannot prepare it.

Every run below used a test app that had this reader:

- 2026-12-10 and 2026-12-11, packs made on a PC, the phone's panel set to 60 Hz: builds fa3d003c (the first boots), 8252d18e (the plays by hand) and 6f3b30db (the smoke route).
- 2026-12-24, the panel at 120 Hz: build 7ccc4d8f, which is `dev` 23a3e5f3 with igawa6/peanuts-native#2617 and this profile. It ran the smoke route with a pack made on a PC, and once more with a pack that the phone made from the kit's `.pnk` file (see From the kit file). With that same pack it then ran a long scripted play from New Game (see Long scripted play). Nobody has played this build by hand.

1.0.0 boots on a Retroid Pocket Nova with Turnip 27.0.0-R2 and with Qualcomm's own driver (676.53) through the intro movie, the title, New Game, the opening movie and the briefing to the first player control in the first battle's tutorial (Action Mode), at the game's own 30 fps. From boot to that point the log has 0 "not in the shader library" lines and the host dumped no new shader (`DM_NVN_SHDUMP`), on both drivers. No crash, no `[RED]` line, no device lost.

A real play on Turnip 27.0.0-R2 with a fresh pipeline cache and the phone's own pad: a new game (Normal) through the opening, the prologue battle and a second battle, both played to the end and won. 44 minutes in the frame loop, about 21 to 28 minutes of them in 3D battle scenes. 0 "not in the shader library" lines, no crash, no `[RED]` line, no device lost.

On Qualcomm's own driver a shorter play from a save (about 8.5 minutes in the second battle after the map load) held the same 30 fps with the same zero error counts.

These two plays ran on build 8252d18e, before the branch was rebased onto a newer `dev` (1dddd521). The profile files and the shader library are the same in that build and in the rebased build 6f3b30db. The rebased build ran the smoke route on both drivers (see Tested on).

## From the kit file

On 2026-12-24 the `.pnk` of kit 1.0.0 (sha256 `0cd1fb9dcc29141ea176d866e0dfc5db248d8e3625d7a22571c9e068e4b5311f`) was imported on the Retroid Pocket Nova as an unsigned kit. The app was a test build of 7ccc4d8f made without this game's profile: before the import the game's page said "Not Supported Yet". The other test APK of that build, used for the smoke route, does hold the profile.

- Prepare on the phone took 65.5 s (one measurement): 6,870 shaders translated, none failed, all 7,193 modules valid for `spirv-val`, and the library is byte-identical to the one made on the PC. The phone read 1 of the 27,458 entries of `FEN_0000.CPK`, the one that `shader_map.tsv` names, and its tables are the profile's, byte for byte. A full scan has not run on a phone.
- The pack's `pnk.tsv` names the kit: `peanuts/01005c600ac68000 1.0.0`, content digest `3da8481dfc8952790ca639d6964a7786e245ba9376c26fb96791e66f157d3279`.
- The smoke route then ran on Turnip 27.0.0-R2 to the first briefing, started with the app's control command (one start, cold cache): frame 11,657 at 395 s, 30.05 fps, frame time p50/p95 33.3/36.7 ms, footprint peak 1,300 MiB; 12 of 12 add-ons mounted, 0 shaders not in the library, 0 `[RED]` lines, no crash, no device lost.
- The long scripted play used this pack too, on both drivers (see below).

## Long scripted play

On 2026-12-24 build 7ccc4d8f, with the pack made from the `.pnk`, was played from New Game for 264 minutes in the frame loop. This was a scripted play, driven step by step through the app's control file. It was not play by hand, and nobody judged the sound, the feel of the controls or the game speed.

- Time: 4 starts (161, 43, 23 and 37 minutes). Input was sent or a scene was watched for about 177 of the 264 minutes; the game ran idle for the rest. About 126 minutes were in the battles' 3D view, idle time included. That figure is an estimate from the pictures taken during the play.
- Battles won: the prologue's "Engagement at Milt" (three times), chapter 1's "Siege of the Castle", and "Team Building" from the add-on story "A United Front with Squad 7".
- Also seen: the story up to chapter 2's "Artillery Support" (that battle was not played), the headquarters (Command Room, Training Field, R&D), saves and loads in battle, and a first turn in the add-on story "Advance Ops".

| | Turnip 27.0.0-R2 | Qualcomm (driver build 69e13475cb) |
|---|---|---|
| Starts, time in the frame loop | 3, 241 min | 1, 23 min |
| Battles | the three above | part of "Team Building" only: started and won on Turnip |
| fps (per part of the play) | 29.8 to 29.9 | 29.8 to 29.9 |
| Frame time, median / p95 | 33.4 / 35.9 to 36.7 ms | 33.4 / 35.8 ms |
| 5 s windows under 29 fps | 18 of 2,893 | 4 of 275 |
| Longest frame after start-up | 245 ms (a load) | 242 ms (a load) |
| Footprint peak | 1,432 MiB | 1,173 MiB |

- Every start: 12 of 12 add-ons mounted, 0 shaders not in the library, 0 `[RED]` lines, no crash, no device lost.
- In the longest start (161 min) the footprint stayed between 1,412 and 1,426 MiB for the last 73 minutes.
- Saves made on one driver loaded on the other, both ways.
- The start on Qualcomm's driver needed two screen taps, sent over adb, to pass the "Turnip recommended" sheet.

## Tested on

- Retroid Pocket Nova (QCS8550, Adreno 740, 8 GB; the log says 7.0 GiB RAM, Android 13 / SDK 33). Console mode: the default (Docked) in every run; the game draws 1280x720.
- Turnip 27.0.0-R2 (Mesa 27.0.0-devel git-2648b2059f, driver ID 18), build 8252d18e (before the rebase), fresh pipeline cache, the 12 add-ons given to the game (`aoc: reporting 12 add-on contents`), the phone's own buttons and sticks (no `DM_CTL` press in the log). A new game through two battles played to the end, 43.9 minutes in the frame loop. Over the 39 minutes after the opening movie:
  - 29.9 fps median (the slowest 5 s window 28.3 fps);
  - frame time p50 33.4 ms, p95 36.3 ms (median of 300-frame windows); the slowest frame 173 ms, at a battle map load;
  - frame interval p99 median 38.1 ms; GPU busy p90 median 8.7 ms, at most 14.8 ms (up to 2,010 draws a frame);
  - 342 graphics pipelines, 0 failed;
  - memory footprint peak 1,397 MiB, late in the second battle;
  - no frame over 500 ms after the boot (one 1,063 ms frame at frame 25, the boot load).
- Same phone, Qualcomm's own driver (Adreno Vulkan driver build 69e13475cb, compiler E031.41.03.47, 676.53, driver ID 8), build 8252d18e (before the rebase), fresh pipeline cache, the 12 add-ons, the phone's own pad. The game started on a save made on Turnip and played the second battle for about 8.5 minutes after the map load:
  - 29.9 fps median (the slowest 5 s window 28.4 fps);
  - frame time p50 33.4 ms, p95 36.0 ms; the slowest frame 158 ms, at the map load;
  - GPU busy p90 median 9.8 ms, at most 15.2 ms;
  - 159 graphics pipelines, 0 failed;
  - memory footprint peak 1,121 MiB.
- Boot to the first player control in the first battle's tutorial, presses through `DM_CTL`, build fa3d003c, no add-ons, fresh pipeline cache: Turnip 737 s (29.9 fps median, frame interval p99 median 38.4 ms, slowest frame 132.8 ms, 205 graphics pipelines, 0 failed, footprint peak 1,324 MiB); Qualcomm 528 s (29.9 fps median, p99 median 38.7 ms, slowest frame 133.5 ms, 123 pipelines, 0 failed, footprint peak 1,070 MiB).
- Smoke route (`smoke.tsv`) on the rebased build 6f3b30db, the 12 add-ons, a new save (an empty save folder, `android_save new`):
  - Turnip 27.0.0-R2: `device_smoke.py` with the same APK as baseline and candidate, runs A (cold cache) and B (warm), 400 s each: PASS; frame 11,997 / 11,994, 29.9 fps, frame time p50/p95 33.4/36.0 ms and 33.4/36.2 ms, footprint peak 1,301 / 1,284 MiB; 0 shaders not in the library.
  - Qualcomm 676.53: the same route (the same empty save folder and the same presses), started outside `device_smoke.py`, with taps sent over adb ("Play anyway"), cold cache. `device_smoke.py` cannot start this run: the app shows a "Turnip recommended" sheet for the system driver, and the control door's `play` stops there. Frame 11,653 at 395 s, 30.0 fps, frame time p50/p95 33.4/35.8 ms, footprint peak 1,050 MiB; 0 shaders not in the library.
  - Both drivers: 12 of 12 add-ons mounted, 0 `[RED]` lines, no crash, no device lost.
- Smoke route on build 7ccc4d8f, a pack made on a PC, the 12 add-ons, a new save, the panel at 119.8 Hz (measured in the log):
  - Turnip 27.0.0-R2: `device_smoke.py` with the same APK as baseline and candidate, runs A (cold cache) and B (warm), 400 s each: PASS; frame 12,014 / 11,987, 29.9 fps, frame time p50/p95 33.4/36.2 ms and 33.3/36.5 ms, footprint peak 1,304 / 1,281 MiB; 0 shaders not in the library.
  - Qualcomm (driver build 69e13475cb): the same route started outside `device_smoke.py`, with taps sent over adb ("Play anyway"), cold cache. Frame 11,649 at 395 s, 30.0 fps, frame time p50/p95 33.4/35.8 ms, footprint peak 1,051 MiB; 0 shaders not in the library.
  - Both drivers: 12 of 12 add-ons mounted, 0 `[RED]` lines, no crash, no device lost.

## Builds

| Version | Display | `main` build ID | `subsdk0` build ID | `sdk` build ID |
|---|---|---|---|---|
| v0 (base) | 1.0.0 | `3758602aa47add37a4a44b2ec770adce` | `73f98f5f7a34d4c520bda7c1a19cd9bd` | `d95547528dcd684e2813ec83d338a472` |

## What it needs

| Setting | Where | Why |
|---|---|---|
| `address_space 39` | `game.tsv` | The NPDM declares a 39-bit address space (flags byte 0x07). |
| `mem_reserve`, `mem_alias` | `game.tsv` | The survey's values (`games/profile_guess.py`). The runs above used them with no memory fault; they are not sized from a measurement. |
| `sys_resource 0x0` | `game.tsv` | The NPDM declares no system resource memory. |
| `baseline 1` | `game.tsv` | The default-gate epoch the runs above used. The newer defaults (epochs 2 and 3) are not tried with this game. |

## Frame rate

Game owned: the game sets its present interval to 2 itself (log: `the game sets present interval 1 → 2 (from main+0x64c2f8)`) and presents at 30 fps on both drivers. The profile has no frame-rate row. The host's 60 fps present cap is not applied: `present cap 60 fps not applied: this main has neither a frame step nor an engine frame limit the host writes that fixes the rate, so the game's own present interval stays`.

At 30 fps (Turnip, 39 minutes past the opening movie): frame time median 33.4 ms, p95 36.3 ms, slowest 173 ms (a map load). Qualcomm: median 33.4 ms, p95 36.0 ms, slowest 158 ms (a map load). Game speed: the log shows 30.0 game frames a second; the player judged camera turns, movement and cutscenes as normal speed on both drivers (by feel, not timed).

## Files and shaders

- RomFS: `FEN_0000.CPK` (11.45 GB, 27,458 entries, most CRILAYLA-compressed) and three small CPKs.
- `shader_split.py`: 6,870 shaders (3,435 vertex, 3,435 pixel), 0 `[RED]` lines: 6,712 in `FENRIR_SHADER_NEW_NX64_.HSG` (an HSPK package; each shader is an NSGZ blob, a gzip stream of one BNSH file; `ssr_hspk.py`) and 158 in `main` (the same NSGZ blobs; `ssr_nsgz_main.py`). 3,593 vertex / pixel pairs: 3,356 from the package's technique tables, 79 neighbour pairs in `main`, plus a pixel cover for `main`'s vertex shaders. `shader_files.tsv`: `FEN_0000.CPK`.
- The full split from the dump took 379 s on the PC (J=8). The targeted split (`DM_SPLIT_TARGETED=1`) took 2 s; its four tables match the full split's byte for byte.
- The pack translated all 6,870 shaders; `spirv-val` passed every module (7,193); library 49.1 MB.
- The 12 add-ons hold one CPK each with no shaders (every entry decoded: no NSGZ, HSPK or BNSH).

## Open

- Known issue: with the 12 add-ons, 1 boot of 20 stopped on the first "Now Loading" screen (Qualcomm's own driver, cold cache, build 8252d18e). The game mounted 10 of the 12 add-ons and then did nothing more. Stop the game and start it again: the next boots were normal. By build: 1 of 9 on 8252d18e, 0 of 3 on 6f3b30db, 0 of 8 on 7ccc4d8f. By driver: 1 of 7 on Qualcomm's own, 0 of 13 on Turnip. That is too few to say that newer builds do not have it. The cause is not known.
- Seen once in the long scripted play (Turnip): in an enemy phase, a unit close to the camera was drawn with a very low-detail model. Later enemy phases showed the full model. The cause is not known, and it was not compared with a Switch.
- At one spot in the add-on battle "Team Building" the unit in control is not drawn until it moves. This repeats with the same steps from the same save, on both drivers. The cause is not known, and it was not compared with a Switch.
- Handheld mode: not played with this profile. Only the default Console mode (Docked) ran.
- The add-ons: the game reports and mounts all 12. Two add-on stories were opened and one of their battles was won. What the other add-ons bring was not checked.
- Game speed: judged by feel, not timed.
- Qualcomm's own driver: about 8.5 minutes of play by hand and 23 minutes of scripted play, less than on Turnip. No battle was played from start to end on it.
- 60 fps: not offered (a later change).
- Build 7ccc4d8f and the pack made from the `.pnk`: scripted runs only. Play by hand on them: not done.
- Chapter 2's battles and everything after them, and sleep and wake: not covered by the long scripted play.
- A signed kit, and the app's kit feed: not tried.
- Memory keys under `# guess`: the runs above did not measure them.
- The neighbour pairs in `main`: inferred from the order the game first used its shaders. In 44 minutes of play by hand and 264 minutes of scripted play no shader was missing; later chapters are not checked.
