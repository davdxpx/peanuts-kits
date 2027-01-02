# Magical Girl Witch Trials, Japanese release (`0100D20026E02000`)
<!-- games table row: build=2.0.0a | sdk=21.4.7 | engine=Unity 6000.0.72f1 IL2CPP, FMOD | graphics=NVN -->

*Magical Girl Witch Trials* (魔法少女ノ魔女裁判, Re,AER), Japanese release, base v0 (`2.0.0a`). A visual novel.

This is the Japanese release, a separate title ID from the Chinese Traditional (Hong Kong) release (`01006C5027060000`, kit `2.0.1b` update, [its kit](../01006C5027060000/README.md)). It shares the engine, SDK, `sdk` and `subsdk0` builds with that release, but its `main` is the base build only: `1b1734e731db2c16b234f685fa738349`.

The game is 64-bit, Unity 6000.0.72f1 IL2CPP with FMOD on NVN, SDK 21.4.7. Its 2,421 shaders are Unity 6 Shader objects in 588 Addressables bundles under `Data/StreamingAssets/aa/Switch` (and 11 GLSLC outputs in `main`); `shader_split.py` read them all through `unityfs.py`: 1,174 vertex, 1,178 pixel, 68 compute and 1 geometry, 1,183 variation pairs.

## Status

- Builds: 2.0.0a (`v0`), the base game. The preparation takes this version only.
- Not run on a device in this app yet: only the profile checks passed. Played on the Thor, or on any phone, to be reported.

## Tested on

Nothing yet. The profile and shader tables come from the survey of the base v0 dump; no device run was made for this kit.

## Builds

| Module | Build ID |
|---|---|
| `main` | `1b1734e731db2c16b234f685fa738349` |
| `subsdk0` | `92a5f1a1e8d50e4d05b2212f564bf226` |
| `sdk` | `ab3835b2a37b1916e296f27e82dd4e36` |

The IDs were read from the game's own v0 ExeFS. The memory keys are the survey's guesses (a 5 GB block: `mem_reserve`, `mem_alias`, `mem_stack`, `app_pool`, and `address_space 39` from the NPDM); none was measured on a device.

## Open

- A first run on a device: start, menus, play, a save, and the frame rate.
- The opening movie: [peanuts-native#4073](https://github.com/igawa6/peanuts-native/issues/4073) reports that H.264 movies with B-frames never end on Android when the player sends no end of stream (reported on the 2.0.1a update); whether this base build has the same fault is not checked.
- The update for this title ID: not dumped, so no build row for it. The other release's `2.0.1b` kit does not apply to this title ID.
