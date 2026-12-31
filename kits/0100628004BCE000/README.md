# Nights of Azure 2: Bride of the New Moon (`0100628004BCE000`)
<!-- games table row: sdk=1.6.0 | engine=Gust's engine on Koei Tecmo's KTGL -->

Version 1.0.1, SDK 1.6.0. Gust's engine on Koei Tecmo's KTGL, on NVN. Modules `main`, `subsdk0` (GLSLC, NVN's run-time shader compiler),
`subsdk2` (the movie library, NintendoSDK_movie), `subsdk4` (NintendoSDK_NVN), `subsdk5` (nn::sf) and `sdk`. `subsdk1` (libcurl) and
`subsdk3` (C library) are not loaded: `main` takes nothing from them that the host does not supply.

## Status

Work in progress: in game on one phone, not playable to a standard yet. The opening text, the narration, the movies and the first area run
at 30 fps. In the last run one conversation had an empty text box and no voices, and the menus did not work; neither cause is known. The
kit needs four fixes in the app that are in no release yet ([Fixes it needs](#fixes-it-needs)).

## Tested on

- vivo iPA2693, Snapdragon SM8850 (Adreno 840), 16 GB, Android 17, Turnip Gen8 patched V41 (Mesa 27.0.0-devel), on 2026-12-23. A test build
  of Peanuts Native with the four fixes, from a profile with these tables, not from the `.pnk`. One run of over 12 minutes, movies and
  scenes included, reached player control in the first area without a crash: 30.0 fps on average, 1 % low 23 fps, SoC peak 61 °C.
- Not run: Qualcomm's own driver, the `.pnk` itself, saving and loading.
- On a Windows PC, with Peanuts Native `dev` 1cce6793 and the splitter fix below: the full pack (`scripts/pack_android.py`) finished. The
  six modules were rewritten with no `[RED]` line, and all 796 shaders translated, every module valid for
  `spirv-val --target-env vulkan1.3`.

## Builds

1.0.1, `main` build `81da4f9e1e961ca618b04561f7bbad30`. No other version is registered or was looked at. The dump was already merged with
its update and does not say the update's number: `v65536` follows from the display version (1.0.1 as the first update) and was not read
from a package.

## Files

- RomFS: 4,894 loose files, 6.88 GB, under `MASTER` and `PATCH01`: G1T textures, 159 G1S shader files, `*.elixir.gz` model archives and
  39 MP4 movies.

## Shaders

- 796 shaders in the game's files: 416 pixel, 336 vertex, 42 compute and 2 geometry, all GLSLC outputs. 760 are in the RomFS (KTGL's
  `_S2G3000` containers in the `.g1s` files, and loose `.cpo` / `.fpo` files) and 36 in `main`.
- **The shaders compiled at run time are in the tables.** `main` holds 6 GLSL sources and imports `glslcCompile` from `subsdk0`, as other KTGL
  games do ([Built-in shaders compiled with the game's own GLSLC](../../peanuts-docs/reference/shaders.md#built-in-shaders-compiled-with-the-games-own-glslc)).
  Without them the text boxes were empty from the first scene. The six outputs were captured on the phone (`DM_GLSLC_CAPTURE`) and
  split again as the `/glslc_capture/=runtime` group of `shader_groups`.
- **Needs a splitter fix that is not in Peanuts Native yet.** This SDK's compiler (GLSLC 17.10 and 17.12) stores a control length (+0x20)
  that is short in many compute outputs. For eight of the 42 (two in `HBAO.g1s`, ambient occlusion; six in `main`) the splitter took their
  code from too early: one failed to translate, seven translated from the wrong bytes. `glslc_shaders` in `packer/shader_split.py` now takes
  the section header's length for these versions. The tables here are the fixed splitter's, so an app without the fix finds eight other keys.
- The vertex shaders are programs of one stage, so each is paired with one cover pixel shader. `pso_pairs.tsv` and `pso_manifest.tsv` have
  only their headers.
- The full split took 21 s and the targeted split (`DM_SPLIT_TARGETED=1`) 3 s; their `shader_map.tsv`, `shader_facts.tsv`,
  `shader_pairs.tsv` and `pso_pairs.tsv` match byte for byte.

## Fixes it needs

None of these is in a release of Peanuts Native (0.2.3 or older):

- The splitter fix above, else eight compute shaders are read wrong.
- Audio: the served renderer reports an effect's state. Without it the game freezes at the first narration.
- Movies: the SDK's movie library gets the game's allocator. Without it the first movie crashes.
- Vulkan: indirect quads take their record on the GPU. Without it the particles in the first area lose the GPU.

## Memory

- `mem_reserve` and `mem_alias` are the survey's guess, and `mem_stack` and `app_pool` are the defaults. `sys_resource` and `address_space`
  are what the NPDM declares.
- No `mem_used` row: the six rewritten modules take about 51 MiB, which the default 64 MB covers.

## Open

- **One conversation with an empty text box and no voices**, seen once; other text showed. The log has no error at that time, and the game's
  files on the phone matched the dump by name and size. Next step: a run with `DM_FSLOG`, to see which message and voice files the scene reads.
- **The menus do not work**, as the player reported it; whether they stay closed, open empty or ignore the buttons is not known.
- Reverb and the other sound effects are not mixed by the served audio renderer, so sound may be drier than on the console.
- Qualcomm's own driver, saves, and play past the first area.
- The four fixes in a release of the app, and `min_app` in `kit.toml` raised to that release.
- The SDK is one of the oldest here. [LEGO CITY UNDERCOVER](../010085500130A000/README.md) (SDK 1.3.1) is the nearest that plays; its note
  has what such an SDK needed for sound and movies, the first places to look if this game stops there.
- The `.pnk` itself, imported and built on a phone.
- No frame-rate rows: how the game steps its updates was not looked at.
- The add-on content (seven packages, `0100628004BCF001` to `0100628004BCF008` without `F006`) was not looked at.
- No smoke route (`smoke.tsv`).
