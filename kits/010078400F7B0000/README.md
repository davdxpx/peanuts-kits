# Famicom Detective Club: The Girl Who Stands Behind (Japan) (`010078400F7B0000`)
<!-- games table row: build=1.0.0 | sdk=9.6.0 | engine=MAGES/libMgs with Spine | graphics=NVN -->

*Famicom Detective Club: The Girl Who Stands Behind* (ファミコン探偵倶楽部 うしろに立つ少女), the Japanese release by Nintendo, base v0 (1.0.0). MAGES/libMgs with Spine, Nintendo SDK 9.6.0, NVN. A 2D visual novel adventure.

The game is 64-bit. Its modules are `main`, `subsdk0` (GLSLC), `subsdk1` (NintendoSDK_movie) and `sdk`; the profile loads `main subsdk0 subsdk1 sdk`. Its shaders are BNSH: 471 found (144 pixel, 327 vertex), 299 in the RomFS `/shader/*.bnsh` files and 172 in `main`, with 531 vertex/pixel variation pairs and no conflicts.

## Status

Not tried on a device yet (`untested`). The profile is the provisional one `scripts/build_ipa_from_nsp.py` wrote from the survey, with its name, display version, build version and shader note filled in. The shader tables are those of a full `packer/shader_split.py` run against the dump.

The survey names two things to check first when the game is brought up ([`03-bringup.md`](../../peanuts-docs/agents/03-bringup.md)):

- SDK 9.6.0, older than the SDK 16 the host was converted to: NVN object sizes, the API version and service layouts differ by SDK and are to be checked one by one.
- `subsdk1` is NintendoSDK_movie (the game's `.webm` movies); the profile loads `main subsdk0 subsdk1 sdk`.

## Tested on

Not tested: no device report yet.

## Builds

| Module | Build ID |
|---|---|
| `main` | `9d203a635a7b25be45ccbf1ab3ee364f` |
| `subsdk0` (GLSLC) | `62802903bbb1e41dfef55e6ba53c9b3e` |
| `subsdk1` (NintendoSDK_movie) | `3ab92c3444d4ece2f52417b5d8ee86eb` |
| `sdk` | `95832210b36121e88b4f9b7b66239dad` |

The IDs were read from the game's own v0 ExeFS. The memory keys are the survey's guesses (`mem_reserve`, `mem_alias`, `mem_stack`); none was measured on a device.

## Open

- A first run on a device: start, past the first scene, a save, and the frame rate.
- The update (the game's later versions): not dumped, no build row.
