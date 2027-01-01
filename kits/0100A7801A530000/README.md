# Disgaea 7: Vows of the Virtueless (`0100A7801A530000`)
<!-- games table row: sdk=19.3.13 | engine=Nmpl engine (renderer in an NRO) -->

Update 1.5.1 (`v458752`), SDK 19.3.13, on NVN. Published by NIS America. The engine is the one of [Village in the Shade](../0100254027E50000/README.md) ("Nmpl"): the NVN renderer is in `NmplDLL.nro`, which `main` loads through `nn::ro` along with `lz4.nro`.

## Status

Plays at 60 fps from a new game through episode 1 and into episode 2, on Turnip and on the system driver (current). The Item World was not reached.

**It needs an app with the reader `reader.nmpl-loose`** (igawa6/peanuts-native#4467). Without it the split finds 1,221 of the 10,368 shaders, and the first battle has no ground and no units.

Two automated runs (an agent over adb) on 2027-01-02, with the kit's `.pnk` imported and built on the phone. The lengths include menus and scenes:

| | Turnip | System driver |
|---|---|---|
| Length | 135 min | 79 min |
| Played | new game to the third stage of episode 2, 8 battles won | episode 2 from that save, 2 more battles won, the Jumbification stage played but not won |
| Frame time p50 / p95 (median window) | 16.66 / 16.81 ms | 16.65 / 16.94 ms |
| Slowest frame, at the start | 315.7 ms | 305.9 ms |
| Frames dropped | 66 of 487,755 | 90 of 283,776 |
| Footprint, peak | 2,809 MiB | 1,570 MiB |
| GPU memory, peak | 1,674 MiB | 1,618 MiB |

- No crash, no missing shader. Game speed 1.00x. The profile has no frame-rate rows.
- Seen to draw correctly: story scenes, battles with 10 own units, geo panels, special skills, Hell Mode, the hub and its shops, the Dark Assembly; Jumbification on the system driver.
- One `[RED]` line on the system driver, while a save loaded: `vk: completion effects: op 7 of 11 has kind 256`. Nothing wrong was seen on screen. It did not come back in 9 more loads on the two drivers (pipeline cache not empty, a newer save).

## Tested on

- AYN Thor (Snapdragon 8 Gen 2, Adreno 740, 12 GB), Android 13, with the Peanuts test app (`dev.nxnative.android.peanutstest`, commit `2e7136daff45`, which has the reader above).
- Turnip 27.0.0-R4 (Mesa 27.0.0-devel, git-da3f9ea9b1, Vulkan 1.4.370).
- The system driver (Qualcomm Adreno Vulkan Driver, build 69e13475cb, Vulkan 1.3.128).

## Builds

| Version | Module | Build ID |
|---|---|---|
| 1.5.1 (`v458752`) | `main` | `f6c2e6984ba1b0583f2d1959920be3aa` |
| | `sdk` | `7bba185a35ee9b4d0af66a4df910a823` |
| | `subsdk0` (NintendoSDK_movie, not loaded) | `ca7f78a09c547c54beac3a33ed6bf364` |

The update carries the whole RomFS. The base game 1.0.0 was not surveyed on its own.

## What it needs

| Setting | Where | Why |
|---|---|---|
| `modules main sdk` | `game.tsv` | checked against the import tables of `main`, `NmplDLL.nro` and `lz4.nro`: none takes a symbol that only `subsdk0` has |
| `address_space 39`, `sys_resource 0x0` | `game.tsv` | what the NPDM declares |
| `mem_reserve 0x100000000`, `mem_alias 0x10000000` | `game.tsv` | the survey's guess (`games/profile_guess.py`), and it held in every run: the game sets a 3.11 GB heap once, inside the 3.25 GB heap region. |

## Files and shaders

- RomFS: 1,584 files, 6.80 GB: 22 `FAFULLFS` archives `data/*.dat`, 29 `data/fairy/*.fad`, 4 `data/particle/*.fpd`, 2 `data/*.fxdat`, 1,340 scripts, the two NROs. No Oodle data was seen.
- The shaders are [`NMPL_NVN` records](../../peanuts-docs/reference/shaders.md#nmpl_nvn-shader-records-in-the-nmpl-engine). Records by place: 8,570 in `data/nmplFxShader.fxdat`, 264 in `data/nmplFxShaderPost.fxdat`, 1,193 in `NmplDLL.nro`, 34 in two `FAFULLFS` archives, the rest in the `.fad` and `.fpd` files. Unlike Village in the Shade, most are in loose files and not in archives, so the split needs Peanuts Native's reader `packer/formats/ssr_nmpl.py` in the version that takes `.fxdat`, `.fad` and `.fpd` files (`reader.nmpl-loose`).
- `shader_split.py` found 10,368 unique shaders: 7,205 pixel, 2,892 vertex, 269 compute, 2 geometry. All were translated, and every module is valid for `spirv-val`.
- Fast Prepare: `shader_files.tsv` lists the 30 files a full split found shaders in. On the Windows PC the full split took 26 s and the targeted split 2 s, and the four tables match byte for byte.

## Open

- The cause of the `[RED]` line above.
- The footprint rises slowly during play on both drivers; the cause was not looked for.
- The Item World.
- The sound by ear on a build with this kit.
- A build from scratch on a phone with this kit: 10,158 of the shaders were reused from an earlier build.
- There is no smoke route (`smoke.tsv`) yet.
- Add-on content, and the base game without the update.
