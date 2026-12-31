# CARRION (`0100B1600E9AE000`)
<!-- games table row: sdk=11.4.3 | engine=MonoGame (XNB) -->

Update 1.0.12 (`v720896`), SDK 11.4.3. MonoGame for the Switch (XNB content) compiled into `main`, FMOD Studio audio banks (`Content/Switch/*.bank`), on NVN. Modules `main` and `sdk` only.

## What it needs

| Setting | Where | Why |
|---|---|---|
| `sys_resource 0x0`, `address_space 39` | [`profile/game.tsv`](profile/game.tsv) | The NPDM declares 0 MB system resource and a 39-bit address space (`IsVirtualAddressMemoryEnabled` is false). |
| `mem_reserve 0x100000000`, `mem_alias 0x10000000`, `mem_stack 0x10000000`, `app_pool 0xCD500000` | `profile/game.tsv` | Standard 4 GB layout for a single-shot `SetHeapSize` game. |
| `mem_used 0x6800000` (104 MiB) | `profile/game.tsv` | Computed from the rewritten `main` + `sdk` modules via `profile_guess.mem_used()` so `SetHeapSize` fits within `app_pool`. |
| `shader_groups /Content/=content` | `profile/game.tsv` | MonoGame MGFX effects in `Content/Effects/*.xnb` and `main`. |

## Shaders

- 109 shaders (55 pixel, 54 vertex): 64 in `main` and 45 across 33 `.xnb` effect files under `Content/Effects/`.
- Full and targeted (`DM_SPLIT_TARGETED=1`) `shader_split.py` runs match byte-for-byte across all 5 TSVs.
- Host `pack_android.py --own-profile` translates all 109 shaders (110 SPIR-V modules, 54 with the GL depth constant); 100% pass `spirv-val --target-env vulkan1.3`.

## Builds

| Version | SDK | `main` | `sdk` |
|---|---|---|---|
| 1.0.12 (`v720896`) | 11.4.3 | `8c63dc11b503ff7984c660e5b91d7c55` | `2d369d9999e3e10e665106f840ffff9b` |

## Open

- On-device bring-up and gameplay verification pending (`status = "untested"`).
- First-boot depth mode (`gl` vs `zero`) to be confirmed from the device boot log.
