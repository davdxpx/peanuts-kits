# DOOM (`0100416004C00000`)

Update 1.4.1 (`v327680`), SDK 6.4.0, NVN 53.313. id Tech 6 engine with Wwise audio and Bink (`.bik`/`.bk2`) videos. Modules: `main`, `sdk`, `rtld`, 0-byte `subsdk0`.

## App requirement

- **Minimum app:** `0.3.0` (`needs = ["shaders.idtech6-ser"]`). Requires the id Tech 6 `\x05SER` shader archive reader (`crates/shader-split/src/extract/idtech6.rs`, `packer/formats/ssr_idtech6.py`).
- **Sync wait fix:** Also requires `nvnSyncWait` returning `NVN_SYNC_WAIT_RESULT_FAILED` (`3`) on never-fenced syncs regardless of timeout. After `igawa6/peanuts-native#2503` / `#4062` changed `timeout == 0` polls to return `TIMEOUT_EXPIRED` (`2`), DOOM 1.4.1 hung on boot inside its startup spin loops (`main+0x1c06de0`, `main+0x1c3e3b4`).

## Status

Plays on Android with 0 skipped draws and 0 missing shaders.

- **Turnip (`Turnip_Gen8_V39-patched`, `driverID` 18) on `core-v2` `.pnk` `1.0.0` (2027-01-01):** 11.0 min (`19,187` frames, `26` dropped / 0.14%), unsigned test kit (30 fps cap only; `fpslocker` stripped by unsigned-kit policy). `29.3 / 29.9 / 32.6` fps (min / median / max), frame time p50 `33.44 ms` / p95 `33.95 ms` (worst `722.55 ms` during initial load), `3,215 MiB` peak process footprint (`3,182 MiB` median), `1,313 MiB` peak GPU memory, thermal `0`, 0 crashes, **1x `[RED]` line**: `vk: primitive restart at index 0xffff in a triangle list drawn indirectly, which Vulkan does not restart here: not restarted`.
- **Earlier pre-kit `dev` runs (2026-12-08, `igawa6/peanuts-native#1339`):**
  - **Turnip (`Turnip_Gen8_V39-patched`, `driverID` 18):** 11.0 min (`36,556` frames), normal 1:1 game speed at both caps. At **30 fps** default cap: median `29.9 fps` (`29.9-30.1` steady). At **60 fps** cap: median `60.7 fps`, frame time p50 `16.48 ms` / p95 `16.56 ms` (worst `7,907.7 ms` during level load). Peak memory: `3,549 MiB` process footprint (`3,501 MiB` median), `1,775 MiB` GPU memory.
  - **Qualcomm system driver (`V@0800.72`, `driverID` 8):** 2.8 min (`8,371` frames), normal 1:1 game speed at both caps. At **30 fps** default cap: `29.7-30.1 fps` (median `29.9 fps`). At **60 fps** cap: median `57.9 fps` (`60.7 fps` max), overall frame time p50 `16.49 ms` / p95 `19.9 ms` (worst `1,321.8 ms` during level load). Peak memory: `2,441 MiB` process footprint (`2,366 MiB` median), `1,746 MiB` GPU memory.

## Tested on

- **Device:** AYN Odin 3 (`ayn Odin3`, Snapdragon 8 Elite / Adreno 830, 16 GB / 14.8 GiB usable RAM, Android 15 / SDK 35)
- **Build:** `1.4.1 (v327680)`, baseline shader library (`863` shaders / `1,189` modules)
- **Drivers:** `Turnip_Gen8_V39-patched` (`Mesa 27.0.0-devel`, `vk.api 1.4.367`, `driverID` 18), `Turnip_Gen8_V41_patched` (`Mesa 27.0.0-devel`, `vk.api 1.4.370`, `driverID` 18; `core-v2` boot), and Qualcomm system driver (`V@0800.72`, `driverID` 8; `core-v2` boot and earlier `dev` 30/60 fps run)

## Builds

