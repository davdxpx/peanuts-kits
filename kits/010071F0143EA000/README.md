# Fire Emblem Warriors: Three Hopes (`010071F0143EA000`)
<!-- games table row: sdk=12.3.7 | engine=Koei Tecmo's KTGL -->

Version 1.0.2, SDK 12.3.7. Koei Tecmo's KTGL engine on NVN. Modules `main`, `subsdk0` (the movie library, NintendoSDK_movie) and `sdk`; the
`sdk` and `subsdk0` builds are the same as [Fire Emblem Engage](../0100A6301214E000/README.md)'s.

## Status

Boots and plays on one Android phone with Turnip (two runs, below). The early story was played, not the whole game. On a first start
without a prewarm seed, parts of the characters are missing in the first 3D scenes while their pipelines are made; with a seed recorded
from play they draw right (Shaders).

## Tested on

- vivo iPA2693 (Snapdragon SM8850, Adreno 840, 15.2 GiB, Android 17 / SDK 37), Turnip `Turnip_Gen8_patched_V41` (Mesa 27.0.0-devel
  git-da3f9ea9b1), 2026-12-23, a test APK of Peanuts Native `dev` 1cce6793 with this profile and the pack made on the PC, 60 fps cap:
  - Run 1, no pipeline cache and no seed: 253,800 frames, 713 graphics and 24 compute pipelines, none failed. Frame time p50 16.68 ms,
    p95 20.59 ms over the last 300 frames; footprint 3,556 MiB. The game wrote its saves.
  - Run 2, no pipeline cache, with the seed of run 1: 4,800 frames, to the first character scenes. Frame time p50 16.85 ms, p95 19.82 ms
    over the last 300 frames; footprint 3,132 MiB.
  - The fourth frame of a start took 15.1 s and 20.8 s, nearly all of it the game's own thread working.
- On a Windows PC, with Peanuts Native `dev` 1cce6793: the three modules were rewritten with no `[RED]` line. The full pack
  (`scripts/pack_android.py`) finished in 4,608 s with all 63,902 shaders translated; the shader library is 2,266 MB.
  All 88,535 SPIR-V modules are valid for `spirv-val --target-env vulkan1.3`.

## Builds

1.0.2, `main` build `f62a7d41caac7d6d22d5e1384cee3720`. No other version is registered or was looked at. The dump was already merged with
its update and does not say the update's number: `v131072` follows from the display version (1.0.2 as the second update) and was not read
from a package.

## Files

- RomFS: 1,770 files, 13.4 GB. The newer RDB of
  [ROMANCE OF THE THREE KINGDOMS 8 REMAKE](../0100C2A01A730000/README.md): 1,417 `PDRK` `.fdata` files of `IDRK` entries and 28
  `data/*.file` under `File/CMN/Asset/FDataPackage/Master`, with `.rdb` / `.rdx` indexes. Beside it, 300 WebM movies and 19 LINKDATA `.BIN` files.

## Shaders

- 63,902 shaders: 58,808 pixel, 4,794 vertex, 298 compute and 2 geometry, all GLSLC outputs. 63,767 are in two `.fdata` files
  (`0x38f972af`, `0x52482d03`) and 135 in `main`.
- `main` imports no `glslcCompile` and holds no GLSL source, so none is compiled at run time.
- The vertex shaders are programs of one stage, so each is paired with one cover pixel shader. `pso_pairs.tsv` and `pso_manifest.tsv` have
  only their headers. None of the 61 vertex / pixel pairs the log of run 1 names was in `shader_pairs.tsv`, so the real pairs have to
  come from play.
- **Characters with missing parts on a first start:** with background pipelines (the default), a draw waits for its pipeline and is skipped
  until then. Run 1 skipped 13,412 draws, about 8,800 of them between frames 32,400 and 34,500, where the 3D scenes start. With a seed of
  that run's 428 pipeline keys (`DM_PROFILE_SEED`), run 2 made all 428 in 27.6 s from the start, skipped no draw, made none on the frame
  path, and the characters looked right. The seed covers only what run 1 reached.
- The full split took 35 s and the targeted split (`DM_SPLIT_TARGETED=1`, those two files) 34 s; their `shader_map.tsv`,
  `shader_facts.tsv`, `shader_pairs.tsv` and `pso_pairs.tsv` match byte for byte.

## Memory

- `mem_reserve` and `mem_alias` are the survey's guess, and `mem_stack` and `app_pool` are the defaults. `sys_resource` and `address_space`
  are what the NPDM declares.
- No `mem_used` row: the three rewritten modules take about 60 MB, which the default 64 MB covers.
  [Age of Calamity](../01002B00111A2000/README.md), with 66.6 MB, needed one to boot. If this game stops at `SetHeapSize`, look there first.

## Open

- Qualcomm's own driver, other phones, and the game past its early story.
- The prewarm seed: the maintainers make it from the attached `vk_pipelines.keys`. A longer run would cover more.
- `[RED] vk: texture ID … beyond the table`, once in each run (65545, 65862), and in run 1 `indirect draws of quads or a line loop read their
  record on the CPU at replay`. No fault in the picture was tied to them; the cause was not looked for.
- The `.pnk` itself, imported and built on a phone.
- No frame-rate rows: how the game steps its updates was not looked at. Age of Calamity steps by a fixed amount for each update, so a cap
  above the game's own needs that check first.
- The add-on content (`010071F0143EB001`) was not looked at.
- No smoke route (`smoke.tsv`) was recorded.
