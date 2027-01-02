# Hellblade: Senua's Sacrifice (`010044500CF8E000`)

## Status

Draft update (`v1.0.1`) targeting update `1.1.0` (`v65536`) over the base game (`v0`). The
[profile](profile/game.tsv) selects `v65536` for both the executable and the shader tables,
sets the NPDM-declared 39-bit address space (`address_space 39`), and adds `depth_mode zero`
and `pool_giveback async` from on-device bring-up. The unpatched base game is outside this kit's
coverage.

Requires core fix [`igawa6/peanuts-native#4472`](https://github.com/igawa6/peanuts-native/pull/4472)
(registering transform-feedback buffer copies as GPU texel-buffer writes in `vka_tf_flush`,
targeting `0.3.0`) to resolve gameplay lighting washout, speckling, and temporal flicker once
player control activates.

## Tested on

- **AYN Thor Max** (Snapdragon 8 Gen 2, Adreno 740, 16 GB RAM, Android 13) — TurnipZ `v0.6.0` on an
  isolated `0.1-bringup` build (`3086b5186` + `igawa6/peanuts-native#4472`): boots cleanly through the
  intro/canoe sequence and into active gameplay past player-control handover with lighting corruption
  resolved.
- Full 10+ minute clean Tier B run (standalone non-instrumented build + `tests.toml` + redacted
  evidence archive) is pending. The kit remains `untested` until Tier B completes and `#4472` lands.

## Builds

| Game version | Module | Build ID |
| --- | --- | --- |
| 1.1.0 | `main` | `9b3ddf2fb9100e51feb11867410606ef` |
| 1.1.0 | `subsdk0` (NintendoSDK_movie) | `1bfa289d84f5608331f88deedf2005c1` |
| 1.1.0 | `sdk` | `6bfe1085ed54bdf0dcc5d0ea0262b7c3` |

The game uses Unreal Engine 4, NVN and SDK 7.3.0. The shader split reads the
version 4 pak at
`HellbladeGame/Content/Paks/HellbladeGame-Switch.pak` and `main`.

## Host checks

The full split took 59.399 seconds and the targeted split took 11.805 seconds.
Both found 19,289 distinct shader keys without conflicts and produced identical
bytes for all five shader tables and 13 shader packages. All 19,289 shaders
translated and all 35,999 SPIR-V modules passed
`spirv-val --target-env vulkan1.3`.

The Android packer rewrote all three modules. The SDK rewrite matched two
`AddressRegionManager` cuts and three `AllocateAddressRegion` cuts.
`profile_guess.mem_used()` calculated 124 MiB (`0x7c00000`) for this rewrite.
The profile uses the 39-bit address space declared by the NPDM and keeps
the 64 GiB alias region. The NPDM specifies 16 MiB of system resource, so
`refine_after_rewrite` leaves `mem_used` unset.

## Open

- Complete clean 10+ minute Tier B gameplay run on AYN Thor Max (Turnip) with `#4472` and attach
  `tests.toml` + redacted evidence archive.
- After `igawa6/peanuts-native#4472` lands on core `dev` (`0.3.0`) and its feature is registered in
  `catalog/features.tsv` and `core.lock`, add the feature ID to `[abi].needs`, bump `min_app` to
  `"0.3.0"`, retest on that baseline, and mark the PR ready.
