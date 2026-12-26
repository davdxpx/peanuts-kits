# Ys X: Nordics (`0100BAC01E57E000`)
<!-- games table row: sdk=17.5.8 | engine=Nihon Falcom -->

<!-- PEANUTS: Peanuts-only profile (Banana Native has none for this title); Android device runs on a Retroid Pocket Nova -->

Falcom's *Ys X: Nordics* (US release, NIS America), on Falcom's own engine (fdk), SDK `17.5.8`, NVN. The shaders are GLSLC files in `asset/nx/shader` of the RomFS, plus some in `main`. The add-on content has no code and no shaders.

## Status

Played on Android with the Vulkan host, on one phone, with Turnip: boot, the title menus, New Game, the opening up to the Adamas deck, Load, fields, a cave, fights, ship travel, a sea battle, and chapter I up to the start of chapter II. The longest start is 104 minutes at the 60 fps cap. No crash and no device loss in the Turnip runs under Tested on. On Qualcomm's driver one of five runs stopped with a GPU hang while the town Carnac loaded (Open).

Three builds of this kit's `.pnk` were imported, prepared on this phone and played. This page names them by the start of their sha256:

- `14630e29` (2026-12-24), without options: about 3 hours.
- `b0752a94` (2026-12-26), with Draw distance, without Full resolution: every level, and about 16 minutes in one start at Ultra.
- `f35ac35e` (2026-12-26), **this version**, with both options: about 18 minutes in one start with Full resolution on and Draw distance at Ultra, and starts that compare the option on and off.

The older runs under Tested on used test APKs with packs made on a PC and had a Draw distance option on. Only the `f35ac35e` runs marked "on" held the game's 3D resolution at its highest size (Resolution); the other figures at 60 fps are partly from a smaller picture.

Per cap, on the field: a scripted walk with camera turns, 75 s each, Turnip 27.0.0-R2, Draw distance at Very high, Handheld (build `c149a92a`):

| Cap | fps | Frame time median | p95 | Slowest frame | Game speed |
|---|---|---|---|---|---|
| 30 (default) | 29.9 | 33.40 ms | 33.47 ms | 49.8 ms | 61.52 s |
| 40 | 39.9 | 25.05 ms | 25.12 ms | 35.1 ms | 61.12 s (0.994) |
| 60 | 59.9 | 16.70 ms | 16.76 ms | 20.5 ms | 61.00 s (0.992) |

