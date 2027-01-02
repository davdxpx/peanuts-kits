# Persona 5 Royal (Japan) (`0100B880154FC000`)
<!-- games table row: sdk=13.3.2 | engine=Atlus GFD / Needle (CRI middleware) -->

Base release v0 (1.0.0), Japanese release (`main.npdm` name `ペルソナ５ ザ・ロイヤル`, publisher `株式会社アトラス`). Atlus GFD / Needle on NVN, with CRI middleware. Modules `main`, `subsdk0` (NintendoSDK_movie) and `sdk`. The update is not dumped, so the kit has one build.

## Status

Not tried on a device yet: the folder was built from the dump's survey and shader split and has no test report, so `status` is `untested` and `tests.toml` is empty.

The profile is the provisional one `scripts/build_ipa_from_nsp.py` wrote from the survey, with the name, version label, shader note, `pad_layout full`, `mem_stack` and `mem_used` added, and the shader tables from the split. It uses what the USA (`01005CA01580E000`, kit 1.3.4) and Asia (`01004B10157F2000`, kit 1.0.0) kits use for the same game. What is different:

- **Build IDs.** This is the base v0 (1.0.0) build, not update 1.0.2: `main` is `0c7233ffbed4013b1e8193b79899907a`, where both other kits build `main` `d4b150b29a931cd381e2a30318fc299f`. `sdk` (`357efc198e728cb5d55265aff304f03c`) and `subsdk0` (`a8cb97803f7f442a3b6cce1c7cd4ee4a`) are the same builds as in the 1.0.2 kits.
- **SDK.** 13.3.2, as in both other SKUs.
- **Shaders.** The full split found the same shaders as the USA 1.0.2 tables: 30,646 (29,526 pixel, 1,114 vertex, 6 compute) and 3,342 variation pairs, in `main` (228) and the GSC files of `CPK/ALL_JP.CPK` (30,418). The keys, stages and pairs match the USA tables row for row; the map's source paths name `ALL_JP.CPK` instead of `ALL_USEU.CPK`.
- **Memory.** The same layout as the USA kit: the NPDM declares no system resource, with `mem_reserve 0x100000000`, `mem_alias 0x10000000`, `mem_stack 0x10000000` and `app_pool 0xCD500000`. The rewritten modules take 76 MB, so `mem_used 0x4c00000` as in the USA kit. `address_space 39` is the NPDM's value; the USA kit leaves the default 36.
- **Not carried over.** The USA and Asia kits' `fpslocker_plan` rows (the 60 fps FPSLocker code plan) and `aspect_plan` rows (Fill) are keyed to the 1.0.2 `main` build `d4b150b2...` and do not apply to this build. This kit has no frame-rate or picture-shape option; the game runs at its own rate.

## Tested on

Not tried on a device. The dump was surveyed and split on a PC; the Qualcomm driver, Turnip, and every phone and GPU are untested.

Not tried: any device, driver or GPU; the update (not dumped).

## Builds

| Module | Build ID |
|---|---|
| `main` | `0c7233ffbed4013b1e8193b79899907a` |
| `subsdk0` | `a8cb97803f7f442a3b6cce1c7cd4ee4a` |
| `sdk` | `357efc198e728cb5d55265aff304f03c` |

The IDs were read from the game's own v0 ExeFS.

## Files

- RomFS: `CPK/ALL_JP.CPK` (13,376,924,392 bytes) and two small files in `app_config/`: `fiber_version.txt` (the build string, `needle_revision:9186`) and `region_jp.txt` (`JP`).
- The CPK is the single CRI archive; like the USA kit's `ALL_USEU.CPK`, it holds the game's GFD/Needle data and the GSC shader containers. `shader_split.py` reads the CPK entries itself (`packer/cpk.py`).

## Open

- A device run with its full log, so a report can go into `tests.toml` (the folder has none yet), on Turnip and the Qualcomm driver.
- The memory keys are the survey's guesses, as in the other kits; none was measured on a device.
- The update (later versions) is not dumped, so there is no build row for it.
