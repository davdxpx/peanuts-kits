# Umamusume: Pretty Derby – Party Dash (`0100F9301B30C000`)
<!-- games table row: sdk=17.5.6 | engine=Arc System Works in-house -->

Version 1.0.5, SDK 17.5.6. Arc System Works' own engine on NVN. Modules `main`, `subsdk0` (the movie library, NintendoSDK_movie) and `sdk`;
the `sdk` and `subsdk0` builds are the same as [Stray](../010075101EF84000/README.md)'s.

## Status

Boots and plays on one Android phone with Turnip (one session, below). **It needs an app fix that is not in a release yet**: without it the
game closes by itself half a second after its start ([Boot](#boot)).

## Tested on

- vivo iPA2693 (Snapdragon SM8850, Adreno 840, 15.2 GiB, Android 17 / SDK 37), Turnip `Turnip_Gen8_patched_V41` (Mesa 27.0.0-devel
  git-da3f9ea9b1), a wireless controller, 2026-12-23, a test APK of Peanuts Native `dev` 1cce6793 with this profile built in and the boot
  fix. The game was built on the phone from the dump (all 355 shaders). The `.pnk` itself was not imported.
- One session of about 12 minutes (42,600 frames), menus, story scenes, loading and movies included, from an empty pipeline cache: 60.1 fps
  median, frame time p50 16.66 ms and p95 19.4 ms (medians of the 300-frame windows), 66 of 42,581 frames dropped, memory peak 1,413 MiB
  (GPU 733 MiB). No `[RED]` line and no crash.
- Seven single frames took 1.6 s to 3.1 s; in the one looked at, nearly all of it was the game's own thread working.
- 61 graphics pipelines, none failed. Four short audio underruns, all at the start.
- H.264 movies with AAC sound decode at 1920x1080. The game went to the background and came back once.
- The game wrote its save (`bbsave.dat`); loading it after a restart was not checked.
- On a Windows PC, with Peanuts Native `dev` d90eb7bf5: the full pack (`scripts/pack_android.py`) finished. The three modules were
  rewritten with no `[RED]` line, and every shader module is valid for `spirv-val --target-env vulkan1.3`.

## Boot

The game asks for `nn::friends::GetPlayHistoryRegistrationKey` right after `nn::account::GetUserId` at its start (`main+0x32364`). On a
failure it shows the error applet and leaves `nnMain`. A console makes that key from local data, with no network; the host made it only while
a co-op node exists. The log of such a start ends in `game asks to show an error (ErrorResultVariant)` and `nnMain returned`. The fix is the
app's (`engine/host/hle_friends.c`), for every game; no kit key works around it.

## Builds

1.0.5, `main` build `ccd6d155ee70019324311cfe9424ec6c`. No other version is registered or was looked at. The dump was already merged with
its update and does not say the update's number: `v327680` follows from the display version (1.0.5 as the fifth update) and was not read
from a package.

## Files

- RomFS: 2,789 loose files, 3.98 GB: 1,658 `.pac` archives (`FPAC`), 358 BNSH shader files, 348 MP4 movies, and JSON tables.

## Shaders

- 355 shaders: 284 pixel and 71 vertex, no compute. All are in the 358 `data/shader/*.bnsh` files, one shader a file; three files repeat
  another's. None is in `main`, which holds no GLSL source; the game has no GLSLC module, so none is compiled at run time.
- The vertex and pixel shaders are in files of their own, so no pair is recorded: `shader_pairs.tsv`, `pso_pairs.tsv`, `shader_facts.tsv`
  and `pso_manifest.tsv` have only their headers. The real pairs have to come from play.
- The `.pac` archives show no BNSH header as they are stored. Entries that may be compressed inside them were not unpacked.
- The full split took 10 s and the targeted split (`DM_SPLIT_TARGETED=1`) 5 s; their `shader_map.tsv`, `shader_facts.tsv`,
  `shader_pairs.tsv` and `pso_pairs.tsv` match byte for byte.

## Memory

- `mem_used` is 70 MB: the three rewritten modules take 65.3 MiB, more than the default 64 MB, and `profile_guess.py` makes 70 MB of that.
  [Age of Calamity](../01002B00111A2000/README.md), with 66.6 MB, did not boot without such a row. This game was not run without it.
- `mem_reserve` and `mem_alias` are the survey's guess, and `mem_stack` and `app_pool` are the defaults. `sys_resource` and `address_space`
  are what the NPDM declares. The game took a heap of 3.14 GB and the session peaked at 1,413 MiB.

## Open

- The boot fix in a release of the app, and `min_app` in `kit.toml` raised to that release.
- Qualcomm's own driver, other phones, and anything past the first 12 minutes.
- Loading a save after a restart.
- The prewarm seed: it can be made from the session's `vk_pipelines.keys`, which is kept outside the kit.
- Online play and local wireless were not tried.
- The `.pnk` itself, imported and built on a phone.
- No frame-rate rows: how the game steps its updates was not looked at.
- Add-on content: the dump has none, and none was looked at.
- No smoke route (`smoke.tsv`): it needs a device run.