- Game speed: the time of the opening cutscene from the jellyfish shot to the close-up on the Adamas deck, from screenshots about 0.55 s apart, against the time at 30 (33.3 ms frames, the game's own step). The three agree within that sampling.
- 10 min 34 s of play on one field map with fights, cap 60, Turnip 27.0.0-R2 (build `c149a92a`): 59.9 fps, frame time median 16.70 ms, p95 16.76 ms, slowest 38.5 ms; total PSS peak 2.29 GiB; no low-memory kill.
- About 190 minutes with the `.pnk` `14630e29`, driven by an agent, Turnip 27.0.0-R2, Console mode, the game's own draw distance (build `2ee0b865`; about 43 of them idle, about 14 story scenes):

  | Cap | Time | fps | Frame time median | p95 | Slowest frame |
  |---|---|---|---|---|---|
  | 60 | 151 min | 59.8 | 16.70 ms | 16.78 ms | 3.75 s |
  | 40 | 20 min | 39.7 | 25.05 ms | 25.26 ms | 3.71 s |
  | 30 | 20 min | 29.9 | 33.40 ms | 33.69 ms | 346 ms |

  Both frames over 3 s came during story scenes. In the 104-minute start total PSS stayed between 3,160 and 3,190 MiB from minute 33 on.
- Draw distance per level, `.pnk` `b0752a94`, Turnip 27.0.0-R2, standing still for 35 to 40 s at one spot in Carnac and one on the Haagen Highway, one run each (Ultra at 60 twice; the second gave 13.2 / 12.6 ms):

  | Level | Cap | fps | p95, Carnac / field | GPU time median, Carnac / field |
  |---|---|---|---|---|
  | Default | 60 | 59.9 | 16.77 / 16.77 ms | 11.4 / 11.6 ms |
  | High | 60 | 59.9 | 16.76 / 16.77 ms | 12.8 / 11.6 ms |
  | Very high | 60 | 59.9 | 16.73 / 16.77 ms | 12.9 / 12.2 ms |
  | Ultra | 60 | 59.9 | 16.72 / 16.76 ms | 12.5 / 12.5 ms |
  | Ultra | 40 | 39.9 | 25.08 / 25.27 ms | 14.4 / 12.4 ms |
  | Ultra | 30 | 29.9 | 33.64 / 33.69 ms | 14.4 / 12.5 ms |
  | Ultra, Handheld | 60 | 59.9 | 16.73 / 16.76 ms | 10.2 / 8.2 ms |

  The phone raises the GPU clock with the load, which hides part of the cost in Carnac at 60: 550 MHz at Default, mostly 680 at Ultra.
- Play at Ultra, cap 60, `.pnk` `b0752a94`: one start driven by an agent, about 16 minutes from the first load, about 6 of them walking or fighting, with a town, a beach fight, a field, ship travel, a sea battle and story scenes: 59.6 fps, frame time median 16.70 ms, p95 16.76 ms; total PSS 2,973 MiB at the end.
- Full resolution off and on, this `.pnk` (`f35ac35e`), Turnip 27.0.0-R2, cap 60, Draw distance at Ultra, Console mode, one start for each value:

  | Scene | Off | On |
  |---|---|---|
  | Field, after loading, camera untouched | 1600x900 | 1920x1080 |
  | Field, standing still after a camera turn | 1920x1080, 59.9 fps, GPU 12.5 ms | 1920x1080, 59.9 fps, GPU 12.4 ms |
  | Sailing ahead | 1760x990 in 80 % of the reads, 59.9 fps, GPU 13.9 ms | 1920x1080, 59.9 fps, GPU 15.2 ms |
  | Dialogue at sea before the first sea battle, 20 s | 1440x810, 59.9 fps, GPU 12.6 ms | 1920x1080, **51.0 fps**, GPU 18.5 ms |

  GPU times are medians, at 680 MHz in both scenes at sea. The dialogue ran at 50 to 52 fps in all three starts with the option on, also with Draw distance at Default. In Handheld on the field with the option on: 1280x720, 59.9 fps, GPU 8.2 ms.
- Play with this `.pnk` (`f35ac35e`), Full resolution on, Ultra, cap 60, Console mode: one start driven by an agent, about 18 minutes from the first load, about 7.5 of them walking, sailing or fighting: 59.6 fps, frame time median 16.70 ms, p95 16.76 ms, slowest 538 ms; highest total PSS read 2,904 MiB. Fights: 59.1 to 59.3 fps on the beach, 59.8 to 59.9 in the field, 59.9 in a sea battle of 85 s.
- 31 minutes of play on a normal save, cap 60, Turnip T30, empty pipeline cache (build `8a534374`), with fights and about 10 loads or area changes (read from the log): frame time median 16.70 ms, median p95 16.77 ms, worst p95 window 17.08 ms; 52 frames over 41.5 ms, the longest 2.13 s in a load; total PSS peak 3.14 GiB, at the last sample. One `[RED]` line (Open).

## Tested on

Retroid Pocket Nova, Qualcomm QCS8550 (Snapdragon 8 Gen 2 class, Adreno 740), 8 GB RAM (7.0 GiB to Android), Android 13 (SDK 33). The `cd676cc6` and `2ee0b865` runs used the pack Prepare made on the phone. The runs below them used a pack made on Windows by `scripts/pack_android.py`, and this profile as it was at that time, with the Draw distance option at Very high or Ultra.

| Peanuts Native `dev` | Driver | What ran |
|---|---|---|
| Release 0.2.3 (`cd676cc6`, 2026-12-26) with this profile in the app; this `.pnk` (`f35ac35e`), imported unsigned | Turnip 27.0.0-R2, the version named below | Prepare on the phone (3,136 of 3,136 shaders), a start at each Draw distance level at caps 30 and 60 with Full resolution off and on, the table and the 18 minutes above. 24 starts in all. No crash, no `[RED]` line, no shader missing |
| Release 0.2.3 (`cd676cc6`, 2026-12-26) with the profile of its `.pnk` in the app; `.pnk` `b0752a94`, imported unsigned | Turnip 27.0.0-R2, the version named below | Prepare on the phone (3,136 of 3,136 shaders), a start at each Draw distance level at caps 30 and 60, the table and the 16 minutes above, and ten starts that read the resolution the game draws at (Resolution). No crash, no `[RED]` line, no shader missing |
| `2ee0b865` (2026-12-24) with the profile of its `.pnk` in the app; `.pnk` `14630e29`, imported unsigned | Turnip 27.0.0-R2, the version named below | Prepare on the phone (3,136 of 3,136 shaders, 128 s), then about 190 minutes in five starts at caps 60, 40 and 30: New Game to the start of chapter II, with Carnac by day and at night, fields, a cave, bosses, ship travel, a sea battle (cap 40) and a shop. No crash, no shader missing |
| `23a3e5f3` (2026-12-23), with a local test commit: a counter and a live switch for the `d16_pass_end` case (Open) | Turnip 27.0.0-R2 (six starts) and T30 (one start), the versions named below | Scripted, cap 60, Draw distance at Ultra, Console mode: 162,000 frames, about 45 minutes with titles and loading. On 27.0.0-R2 the town Carnac and its beach, a field, the Haagen Highway and the opening on the Adamas deck; on T30 Carnac. 59.7 to 60.5 fps, frame time median 16.70 ms. No crash, no `[RED]` line |
| `c149a92a` (2026-12-13 and 12-14, `baseline 3`) | Turnip 27.0.0-R2 (Mesa 27.0.0-devel `git-2648b2059f`, Vulkan 1.4.367) | The table above, the 10-minute run, and the smoke route (`smoke.tsv`) with `device_smoke.py`: PASS at cap 30 (29.9 fps, p95 33.7 ms) and, with a local copy of the route, at cap 60 (59.9 fps, p95 16.77 ms), Draw distance at Ultra. No `[RED]` and no `[gate]` line, no shader missing |
| `8a534374` (2026-12-09) | Turnip T30 (PurpleVK 26.3.0-devel `git-62ac221a33`) | The 31-minute run at cap 60, and the opening at caps 40 and 60, where sound and game speed were normal to the ear |
| `d5126244` (2026-11-29 and 11-30) | Qualcomm's own: driver version `0x802a4035` (512.676.53), build `69e13475cb`, compiler E031.41.03.47, Vulkan 1.3.128 | Five short runs at cap 30, each the title and Load into Carnac: one, from an empty cache, stopped with a GPU hang while Carnac loaded; the other four walked about 60 s there (Open) |

## Builds

| Version | Display | `main` | `subsdk0` (`NintendoSDK_movie`) | `sdk` |
|---|---|---|---|---|
| `v196608` | `1.0.3` | `c55f6b8aefa54324c8e3debe0912c57c` | `29b829cc3bb8021bbd447c98f71a66f2` | `71b1a025aa30641a53aa4fc53ca742a6` |

Only the update 1.0.3 was tested; the base game (`v0`) is not listed.

## Shaders and Fast Prepare

3,136 shaders after the split (vertex 1,228, pixel 1,867, compute 41; 3,118 from `asset`, 18 from `main`), 41 compute facts, 2,456 vertex/pixel pairs. `shader_files.tsv` lists the 9,039 RomFS files that hold shaders. A targeted split (`DM_SPLIT_TARGETED=1`) wrote `shader_map.tsv`, `shader_facts.tsv`, `shader_pairs.tsv` and `pso_pairs.tsv` byte for byte the same as the full split and the profile.

## Memory

Start-up (`main+0x8c26f0`) sets the heap to the free memory, rounded down to 2 MiB, less `0x42800000`. The application pool (the default, `0xCD500000`) bounds that request at about `0x8AC00000`. Separately, the engine allocator (`main+0x8c65d8`) requests `10 × 0x42800000` = `0x299000000` bytes (10.39 GiB) of address space with `AllocateAddressRegion`; `main+0x8c5290` sets the `0x42800000` block size. The SDK also takes its node area (about 1 GiB) at the start of the alias region. The profile uses the same partition as the Trails in the Sky profiles (same engine): 16 GiB of alias and a 2.25 GiB heap region. These are reservation sizes; the physical peak is in Status.

<!-- PEANUTS begin: Android -->
## Frame rate

The game holds itself to 30 fps. `fdk::Framework` (pointer at `main+0xc50788`) keeps the target rate at `+0x34` and the lowest rate at `+0x30` (both 60 in the constructor). The game writes 30 to `+0x34` and 15 to `+0x30`, and calls the render device's `SetFrameRate(30)` (`main+0x8aa314`), which sets the present interval to 60 / rate (2). Some states use 15 instead of 30 (`main+0x229f50`, `+0x22b41c`).

Unlock (main 1.0.3 only): one reviewed `fpslocker` row writes the frame limit to `Framework+0x34` every frame (`target_i32`). The launcher then presents at interval 1, and the host's frame limiter holds the rate. The choices are 30 (the default, the game's own rate), 40, 60, and Game owned.

