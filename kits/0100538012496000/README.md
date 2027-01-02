# Grindstone (`0100538012496000`)
<!-- games table row: sdk=14.3.0 | engine=Unity 2021.3.8f1 IL2CPP | comment=60 fps Tier B verified on AYN Thor (Adreno 740, Turnip_A6xx_A7xx_P1-Fix) -->

Update 1.1.36 (`0100538012496800`, v1703936) over the base game, SDK 14.3.0. Unity 2021.3.8f1 IL2CPP on NVN. Modules `main` (`55256d2f9eec453eba2b1671b4da5808`), `subsdk0` (`NintendoSDK_movie`), and `sdk` (`2aef2cffb104ee7c9e212fd2f4c731e9`).

## Shaders

- Full shader split covers 867 shaders and 391 pairs.
- Targeted split reads 3 of 770 RomFS files listed in `shaders/base/shader_files.tsv`.

## What it needs

| Setting | Where | Why |
|---|---|---|
| `sys_resource 0x1000000` | [`profile/game.tsv`](profile/game.tsv) | NPDM declares 16 MiB of system resource (virtual address memory) |
| `address_space 39` | `profile/game.tsv` | NPDM declares a 39-bit address space |
| `mem_reserve 0x140000000`, `mem_alias 0x118000000` | `profile/game.tsv` | Initial 5 GiB block with large alias region |
| `depth_mode zero` | `profile/game.tsv` | Matched from frame 1 on device |
| `shader_groups /Data/=data` | `profile/game.tsv` | Unity shaders live under `Data/` |

## Provenance

- Verified on **Devnuts 0.1-bringup** built from `igawa6/peanuts-native` `dev` (`3086b5186177`) with core rewriter PR [`igawa6/peanuts-native#4103`](https://github.com/igawa6/peanuts-native/pull/4103) (not a published release `.pnk`).
- Device test recorded in [`tests.toml`](tests.toml).

## On-device verification (Tier B)

Tested 2026-12-28 on AYN Thor (Snapdragon 8 Gen 2 / Adreno 740, Android 13 / SDK 33) with `Turnip_A6xx_A7xx_P1-Fix` (Mesa 27.0.0-devel `git-2648b2059f`):

- **Duration:** 634.33 s (10.57 min wall clock); 125 pace windows totaling 627.4 s (including two 6.1 s windows alongside 5.0 s windows). Brief intro H.264/AAC movie stopped cleanly; over 10 min of active gameplay.
- **Frames:** 36,888 counted (37,074 presented), 83 dropped (0.22%), 0 `[RED]` lines.
- **FPS:** median 59.8 fps (pace windows: 42.8 / 59.8 / 60.0 fps; `log_digest` 42 readings: 11.3 / 59.8 / 62.9 fps).
- **Frame times:** medians of 123 300-frame window percentiles — p50 16.75 ms (16.64–16.87 ms), p95 18.87 ms (18.24–31.39 ms); worst 1448.6 ms at frame 27739 (474.86 s, level/scene transition reading 0.7 MB on CPU, GPU 1.8 ms).
- **GPU busy:** whole-run median across 125 pace windows — p50 1.80 ms (0.0–2.7 ms), p90 1.90 ms (0.0–2.7 ms).
- **Memory & thermals:** footprint 1325 / 2156 / 2284 MiB; GPU memory 464 / 1303 / 1401 MiB; thermal 0 / 0 / 0.
- **Depth mode:** `depth_mode zero` matched from frame 1.
- **Pipelines:** 41 graphics + 56 compute (0 failed), 76 cached, 21 keys in `vk_pipelines.keys` (5,568 bytes), 7 async compiles (26 draws skipped waiting, longest 21 ms), 64 give-backs (393 ms copy, 14 ms GPU wait).
- **Audio & video:** FMOD 2-ch 48 kHz (34/35 callback windows with 0 underruns); 1080p H.264 AVC + AAC intro movie decoded cleanly.

## Untested

- Other GPU drivers (only `Turnip_A6xx_A7xx_P1-Fix` was tested).
- Stopwatch game-speed check.
- `smoke.tsv` automated smoke route.
- Published release `.pnk` install (verified via Devnuts `0.1-bringup` on `3086b5186177` + [`igawa6/peanuts-native#4103`](https://github.com/igawa6/peanuts-native/pull/4103)).
