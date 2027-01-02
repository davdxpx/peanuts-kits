# Mario Strikers: Battle League (`010019401051C000`)

Switch update 1.3.2 (`v393216`) uses Next Level Games' engine on NVN, Havok physics, Wwise audio (`wwiseaudio/*.pck`), and Nintendo SDK 13.3.0 (`NintendoSDK_movie`, NEX/Pia). The profile loads `main`, `subsdk0` (`NintendoSDK_movie`), and `sdk`.

Requires the Next Level Games v4/zstd `.dict`/`.patch` shader reader (`packer/formats/ssr_nlg.py`) in `igawa6/peanuts-native`.

## Status

Built on-device from the unsigned `.pnk` kit in Devnuts (`0.1-bringup`, `3194b7cdfab9` with the NLG v4 `ssr_nlg.py` reader) and played for 10.8 minutes (`650.0 s` across 130 five-second pace windows; `655.6 s` to the final longframe) from a cold pipeline cache. Menus and match transitions run at 30 fps and matches run locked at 60 fps (59.7 fps median; 29.7–60.0 fps across 130 pace windows, 28.8–61.5 fps across 44 log-digest readings).

| Counted frames | Pace windows | Dropped | Median window p50 / p95 (worst) | GPU busy p50 / p90 | Peak footprint / GPU memory | Thermal readings |
|---:|---:|---:|---|---|---|---|
| 32,684 | 130 × 5.0 s | 5,600 | 16.75 / 19.36 ms (158.71 ms) | 5.60 / 6.10 ms | 2,742 / 1,259 MiB | 0 / 0 / 0 |

The worst frame time (`158.71 ms` at frame 23,607 / `466.72 s`) occurred during a mid-run transition with `MapMemory` and cold pipeline activity. Across the full run, GPU busy stayed at a `5.60 / 6.10 ms` p50/p90 median (`0%` GPU clock floor, `575` median draws/frame), `372` pipelines were built (`708` graphics + `3` compute linked/optimized, `0` failed, `369` prewarm keys), and movie playback (`1600×900`) decoded cleanly. On the cold-cache launch, async PSO compilation (`DM_VK_PSO_ASYNC=2`) skipped draws on the first match-start screen (character portraits missing); portraits rendered normally on rematch and on warm relaunch.

## Tested on

- AYN Thor Max with Snapdragon 8 Gen 2 (QCS8550), Adreno 740, 16 GB RAM, and Android 13 (SDK 33).
- Turnip Mesa `27.0.0-devel` (`git-2648b2059f`, `Turnip_A6xx_A7xx_P1-Fix`, driver version `0x6863063`, Vulkan 1.4.367).
- Devnuts `0.1-bringup` (`3194b7cdfab9` + NLG v4 `packer/formats/ssr_nlg.py`), unsigned `.pnk` imported via `Use a kit file…`.

## Builds

| Update | Main build ID | Subsdk0 build ID | SDK build ID |
|---|---|---|---|
| 1.3.2 (`v393216`) | `2e90f0815b1f92a1cbf013b3f4d358f4` | `7e9f31f59e001cf5d9b546ffb233f480` | `7f7710633c020a32018c8715523ebee7` |

The profile uses `depth_mode zero` (confirmed at runtime as `near = 0`), `sys_resource 0x2000000`, `mem_reserve 0x140000000`, `mem_alias 0x118000000`, and a 39-bit address space (`address_space 39`). All 5 `AddressRegionManager` / `AllocateAddressRegion` cuts matched in `sdk.cuts.tsv`.

Full and targeted (`DM_SPLIT_TARGETED=1`) shader splits matched byte for byte across all four tables (`3,230` shaders: `1,247` vertex, `1,971` pixel, `9` geometry, `3` compute; `3,789` variation pairs; sources `init` 3,149, `main` 40, `tutorial` 30, `global` 7, `frontend` 4). All `3,230` shaders translated (`4,617` Vulkan SPIR-V modules) and passed `spirv-val --target-env vulkan1.3`.

## Open

Coverage is limited to update 1.3.2, the device and Turnip driver above, and native game pacing. The Qualcomm system driver, alternate frame-rate caps / stopwatch game-speed checks, and `profile/smoke.tsv` have not yet been recorded.
