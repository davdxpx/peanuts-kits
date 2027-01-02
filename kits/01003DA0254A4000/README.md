# BlazBlue Entropy Effect X (`01003DA0254A4000`)
<!-- games table row: sdk=19.3.14 | engine=Unity 2022.3.62f3 IL2CPP | comment=PEANUTS -->

Unity `2022.3.62f3` IL2CPP, Nintendo SDK `19.3.14`, NVN, with CRIWARE (`536` `.acb`, `262` `.awb`, `402` `.usm`) and FMOD. `main` imports `NintendoSDK_movie` (`subsdk0`); the host supplies `rtld`.

## Status

**Supported** on Adreno 750 / Turnip T31v2 (`PurpleVK 27.0.0-devel`, Peanuts Native `0.2.3`, commit `60b62eacff3e`). Played 47 minutes on Samsung Galaxy S24 Ultra (`2027-01-02`) with 0 `[RED]` lines, 0 crashes, and clean background/resume handling.

- **On-device build (`v720896`):** `3 min 31 s` total (`120/120` targeted split files, `19,990/19,990` shaders / `22,279` modules / `93.4 MB`, `0` missing shaders).
- **Performance:** `147,360` frames counted (`796` dropped, `0.54%`), `58.9 fps` avg / `60.1 fps` median (`p50 16.65 ms`, `p95 19.64 ms`, `p99 23.89 ms`, `1% low 34 fps`), `3.8 W` avg (`2.7 Wh`), peak SoC `95 C` (thermal `0/1/2`, overlay throttle `green x4`, `yellow x9`, `red x7`).
- **Memory & pipelines:** `824 / 1,833 / 2,589 MiB` RAM footprint, `304 / 703 / 811 MiB` GPU memory, `568` graphics + `98` compute pipelines (`0` failed), `[nvn] depth mode near=0`.
- **Log notes:** `2,252` long frames (worst `288,337 ms` from a `288.2 s` background pause; `370` pool placement / `194` give-back / `23` new-pipeline long frames), `[game-catchup-stall]` perf x62, `[heat-throttle]` perf x7, `[dlc-none]` info x1. Ended cleanly with `[nxlaunch] stopped by the user`.

## Builds

| Version | Display | `main` | `subsdk0` | `sdk` |
|---|---|---|---|---|
| `v720896` | `20250925.31` | `8e48d133673400eb3ef692cfd4eb6a9d` | `b94b22a35b112945c8a43e9c40a93821` | `871fb219c95d507fd5b45f667d51f9c1` |

`control.nacp` raw display version bytes at `0x3060` are `~ion20250925.31` (base `~ion20250819.48`).

## Rewrite

Android rewriter (`packer/patch_nso.py --target android`) exited `0` on all three modules:

- `main` (`105.6 MB` text, `28.9 MB` ro, `15.9 MB` data, `27.3 MB` bss): `0` cuts, `0` obs, `43` spin gates (`patch 1,195,916`, `PATCH_OFF -0x1650000`, `26,159` slot refs).
- `subsdk0` (`3.3 MB` text): `0` cuts, `0` obs, `10` spin gates (`patch 447,792`, `PATCH_OFF 0x690000`, `9,797` slot refs).
- `sdk` (`6.3 MB` text): `2` cuts (function-matched `AddressRegionManager node area 1 GB -> 62 MB`), `5` obs, `3` spin gates, `106` gates total (`patch 701,192`, `PATCH_OFF 0xc70000`, `15,086` slot refs).

## Shaders

Full split of `updates/720896/romfs` (61,602 files, 9.77 GiB; 60,348 `.ab` UnityFS bundles, 18 `.assets`, 4 `.ress`) and `main` exited `0` with 0 `[RED]` lines:

- **19,990 shaders:** `97` compute, `65` geometry, `9,916` pixel, `9,912` vertex.
- **Sources:** `data` `19,979`, `main` `11`.
- **Tables:** `97` compute shader answers, `9,915` variation pairs, `120` files in `shader_files.tsv` (targeted split reads those 120 files instead of all 61,602).

## Open

- Qualcomm system driver has not been tested yet (Adreno 750 / Turnip T31v2 only).
- No public HTTPS log URL attached yet (`supported` tier, not `verified`).
- Check whether `nn::ro` loads any runtime NRO (0 `.nro` / 0 `.nrr` in RomFS).
- Not yet added to `catalog/games.tsv`.
