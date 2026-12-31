# Sayonara Wild Hearts

Peanuts Native game kit for **Sayonara Wild Hearts** (`010010A00A95E000`).

## Supported builds

| Version | Package | `main` build ID | `sdk` build ID | Status |
| --- | --- | --- | --- | --- |
| 1.3.3 | v458752 | `623fbc879bf27443be6570312d1218ae` | `e29be8ad6778527aa248310d0c71a8a5` | supported |

## Engine notes

- Unity 2018.2.17f1 (IL2CPP) with NVN and FMOD on Nintendo SDK 6.4.0.
- `romfs_marker`: `Data/resources.resource`.
- `sys_resource`: `0x0`, 39-bit address space (`mem_reserve = 0x100000000`, `mem_alias = 0x10000000`, `mem_used = 0x4800000` so `SetHeapSize` succeeds on the first try without falling back to a 32 MiB heap).
- `depth_mode`: `zero` (confirmed `[nvn] depth mode near=0`).
- Shader tables under `shaders/base/` cover the full 1,533-shader Unity split (`shader_files.tsv`, `shader_map.tsv`, `shader_facts.tsv`, `shader_pairs.tsv`, `pso_pairs.tsv`).
- Requires the `packer/patch_nso.py` masked-equality jump-table group fix (`jump_masked_eq_group`) in `igawa6/peanuts-native` to rewrite `main` (`0x3c60b0..0x3c62f0`).

## Testing notes

- **AYN Thor (Snapdragon 8 Gen 2, Adreno 740, 16 GB, Android 13) — Turnip_A6xx_A7xx_P1-Fix (Mesa 27.0.0-devel `git-2648b2059f`):** 10.6 min cold-cache active gameplay (`38,088` frames, `8` dropped, 127 pace windows of 5.0 s) at default 60 fps cap. Pace-window FPS `51.5 / 59.8 / 59.8` (`log_digest` readings `58.8 / 59.8 / 63` fps); medians of 300-frame window percentiles `p50 16.73 ms`, `p95 17.43 ms`, cold-start worst `624.13 ms` (frame 70 at `3.16 s`); whole-run median GPU busy `1.50 ms` (`p90 1.70 ms`); peak footprint `1,347 MiB`, GPU memory `651 MiB`, thermal `0`; `0` audio underruns (`0.0 ms` zero-padded across 84 callback windows); `8` atomic save commits; `584` prewarm keys; `0` `[RED]` lines.
