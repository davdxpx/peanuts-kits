# CLANNAD (`0100A3A00CC7E000`)
<!-- games table row: build=1.0.0 | sdk=6.6.0 | engine=LucaSystem (Prototype) | graphics=NVN -->

*CLANNAD* by Prototype (LucaSystem engine), base v0 (1.0.0). A 2D visual novel.

The game is 64-bit. Its 33 shaders are `.psbin` / `.vsbin` files (26 pixel, 7 vertex) in `romfs/SHADER.PAK`; `shader_split.py` finds all 33 from the archive.

## Status

Played 7 minutes past the first scene on an AYN Thor (Adreno 740, Android 13, 15 GB RAM) with Turnip T31v2, on Peanuts Native 0.2.3-dev (`3086b5186177`, including peanuts-native#4020), on the base v0 (1.0.0) build: 59.7 fps on average, 1% low 36 fps, one stutter. The game's own frame rate is kept.

The rest of the profile is the provisional one `scripts/build_ipa_from_nsp.py` wrote from the survey, with its name, version label and shader note filled in. Nothing else in it was changed by hand.

The survey names two things to check first when the game is brought up ([`03-bringup.md`](../../peanuts-docs/agents/03-bringup.md)):

- SDK 6.6.0, older than the SDK 16 the host was converted to: NVN object sizes, the API version and service layouts differ by SDK and are to be checked one by one.
- `subsdk0` is NintendoSDK_movie (the game's `.webm` movies); the profile loads `main subsdk0 sdk`.

## Tested on

- AYN Thor (Adreno 740, Android 13) with Turnip T31v2 (`27.0.0-T31v2-1.4.368`), Peanuts Native 0.2.3-dev (`3086b5186177`), 7 minutes past the first scene on the base (1.0.0) build. [Log](https://gist.github.com/bee-san/f89321591d3b34e0dd946c6f412c5033).

Not tried: the Qualcomm driver, any other phone or GPU, and any build of the update.

## Builds

| Module | Build ID |
|---|---|
| `main` | `54b2b7e3af111dd9eb0e1f5e3d67627f` |
| `subsdk0` | `a6af0b45ab496db9e28dd3f8d21a8fee` |
| `sdk` | `31fbd0dce913639a7f32f76697e3bf8a` |

The IDs were read from the game's own v0 ExeFS. The memory keys are the survey's guesses (`mem_reserve`, `mem_alias`, `mem_stack`); none was measured on a device.

## Open

- A 10-minute run with its log (Verified), the Qualcomm driver, and the other phones and GPUs.
- The update (the game's later versions): not dumped, no build row.
- Frame rate: Clannad's engine waits on an event with a zero timeout in a loop (peanuts-native#4001); app builds with peanuts-native#4020 back off after such a wait. This kit needs no key for it.