| Version | Module | Build ID |
|---|---|---|
| 1.4.1 (v327680) | `main` | `c638a0730217792b1ceaecf0d635f410` |
| 1.4.1 (v327680) | `sdk` | `e29be8ad6778527aa248310d0c71a8a5` |

## What it needs

| Setting | Where | Why |
|---|---|---|
| `mem_reserve 0x100000000`, `mem_alias 0x10000000`, `mem_used 0x5800000` | `game.tsv` | `main` sets a heap up to pool minus 64 MB minus 42 MB bss |
| `sys_resource 0x0` | `game.tsv` | NPDM declares no system resource |
| `baseline 3` (`engine_baseline = 3`) | `game.tsv`, `kit.toml` | Verified epoch 1–3 Vulkan default gates on AYN Odin 3 (`Turnip_Gen8_V39-patched`, 2027-01-02): `DM_VK_REUP_SAME` skipped `4,096` redundant texture re-uploads (`899.0 MB`) in ~2 min at 40 fps (`4.60 -> 4.30 W` median, `0` new `[RED]` lines) |
| `audio_clock own` | `game.tsv` | `com_adaptiveTick` steps by elapsed time (clamped to `[15 Hz, cap]`); real-time audio pacing tightened 40 fps drift range from `-75..+160 ms` to `-68..+49 ms` |
| `option DM_VK_CS_IMG_ALIAS` (`recommend any`, `igawa6/peanuts-native#982`) | `game.tsv` | `computedeferredcomposite_cs` reads `serial 2` via `R32_UINT` while writing it via `B10G11R11`; reading from a scratch copy prevents Adreno per-wave read-write bloom flashes |
| `option DM_VK_LRZ_TOUCH` (`recommend driver.id=8`, `igawa6/peanuts-native#1145`) | `game.tsv` | Qualcomm's system driver (`driverID` 8) leaves stale LRZ bins across depth-buffer switches, causing 8x8 blocky corruption on world geometry and weapons |
| `option DM_VK_DLOOP_KEEP` (`recommend driver.id=8`, `igawa6/peanuts-native#1318`) | `game.tsv` | Qualcomm's system driver (`driverID` 8) lacks `VK_EXT_attachment_feedback_loop_layout`, so Pre-Z depth-sampling draws split into 1-draw passes without `DM_VK_DLOOP_KEEP=1` |

No game-specific rewriter patches are needed.

## Files and shaders

