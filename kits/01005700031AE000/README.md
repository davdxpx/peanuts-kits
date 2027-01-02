# Disgaea 5 Complete (`01005700031AE000`)
<!-- games table row: sdk=1.7.1 | engine=Nippon Ichi Software's own engine -->

Update 1.0.4 (`v262144`), SDK 1.7.1, on NVN. Published by NIS America. Nippon Ichi Software's own engine, as [Disgaea 4 Complete+](../0100A9800E9B4000/README.md) (SDK 7.4.0), and not the Nmpl engine of Disgaea 7.

## Status

Plays from a new game through episode 1 to the opening of episode 2, on the system driver and on Turnip (current). Nothing later was played. These runs used a pack made on a PC from this profile, before the kit was made: the kit's `.pnk` itself has not been loaded on a device yet.

**It needs an app with two fixes that no release has:**

- `nv::SetGraphicsAllocator` passed on to the SDK. igawa6/peanuts-native#2248 is open for it; that branch has not been run with this game, the runs used a change of the same kind. Without it the game crashes at its opening movie.
- The end of a PCM16 wave buffer in the host's audio renderer service (igawa6/peanuts-native#4468, open). Without it the music plays twice as fast and jumps.

`kit.toml` does not name them yet: `[abi].needs` takes only names that the app has in its features and that `catalog/features.tsv` lists, and there are none so far. Until then an app without the fixes would take this kit, so it must not be released.

- Seen to draw correctly: the story scenes, the hub and its shops, the opening movie, the battles (units, ground, panels, attack effects, damage numbers, a special attack, the results).
- A save made in the hub loads after the app is started again, and on the other driver.
- The music of the title, the hub and the first battle was measured in captures of the host's output (Resolved): all three on Turnip, the title and the hub on the system driver. A player confirmed the music by ear. Voices and effects were not checked by ear.

| | Turnip | System driver |
|---|---|---|
| Length, title and scenes included | 99 min | 33 min |
| Played | a new game, the whole opening movie, the hub, maps 1 to 5 of Blood Parch (the fifth fought, not cleared) | maps 1 and 5 (cleared), map 4 (entered), the end of episode 1, the opening of episode 2 |
| Frame time p50 / p95 (median window) | 16.66 / 17.03 ms | 16.66 / 17.02 ms |
| Slowest frame | 226 ms | 98 ms |
| Frames dropped | 59 of 356,988, 48 of them in the first 3,000 | 22 of 117,588 |
| Memory footprint, lowest / median / highest | 2,413 / 2,615 / 2,646 MiB | 1,439 / 1,486 / 1,513 MiB |
| GPU memory, highest | 1,747 MiB | 1,726 MiB |
| Crashes, missing shaders, failed pipelines | none | none |

Both hold the app's default 60 fps cap; the profile has no frame-rate rows. The game draws 1280x720. The game's own play time runs at 1.00 times the clock in the hub, in battle and in the movie. Earlier and shorter runs (45 minutes on the system driver, 14 on Turnip) had single frames of 387 and 450 ms, and a later one on Turnip (12 minutes) three of 420 to 752 ms at scene changes.

## Tested on

- AYN Thor (Snapdragon 8 Gen 2, Adreno 740, 12 GB), Android 13. The runs of the table, on 2027-01-02, were driven over adb by an agent, and nobody heard the sound in them.
- A test app built from commit `3086b5186177` of Peanuts Native's `dev` with both fixes as uncommitted changes, and a pack built on a Windows PC from the `.nup`. The logs name only the commit. Later runs the same day had both fixes as commits (`abba87eb9b88` in the logs, with a byte-identical `libnxhost.so`): 15 minutes on Turnip and 8 on the system driver, with the opening movie to its end on both and no crash.
- Turnip 27.0.0-R4 (Mesa 27.0.0-devel, git-da3f9ea9b1, Vulkan 1.4.370).
- The system driver (Qualcomm Adreno Vulkan Driver, build 69e13475cb, Vulkan 1.3.128).

## Builds

| Version | Module | Build ID |
|---|---|---|
| 1.0.4 (`v262144`) | `main` | `cc9abdfa887f316d12fd963e9179cb7b` |
| | `subsdk0` (NintendoSDK_NVN) | `94961ef6ab576dd094f9c108e6a0f6f2` |
| | `subsdk1` (`nn::vi`, `nn::sf`) | `79a2b23a1b8772fdd6a2bd7317ea1fa0` |
| | `subsdk2` (NintendoSDK_libcurl) | `ff25661ada3996273198b2a08dd2a337` |
| | `subsdk3` (GLSLC) | `9216d186124767ab6fcbaf066cc195de` |
| | `subsdk4` (NintendoSDK_movie) | `f7a7de249fae913e1762f74b65ab321a` |
| | `sdk` | `75aa20bb0048b998c88b70e293b5e9ca` |

The update carries the whole RomFS. The base game was not surveyed on its own.

## What it needs

| Setting | Where | Why |
|---|---|---|
| `modules main subsdk0 subsdk1 subsdk2 subsdk3 subsdk4 sdk` | `game.tsv` | `main` imports from every one of them: 4, 8, 12, 8 and 14 symbols that only that `subsdk` has |
| `address_space 39`, `sys_resource 0x0` | `game.tsv` | what the NPDM declares |
| `mem_reserve 0xf0000000`, `mem_alias 0x10000000` | `game.tsv` | the survey's values (`games/profile_guess.py`); they held in every run, with no `SetHeapSize OOM`. `main` (`main+0x48f858`) sets a heap of the free memory `nn::os::QueryMemoryInfo` reports, rounded down to 2 MB. By the numbers that is `0xbfe00000`, 2 MB under the `0xc0000000` heap region |