The frame step (`main+0x8678b0`) is the measured time, clamped to [1 / `+0x34`, 1 / `+0x30`] seconds, so the game runs on elapsed time. At 60 the game thread often starts a step a few ms after a long one; the floor counted each short step as 16.7 ms, and the game clock ran 1.03 to 1.19 of real time (a probe of the step, on an earlier host). The 40 and 60 caps therefore start a variant of `main` (`patches.tsv`, `variant_cut`) without the floor: the step is the measured time, at most 1/15 s. 30 runs the game's own code. Status has the game speed per cap on build `c149a92a`.

40 fps: on a 120 Hz panel, 40 is three refreshes a frame; on a 60 Hz panel it alternates 16.7 and 33.3 ms.

## Draw distance

Each map's scene file has a Clip block with per-platform ratios. The Switch values (`lod_ratio_nx`, `far_clip_ratio_nx`) are lower than the PS4 ones in many towns and fields, for example 0.5 instead of 1.0 in `mp_t1200` (Carnac) and `mp_t1250`. The scene loader (`main+0x3ddb08`) stores them at scene `+0x734` / `+0x738`.

Characters (NPCs, monsters, mounts and the player) have their own draw distance. The `CBasicChr` far fade (`main+0x244630`) fades a character out beyond a fixed 24 m from the camera target, or 2000 m on the sea map.

