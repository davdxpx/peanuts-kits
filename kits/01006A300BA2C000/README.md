# Umineko no Naku Koro ni Saku - Nekobako to Musou no Koukyoukyoku (`01006A300BA2C000`)
<!-- games table row: build=v0 (base, Japanese release) | sdk=9.3.1 | engine=Entergram shin (NVN) -->

The Japanese base release (v0) of Umineko no Naku Koro ni Saku, titled
うみねこのなく頃に咲 ～猫箱と夢想の交響曲～. No update or DLC was provided. The game uses
Entergram's in-house `shin` engine on NVN with SDK 9.3.1. Its ExeFS load order is `main`,
`subsdk0`, `subsdk1`, `sdk`; both extra modules are NintendoSDK_movie builds. `main` build is
`d350c2bbf87cf0d3094a999851be2099`, `sdk` build is `ad3fdfbd62a5f4b082d385ffe420d440`.

**Status: supported.** The base game was played for 7 minutes on Turnip T30 and 6 minutes on
the Qualcomm system Vulkan driver on an AYN Thor. No crash, FATAL or `[RED]` line appeared in
either finalized log.

## What the profile needs

- No `profile/patches.tsv` is included. A static Android-target rewrite of `main`, `subsdk0`,
  `subsdk1` and `sdk` succeeded with zero code cuts. This is a rewrite result, not a boot result.
- The first Android boot requested `SetHeapSize(0x18000000)`, but the survey alias
  `mem_alias 0x118000000` left only `0x08000000` for the heap region and the game crashed in
  `nninitStartup`. The profile now uses `mem_alias 0x108000000`, giving the requested
  `0x18000000` heap region. Both drivers log `heap 0.38 GB` and play without a crash.
- The remaining memory values are survey values: `mem_reserve 0x140000000`,
  `sys_resource 0x10000000`, `address_space 39`, with the default stack and application pool.
  The NPDM declares 256 MB of system resource and a 39-bit address space; `main` sets a heap.
- Only base game v0 is described. Updates and DLC are not covered.

## Shaders

The RomFS has two files: `copyright.bmp` and an 11.09 GB `data.rom`, an Entergram ROM2 asset
archive. `shader_split.py` read the `.nup` directly and found 60 unique NVN shader blobs in
`main`: 49 pixel and 11 vertex, with 11 vertex/pixel pairs. The tables are in `shaders/base/`.
This matches the engine layout documented by the community `shin` reimplementation: all 53
shader programs are embedded in the executable, and none are in RomFS.

The split's RomFS pass reported `MemoryError` on `data.rom` and left that archive unscanned. The
60 blobs above are therefore the shaders read from `main`, not a byte-complete scan of the ROM2
contents. They match the documented 49 unique pixel and 11 unique vertex layouts, and
`data.rom` is documented as assets and scripts, not shaders.

## What was checked

- The NSZ was unpacked to NSP, imported to a `.nup`, and the `.nup` verified as 8 files and
  10.34 GiB.
- A static Android pack built successfully at 37.5 MiB. All 60 shaders translated (49 pixel and
  11 vertex) and passed `spirv-val` for Vulkan 1.3; the module list reports 61 SPIR-V modules
  because one shader also has a variant. This is an offline translation result, not a device
  rendering result.
- An isolated test APK (`dev.nxnative.android.umineko`, `0.1-bringup`, 19.8 MiB) was built with
  this profile and the fake on-device pack engine. It was installed on the AYN Thor with its own
  keys, six firmware fonts and Turnip T30 package.
- The survey, shader split, Android-target static rewrite, static pack build, both device runs
  and `kitctl check` all pass. `tests.toml` carries one `playable` report for each driver.

## Device runs

Both runs used `dev.nxnative.android.umineko` (`0.2.3-dev`, build `0.1-bringup`, host commit
`3086b5186177`) on an AYN Thor (Adreno 740, Android 13), with the static Android pack built from
this profile. The signed release app and older test apps were not touched.

**Turnip T30, 7 minutes.** User-confirmed play with no observed glitches or issues. The session
report records 59.3 fps average, 1% low 53 fps, 5 stutters and 61 C peak SoC. The final log reaches
stage 8, runs 421 seconds at 59.26 fps average, with frame time p50/p95 16.87/17.03 ms, memory
footprint median/peak 588/616 MiB and GPU memory 269/290 MiB. The driver is PurpleVK 26.3.0-devel
(`git-62ac221a33`), driver ID 18. The log ends at lifecycle background when the app was closed.

**Qualcomm system driver 676.53, 6 minutes.** The user closed the app after playing. The session
report records 59.3 fps average, 1% low 46 fps, 1 stutter and 68 C peak SoC. The final log reaches
stage 8, runs 375 seconds at 59.28 fps average, with frame time p50/p95 16.87/17.04 ms, memory
footprint median/peak 569/591 MiB and GPU memory 288/304 MiB. The log ends at lifecycle background
when the app was closed.

The full logs, generated digests, session reports, screenshots and each driver's
`vk_pipelines.keys` are kept outside the repository for the pull request attachments.

## Open

- The unsigned `.pnk` itself was not installed on the device. Both runs used the isolated test APK
  carrying the same profile and pack; the `.pnk` was packaged and verified locally.
- Only base game v0 was tested. Updates and DLC are not covered.
- The other memory values are survey values; only the heap region was corrected from a measured
  boot request. Longer runs and thermal behavior were not profiled beyond the session reports.
- No display fill, controller layout, compatibility report or prewarm seed was prepared.
- The automatic split could not read `data.rom`; its lack of shaders rests on the engine layout
  for this release, not on a successful scan of that archive.
