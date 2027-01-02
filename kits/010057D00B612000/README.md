# Into the Breach (`010057D00B612000`)

Build kit for **Into the Breach** (Switch update `v589824`, NACP display version `1.2.88`, publisher Subset Games).

## Build details

- **Engine / SDK:** Custom engine (Subset Games, C++ / Lua / FMOD / NVN), Nintendo SDK `13_3_5`
- **Modules:** `main` (`ffd0078f805bf3dc13c281319095f8e7`), `sdk` (`3644a6760469451cabc99f00c540acc2`)
- **Memory layout:** 39-bit address space, `sys_resource = 0x0`, `mem_reserve = 0x100000000`, `mem_alias = 0x10000000`, default `mem_used` (`profile_guess.mem_used()` = `None`, rewritten modules under 64 MiB)
- **Shaders:** 5 precompiled GLSLC shaders (`shaders/*.ps`, `shaders/*.vs` — 3 pixel, 2 vertex, 2 variation pairs); full and targeted (`DM_SPLIT_TARGETED=1`) splits match byte-for-byte across all 5 TSVs.

## Status

- **Host verification:** `main` and `sdk` rewrite cleanly (5/5 `AddressRegionManager` / `AllocateAddressRegion` cuts matched in `sdk.cuts.tsv`), 5/5 shaders translate and pass `spirv-val --target-env vulkan1.3`.
- **On-device verification:** Pending first boot and gameplay testing in Devnuts.