- Shaders live in `base/gameresources_003.patch` (`\x05SER` `.index`/`.pindex` + `.patch` `.sb` GLSLC outputs), extracted by `packer/formats/ssr_idtech6.py` (`shader_split.py`; `crates/shader-split/src/extract/idtech6.rs` on `core-v2`).
- 863 shaders: 262 vertex, 560 pixel, 6 geometry, 35 compute; 584 variation pairs; 35 compute answers (`1,189` SPIR-V modules in `dmsh_vk.lib`).
- **Fast Prepare ([`shaders/base/shader_files.tsv`](shaders/base/shader_files.tsv)):** The [targeted shader split](../../peanuts-docs/development/android/SHADERS.md#targeted-split) scans `1` of `343` RomFS files (`base/gameresources_003.patch`) on `1.4.1`. On a PC against the `.nup`, the Python full split took `26.23 s`, the targeted split took `0.75 s`, and the `core-v2` Rust full split took `0.43 s`; all four generated tables (`shader_map.tsv`, `shader_facts.tsv`, `shader_pairs.tsv`, `pso_pairs.tsv`) match byte for byte.

## Frame rate

- **Default 30 fps (`fps_limit 30`, `fps_limit_min 30`), with `30`, `40`, `45`, `60`, and `90` fps caps (`fps_limit_max 90`, `fps_modes 30,40,45,60,90`) via `fpslocker` rows** (adapted from [masagrator's FPSLocker Warehouse config](https://github.com/masagrator/FPSLocker-Warehouse/blob/v4/SaltySD/plugins/FPSLocker/patches/0100416004C00000/C638A0730217792B.yaml) with every BSS offset verified in `main`'s `.rela.dyn`): `com_adaptiveTick=1` (`@0x66b1560`), `com_adaptiveTickMinHz=15` (`@0x66b3eb8`), `com_adaptiveTickMaxHz` (`@0x66b3f50`/`+4`), dynamic resolution budgets `rs_raiseMilliseconds` (`@0x593e9ec`, `0.966x`) and `rs_dropMilliseconds` (`@0x593e954`, `0.99x`), and `flag_cap_u8` at `@0x7377d64` (`0:30`) so fixed-speed scripted scenes (cutscenes, imp deaths, Praetor suit, Bink intro) lock back to 30 fps while normal gameplay runs up to 90 fps with live switching and no code patches.
- **120 fps is excluded:** on the AYN Odin 3 sweep below (2027-01-02, `Turnip_Gen8_V39-patched`, `DM_FPSLOCKER` env override on `core-v2` with a 120 Hz panel mode), **40, 45, 60, and 90 fps** all locked with 0.23%–0.51% dropped frames, while **120 fps** averaged `104.9 fps` median (`9.63%` dropped, GPU clock floor pegged at 100%, `12.8–15.0 W`).

| Target | Game FPS med | Frame time p50 / p95 | Dropped frames | GPU busy p50 / p90 | Power med / max | Peak footprint |
|---:|---:|---:|---:|---:|---:|---:|
| **40 fps** | `40.0` | `25.00 / 25.08 ms` | `50 / 9,890` (`0.51%`) | `6.70 / 7.00 ms` | `4.60 / 6.9 W` | `3,126 MiB` |
| **45 fps** | `45.0` | `22.22 / 22.28 ms` | `43 / 9,590` (`0.45%`) | `6.50 / 7.00 ms` | `5.00 / 8.3 W` | `3,128 MiB` |
| **60 fps** | `59.8` | `16.72 / 16.75 ms` | `34 / 14,984` (`0.23%`) | `12.50 / 13.80 ms` | `7.60 / 10.9 W` | `3,146 MiB` |
| **90 fps** | `90.0` | `11.11 / 11.21 ms` | `60 / 14,690` (`0.41%`) | `8.95 / 10.05 ms` | `10.65 / 14.4 W` | `3,147 MiB` |
| **120 fps** *(excluded)* | `104.9` | `8.24 / 8.73 ms` | `1,617 / 16,786` (`9.63%`) | `7.40 / 8.50 ms` | `12.80 / 15.0 W` | `3,121 MiB` |

## Found on this game

- [Simultaneous depth-read and depth-write draws splitting Pre-Z into 1-draw passes (Android)](../../peanuts-docs/reference/rendering.md#simultaneous-depth-read-and-depth-write-draws-splitting-pre-z-into-1-draw-passes-android) (`igawa6/peanuts-native#1318`): Pre-Z geometry shaders (`38d8127afde928b3`, `ffdce93f088cbe5c`, `e174c6bd26026776`) sample the active `1280x720` depth buffer while writing depth, previously triggering `R.dread` pass splits after every draw (`467 -> 63` passes / `40.4 -> 60.7 fps` on Qualcomm); `DM_VK_DLOOP_KEEP=1` keeps the pass open on Qualcomm (`driverID` 8).
- [Stale LRZ bins across depth-buffer switches on Qualcomm's driver (Android)](../../peanuts-docs/reference/rendering.md#stale-lrz-bins-across-depth-buffer-switches-on-qualcomms-driver-android) (`igawa6/peanuts-native#1145`): caused 8x8 / 8x4 blocky artifacts across world geometry and weapon on Qualcomm's system driver until `DM_VK_LRZ_TOUCH=1` (switch-only flush) was enabled for `driverID` 8.
- [Cross-format in-place compute storage image aliasing (Android)](../../peanuts-docs/reference/rendering.md#cross-format-in-place-compute-storage-image-aliasing-android) (`igawa6/peanuts-native#982`): `computedeferredcomposite_cs` (`7376789d2f755269`) reads `serial 2` (`B10G11R11`) via `R32_UINT` (`binding 7`) while writing `serial 2` via `B10G11R11` (`binding 8`), causing `8x4` wave/tile corruption (`65024` white/green bloom flashes) on Adreno until reading from a cached copy (`DM_VK_CS_IMG_ALIAS=1`).
- **Packed 32-bit float formats bound as integer storage images (`DM_VK_UBWC_RAWVIEW`, `06756fbf`, `igawa6/peanuts-native#1933`):** `computedeferredcomposite_cs` reads the `1280x720` `VK_FORMAT_B10G11R11_UFLOAT_PACK32` HDR target through an `R32_UINT` storage image view; without uncompressed raw views, binding 7 was left unbound and the 3D scene rendered too dark on both drivers. Raw views are now on by default for every game (`igawa6/peanuts-native#1933`).
- [Primitive restart enabled on non-strip and non-fan topologies](../../peanuts-docs/reference/rendering.md#primitive-restart-enabled-on-non-strip-and-non-fan-topologies) (`igawa6/peanuts-native#1143`): id Tech 6 leaves NVN primitive restart index `0xffff` set across `TRIANGLE_LIST` draws. In `core-v2`, an indirect triangle-list draw with restart index `0xffff` logs one `[RED]` line (`not restarted`) without crashing.
- [Single-lane subgroup rewrite leaving subgroup capabilities on geometry stages](../../peanuts-docs/reference/shaders.md#single-lane-subgroup-rewrite-leaving-subgroup-capabilities-on-geometry-stages) (`igawa6/peanuts-native#1142`): caused Qualcomm Pre-Z geometry-shader indirect draws to produce `0/32` non-zero counts, and GS passthrough linking duplicated existing `Location` inputs.
- [Unfenced `nvnSyncWait` returning timeout on early spin](../../peanuts-docs/reference/nvn-objects.md#unfenced-nvnsyncwait-returning-timeout-on-early-spin) (`igawa6/peanuts-native#1144`, `igawa6/peanuts-native#2503`, `igawa6/peanuts-native#4062`): DOOM polls never-fenced syncs with `timeout = 0` in loops checking `res == TIMEOUT_EXPIRED` (`main+0x1c06de0`, `main+0x1c3e3b4`), so returning `TIMEOUT_EXPIRED` for `timeout = 0` hung on boot; returning `NVN_SYNC_WAIT_RESULT_FAILED` (`3`) regardless of timeout matches Switch NVN hardware and satisfies both DOOM and Little Nightmares II (`main+0x4114360`).

## Open

- **Bink intro videos (`Boot_Sequence.bik`):** Visual tearing can appear during intro playback while initial loading and background asset streaming run, though the decoded video frames themselves are whole.
- **Qualcomm 60 fps cap:** Outdoor/heavy scenes can dip below 60 fps on the system driver (`57.9 fps` median in the 2.8 min run, `19.9 ms` p95 frame time).
- **Turnip on Adreno 830:** Verified with `Turnip_Gen8_V39-patched` (and `Turnip_Gen8_V41_patched` boot); Adreno 830 (Gen8) requires a Gen8 Turnip build rather than `27.0.0-R2`.
- **Large joystick deadzone feel:** The host's default 10% deadzone (`DM_PAD_DEADZONE=0.1` in `engine/host/android/input_android.c`) stacks with DOOM's own large internal radial deadzone, leaving a wide zone where small stick tilts do not register. Under **Settings > Advanced > Input**, lowering `DM_PAD_DEADZONE` (e.g., `0.02` or `0` on Hall-effect sticks) and setting `DM_PAD_ANTI_DEADZONE` (e.g., `0.30`, `igawa6/peanuts-native#1055`) compensates for the game's internal deadzone.