Game options › **Draw distance** is one choice (`option_group ysx_draw`). Each tier puts a floor under both Clip ratios and sets the character distance:

| Tier | Clip ratio floor | Characters | Words |
|---|---|---|---|
| Default | as shipped | 24 m | 0 |
| High | 1.0 (the PS4 level): `fmaxnm` at `+0x3de8b4` and `+0x3deedc` | 48 m | 6 |
| Very high | 1.5: also the default constants at `+0x3de87c` and `+0x3deea4`, and the path for scenes without a Clip block at `+0x3de5a4` and `+0x3de5a8` | 72 m, plus bit 17 | 14 |
| Ultra | 2.0: the same words as Very high | 96 m, plus bit 17 | 14 |

Characters: every tier rewrites the four words `+0x244824`, `+0x24482c`, `+0x244830` and `+0x24483c`, so the radius is selected in integer registers. The sea case keeps 2000 m.

Bit 17: Very high and Ultra replace the four `tbnz w,#17` at `+0x760c`, `+0x15bad0`, `+0x1605b0` and `+0x490494` with `nop`. Models whose `LOD_ysx` flags have bit 17 (15 models, among them the Carnac tree `o_m10plt41` and the ship hulls) otherwise skip `lod_ratio`, so their LOD distance did not scale.

The tiers are restart options. The loader checks every expected word before it writes any (log: `selected option code patches: 14 words` at Very high; Full resolution adds 4).

In the runs of `b0752a94`, High brought back far people, a ship, a lamp and a tavern door in Carnac, and no visible change on the Haagen Highway. Very high added crates in Carnac, and rocks, fence and beasts far up the road on the highway. Ultra added a few more people in Carnac.

