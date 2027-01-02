# THEATRHYTHM FINAL BAR LINE (`010081B01777C000`)
<!-- games table row: sdk=13.3.5 | engine=Unity 2021.2.19f1 IL2CPP -->

Update 1.0.5 (`v327680`), main build `5cc7a76ed820cf4c45aa7b935c79307f`, SDK 13.3.5, NVN. The game is Unity 2021.2.19f1 IL2CPP with FMOD and NintendoSDK_movie (`subsdk0`); modules are `main`, `subsdk0` and `sdk`. The update carries the complete game. The `.nup` used for the split also contains all 18 add-ons (`010081B01777D001` to `010081B01777D012`); they add no shaders.

## What the kit needs

- `profile/patches.tsv` has six cuts for main build `5cc7a76e…c79307f`. Two terminal IL2CPP vtable tail calls load the method pointer with `ldp x18, x17, [x17, #0x138]` and end in `br x18` followed by `udf` padding. The 0.2.3 rewriter does not accept that terminal form and stops at `jump table c624e8`. At each site the cuts store the outgoing `x9` stack argument first, load the method pointer into `x9`, and branch through `x9`; the remaining stack stores and the branch target are unchanged.
- Rows in `profile/patches.tsv` change the game's code. Peanuts Native accepts such a table only from a signed kit, so this kit must be signed before the cuts are applied by the app. An unsigned local copy is refused. A general change to the app's terminal tail-call handling would remove the need for these cuts.
- The survey's virtual-memory layout is used: `sys_resource 0x1000000`, `mem_reserve 0x140000000`, `mem_alias 0x118000000`, `mem_stack 0x10000000`, `app_pool 0xCD500000`, `address_space 39`. The NPDM declares 16 MB of system resource and `main` sets a heap.

## Shaders

The full split read the update and all 18 add-on roots (12,203 RomFS files) and found 41,323 unique NVN shaders: 20,634 pixel, 20,630 vertex, 56 compute and 3 geometry. 41,312 come from Unity data and 11 from `main`; there are 20,639 variation pairs. The shader tables are under `shaders/base/`.

## Device runs

**Qualcomm system driver, one DLC song:** On 2027-01-02 (UTC), an unmodified Peanuts Native test build (`0.2.3-dev`, commit `3086b5186177`) built from the same profile and patch tables reached stage 8 on an AYN Thor Pro (Adreno 740, Android 13) with the Qualcomm system Vulkan driver. The user reports playing one DLC song to completion and then closing the app. The log reports build ID `5CC7A76ED820CF4C`, all 18 DLC add-ons mounted and no `CRASH`, `FATAL` or `[RED]` lines. Its digest counts 10,105 frames, a median 59.3 fps over 12 readings, frame time p50/p95 16.87/17.16 ms, and memory footprint 1803 MiB median and 1842 MiB peak, with GPU memory peaking at 648 MiB. The log ends at lifecycle background when the app was closed.

**Turnip T30, one song:** On 2027-01-02 (UTC), the same unmodified test build using Turnip T30 (PurpleVK 26.3.0-devel, `git-62ac221a33`) reached stage 8. The user reports playing one song to completion and then closing the app. The log records all 18 DLC add-ons mounted and no `CRASH`, `FATAL` or `[RED]` lines; its digest counts 14,629 frames, a median 59.3 fps over 17 readings, frame time p50/p95 16.87/17.08 ms, and memory footprint 1996 MiB median and 2138 MiB peak, with GPU memory peaking at 655 MiB. The log ends at lifecycle background when the app was closed. The user confirms DLC works and the game is fully playable on both runs; the song names and exact gameplay minutes were not recorded.

The unsigned `.pnk` was not installed on either run because `profile/patches.tsv` needs a signed kit; both runs used the test APK built from the same profile and patch tables. `tests.toml` carries a `playable` report for each driver.

## Open

- The patch table is specific to main build `5cc7a76ed820cf4c45aa7b935c79307f`.
- The six cuts are a per-build workaround for the 0.2.3 rewriter's terminal IL2CPP vtable tail-call handling.
- Only the update version is registered. The base game version and other update versions are not covered.
- A signed `.pnk` install, longer runs and thermals were not recorded.