`mem_used` keeps its default: the rewritten modules without `main`'s bss fit in 64 MB (`profile_guess.py` `mem_used`).

## Files and shaders

- RomFS: 21 files, 6.23 GB: 18 `NISPACK` archives and two plain tables (`.dat`), and one movie (`.mp4`). `NISPACK` is a 16-byte header (`NISPACK`, u32 at `+0xc` the entry count), then 44-byte entries (a 32-byte name, u32 offset, u32 size, u32 time). The `.lzs` members are compressed with the engine's own byte-pair LZ (`dat` or `pac`, u32 unpacked size, u32 packed size, u32 escape byte), and the unpacked data is often a `NISPACK` again. No Oodle data was seen.
- The shaders are 7 BNSH files in `main`, each a vertex and a pixel shader: 14 shaders. `main` names seven shader classes: `NoProcessShader`, `DefaultShader`, `AnimeShader`, `Anime2Shader`, `LightingShader`, `FrameCaptureShader`, `Yuv2RgbShader`.
- No RomFS file holds a shader. That was checked apart from `shader_split.py`, which does not read `NISPACK` or `.lzs`: a scan of every file, every archive member and all 2,552 `.lzs` members unpacked (13.4 GB of data) for the signatures of control sections, code areas, GLSLC outputs, BNSH, BAHS, FSHA and NMPL records, and for GLSL source. Its only hits were three single 4-byte matches at unaligned offsets, two in animations and one in a voice file, with no shader around them. The same scan of the eight code modules finds the same 7 BNSH files, 14 control sections and 14 code areas in `main` and none elsewhere.
- `main` links `glslcCompile`, but no GLSL source is in `main` or in the RomFS, so no shader compiled at run time is expected. None was missing in any run.
- All 14 were translated, and all 16 modules are valid for `spirv-val`.
- Fast Prepare: no RomFS file holds a shader, so `shader_files.tsv` lists none. On the Windows PC the full split took 31 s and the targeted split 1 s, and the four tables match byte for byte.

## Open

- Everything past the opening of episode 2: the Item World (locked at this point of the story), larger maps, later movies. Add-on content, and the base game without the update.
- The kit's `.pnk`, imported and built on a phone by an app that has both fixes.
- Single long frames. On Turnip six of 138 to 226 ms came after the first 30 seconds, the last one 41 minutes in; on the system driver up to 95 ms. In those looked at, the replay thread is busy the whole time, without new pipelines or uploads. The cause is not known.
- On Turnip the memory footprint is about 1 GB higher than on the system driver, and it rises slowly: 2,584 MiB at 28 minutes, 2,641 at 99. The cause is not known.
- The heap region has about 2 MB to spare by calculation. If a log has `SetHeapSize OOM`, it is too small. `mem_reserve` and `mem_alias` are the survey's guess.
- `[RED]` lines seen on every run, with no effect found: `SVC 0x15` (a placeholder that returns success) once, and an NVN address lookup of `nvnDeviceWaitForError` twice.
- The sound output had 4 underruns in the first 2,000 callbacks of a run and none after. This `sdk` has only the client of `audren:u`, as in [LEGO CITY UNDERCOVER](../010085500130A000/README.md), so the host's own renderer service plays the sound ([An SDK with no renderer of its own](../../peanuts-docs/reference/audio.md#an-sdk-with-no-renderer-of-its-own)).
- There is no smoke route (`smoke.tsv`) yet, and no `baseline` row, so the game keeps the old default of every default gate.

## Resolved

- **Crash at the opening movie** (fixed in the app, above). `SIGSEGV`, a write to address 0 at `subsdk0+0x73b80` (the constructor of `android::RefBase`), under `AMessage`, `NuCachedSource2::readAt`, `MPEG4Extractor` and `movie::NnExtractor::SetDataSource`, called from `main+0x1ea348`. SDK 1's movie player takes its objects from `NvOsAlloc`. The game gives that allocator its callbacks with `nv::SetGraphicsAllocator`, which the host only recorded. NvOs then asked `nn::os::AllocateMemoryBlock`, and the game had already taken the whole memory heap.
- **The music twice as fast, with jumps** (fixed in the app, above). The music is stereo Opus (48 kHz, 20 ms packets), decoded by the game into four PCM16 wave buffers of up to 640 ms (`main+0x1ed724`), and in 40 ms pieces after its loop (`main+0x1eda48`). Each buffer's size field is 2 bytes a frame, half of the stereo data (`main+0x1edc60`, `main+0x1edcac`), and the host stopped at the size. One-shot effects and the movie's sound give their whole size (`main+0x1edd5c`, `main+0x1ee850`). With the fix, captures on Turnip (`DM_AUDIO_DUMP`) aligned with the game's own tracks run at 1.000000 times the speed with no jump: 244 s in the hub, through the loop twice, and 86 s at the title. In the first battle it was the same where the music could be matched under voices and effects (73 % of 150 s). On the system driver 180 s in the hub and 120 s at the title gave the same.
