# DRAGON BALL XENOVERSE 2 (`010078D000F88000`)
<!-- games table row: sdk=10.4.1 | engine=Dimps (Havok, CRI middleware) -->

Version 1.27.00, SDK 10.4.1, NVN, with Havok and CRI middleware (CRIWARE). Modules `main`, `subsdk0` (GLSLC, Nintendo's shader compiler),
`subsdk1` (the movie library, NintendoSDK_movie) and `sdk`.

## Status

Work in progress. Character creation, the hub and the first battles play on one phone, with two app changes that Peanuts Native `dev` a046ee3ef
does not have. Nothing past the start of the game has been played.

- **EMZ files:** without a reader the build stops with these tables, because 4,051 of the 8,014 shaders are not found (Shaders).
- **Friends presence:** the game aborts (Result `0x2a2`, `main+0x9499c8`) when `nn::friends::UserPresence` `Initialize` or `Commit` fails, and
  a046ee3ef fails both. The run below had them succeed and send nothing.

## Tested on

- vivo iPA2693 (SM8850, Adreno 840, 16 GB), Android 17, Turnip Gen8 patched V41, 2026-12-23, a046ee3ef with both app changes: title screen, menus,
  character creation, the hub and tutorial battles in two runs of about 9 and 13 minutes with a controller, no crash. About 59 fps on the title
  screen, 30 fps after it (the game sets present interval 2), GPU 4 to 10 ms a frame. Dialogue shows, and a save loaded after a restart. Memory
  footprint up to 2.8 GB.
- The same phone, driver and app, 2026-12-24, from an empty save, about 12 minutes with the screen being recorded: title screen, character
  creation, the hub and a tutorial battle, no crash. Input, video and log of this run are for the smoke route.
- On a Windows PC, with Peanuts Native `dev` a046ee3ef: the rewriter finished the four modules with no `[RED]` line.
- On the same PC, with a046ee3ef and a local EMZ reader added to its `packer/shader_split.py`: the full pack
  (`scripts/pack_android.py`) finished. All 8,014 shaders translated: 11,495 SPIR-V modules, every one valid for
  `spirv-val --target-env vulkan1.3`, in a library of 67.6 MB.

## Builds

1.27.00, `main` build `0aacee913887baa0ae9996e5e504f9c5`. No other version is registered or was looked at. The dump was already merged with its
update and does not name the update's number: `v2686976` in `game.tsv` is the next one after 1.26.01 (`v2621440`), not read from the game.

## Files

- RomFS: 14 CRI CPK archives, 16.0 GB. `data.cpk` (75,532 files) and `data2.cpk` (73,667 files, the `romfs_marker`) hold the game's data, the
  others movies, music and small patches.

## Shaders

- 8,014 shaders: 6,204 pixel, 1,802 vertex and 8 compute. 3,963 are in `main`, and 4,051 are first found in EMZ files under `data/adam_shader`
  in `data.cpk` and `data2.cpk`.
- **EMZ** is Dimps' compressed file: `#EMZ`, the CRC32 and the length of the data, the offset of the stream (0x10), then one raw deflate stream.
  The data of the ten shader files is an `#EMB` archive of BNSH files. All 13 EMZ files of the dump decompress to the length and CRC32 their
  headers name.
- Without an EMZ reader the full split finds the 3,963 shaders of `main` only, 284 vertex shaders among them. A kit with those tables would build,
  with half of the game's shaders missing, so this kit has the whole tables and the build stops instead.
- The full split took 913 s and the targeted split (`DM_SPLIT_TARGETED=1`, 10 entries of the two archives) 7 s. Their `shader_map.tsv`,
  `shader_facts.tsv`, `shader_pairs.tsv` and `pso_pairs.tsv` match byte for byte.
- The add-ons were not part of the split. No file in their CPK archives is an EMZ file or has "shader" in its name; their CRILAYLA files were not
  decoded.

## Memory

`mem_reserve` and `mem_alias` are the survey's guess, a heap region of 3,328 MB; `mem_stack` and `app_pool` are the defaults.
`mem_used` is 112 MB: the rewritten modules take 108 MB, and with the default 64 MB `SetMemoryHeapSize` failed and the game aborted at boot. With it the heap is
3.10 GB. `sys_resource` and
`address_space` are what the NPDM declares.

## Graphics

`depth_mode zero`: `main` calls `nvnDeviceSetDepthMode` with near = 0 (`main+0x10d90a4`).

## Stutter

The player noticed much stutter. In the run of 2026-12-24 the log names 36 frames of 100 ms or more, up to 744 ms, and one of them made a
pipeline (0.2 ms). The long ones looked at come at scene changes, with the GPU nearly idle and the game's own threads `0x101f` and `0x1019` busy:
loading, not shader compilation. 401 pipelines of earlier runs were made before the game started; 56 more were made in play, 493 ms in all by the
log's count. A phone without those keys makes them in play: in the first long run (2026-12-23) 7 of the 12 spans of 300 frames with a frame over
100 ms also made pipelines. A prewarm seed would help with that part only.

## Open

- Anything past the first battles, sound and movies by ear and eye, online functions, and Qualcomm's own driver.
- A washed-out picture was the game's own brightness option, not the renderer.
- One `[RED]` line in each run: more than 1,024 shader-code pools live. No effect was seen.
- The dark outlines of characters look broken up in screenshots; not compared with a Switch.
- The two app changes (Status), and the lowest app version this kit works with (`min_app` is the catalog's 0.2.3).
- The frame rate: no key is set, so the game paces itself.
- The 79 add-ons of the dump in play.
- The update's number (Builds).
- The `.pnk` itself, imported and built on a phone.
- No smoke route (`smoke.tsv`).