## Resolution

The game changes its 3D resolution by itself (`main+0x491718` to `+0x491db8`). Its render target stays 1920x1080; the viewport gets smaller, in steps of a twelfth. At most twice a second it compares the GPU time it measures with the frame time of the cap: at 60 fps it goes down from 15.8 ms and up again below 13.3 ms. While the camera stands still it does not go up.

| Console mode | Highest | Lowest, usual / far over budget |
|---|---|---|
| Console | 1920x1080 | 1280x720 / 1120x630 |
| Handheld | 1280x720 | 960x540 / 800x450 |

Read from the running game (`.pnk` `b0752a94`, Default and Ultra, caps 30, 40 and 60), and checked against the viewports of the draws:

- After a save was loaded in the town or on the field, the picture stayed at 1600x900 or 1760x990 (Handheld: 1120x630) until the first turn of the camera, in 11 of 12 loads. After that it was at the highest size, but for short dips in the town while the camera turned.
- At sea at 60 fps, with the ship going ahead, most of the picture time was below 1920x1080: mostly 1760x990, at the lowest 1600x900. In a dialogue at sea it stayed at 1440x810 (`f35ac35e`, option off).

Game options › **Full resolution** (off by default, a restart option) holds the highest size of the console mode. Four words at `+0x491cc4`, `+0x491ce4`, `+0x491cec` and `+0x491cf8` take the applied step from the console mode; the game's own choice goes on without effect. It cannot go above 1920x1080, or 1280x720 in Handheld. Where the GPU has no time left, frames come late in place of a smaller picture. In the running game (`f35ac35e`) every read gave 1920x1080 in Console mode and 1280x720 in Handheld, and so did the viewports of the draws. At 60 fps one dialogue at sea fell to about 51 fps with it (Status).
<!-- PEANUTS end -->

## Open

- Not run: a signed kit in an app. An unsigned kit takes its options from the app's own list, so the runs do not show that the options are read out of the kit.
- Draw distance: High and Very high ran only for the table in Status, one start each. No heavy boss fight was played at Ultra with a `.pnk`. The figures of a level are from this one phone.
- Full resolution: at caps 30 and 40 its cost was not measured (at 30 only starts to the title screen). No fight was compared off and on. No heavy boss fight was played with it. One dialogue at sea does not hold 60 fps with it.
- No `d16_pass_end` row. Up to `c149a92a` the app ended the render pass on Turnip after the depth-only pixel shader `e356305a9fe7e4de` (a shadow-cache stitch shared with the Trails games) for every game; now it does so only for a profile with that row. Two tests (2026-12-23 and 12-24, builds with a live switch) compared both in the running game: a town, a beach, two field maps, the opening deck, a cave, and a pier by day and at night. Shadows looked the same, with no squares or holes. In an inn and a lodge the shader does not run. Limits: one phone; T30 only in Carnac; the cave and the pier standing still; walks were compared by eye, so a flicker of a few frames could be missed. Not compared: bosses, ship battles.
- One phone (8 GB) only; no phone with 12 GB or more.
- Qualcomm's driver, one run of five: `[RED] vk: GPU hang: a submission returned -4 (the device is lost)` at frame 2,892 while Carnac loaded, and the game closed ("The GPU driver stopped responding"). The driver reports no fault details. Two other runs from an empty cache and two with a warm one did not hang, so it looks intermittent; the cause is not known. Use Turnip.
- 40 fps in a scene where a frame misses its refresh: uneven 25 / 33 ms frames are expected on a 120 Hz panel; such a scene was not measured.
- Not checked: voices in the cutscenes past the opening at 40 and 60, sound in the 190 minutes, play past the start of chapter II, the base game `v0`.
- The code has many constants of 1/30 s; not all are reviewed for the 40 and 60 caps.
- `nvnCommandBufferSetControlMemoryCallbackEnabled` is not implemented: one call in the 31-minute run and one in each longer start of 2026-12-24, at the first save page, with no visible effect. `nvnCommandBufferResolveDepthBuffer` is a no-op on the host; no visible error was seen.
