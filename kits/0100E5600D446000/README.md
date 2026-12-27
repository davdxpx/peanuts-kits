# Ni no Kuni: Wrath of the White Witch Remastered (`0100E5600D446000`)
<!-- games table row: sdk=9.3.1 | engine=Level-5's own, 32-bit -->

Update 1.0.2 (`v131072`) over the base game (`v0`). Nintendo SDK 9.3.1, 32-bit, Level-5's own engine on NVN. Modules `main`, `sdk` and `subsdk0` (NintendoSDK's movie library).

## What it needs

No released Peanuts Native runs this game. It needs these changes first. `kit.toml` names them in `needs`, so an app without them does not take this kit. `min_app` is 0.3.0, the next release, and changes if they come later:

- **32-bit games:** the 32-bit engine planned for 0.3.0 (`arch.arm32`, igawa6/peanuts-native#3984). `main` also has about 9 KB of Thumb code, entered from 117 places, so the engine has to run Thumb-2 too. The runs below are older than that engine: they used igawa6/peanuts-native#3271 with Thumb-2 on top.
- **The shader reader:** igawa6/peanuts-native#3847 (`reader.vfs3-v1`). The shaders are in `data.vfs`, a VFS3 archive of version 1 with zstd v0.4 frames. Without it the split finds 4 of 2,163.
- **The game's own HTML pages:** igawa6/peanuts-native#3848 (`html.pages`). The agreement at the first start and the save list are pages of the game's HTML document. Without them the game stays at its logo. The profile turns them on (`DM_HTML_PAGES`).

## Status

Plays on a Retroid Pocket G2 in a local test build with #3271, #3847 and #3848, with sound, at the game's own 30 fps (present interval 2; the menus run at 60): a new game, the opening films and Motorville. Loading and saving work.

It also plays built from this kit's `.pnk`, in a local test build that does not know the game.

## Tested on

**This kit's `.pnk`**, 2026-12-25, on the same phone and driver as below, no mod: a local test build with #3271, #3847 and #3848 and without this profile. The phone prepared the game itself. Since that run only `min_app` and `needs` changed in the kit.

- A save loaded from the game's own list, in the Rolling Hills (the open world map, past Motorville), then 11.4 minutes to frame 21,834. 10.7 of them were at the game's 30 fps: mean 30.0, slowest five seconds 30.0. 4 of 21,759 counted frames dropped. Memory peak 1,207 MiB. No crash. The game was not saved in this run.
- In a start before it, a new game went as far as the opening film.
- The same two `[RED]` lines as below.
- Preparing the three modules took 7 min 18 s, and 1 min 44 s with a faster instruction decoder that is not in #3271.

**The profile built in, not this kit. Retroid Pocket G2** (SG6275P, Adreno 735, 8 GB RAM, Android 15), **Turnip 27.0.0-R2**, handheld mode (720p), update 1.0.2 (`PN_BUILD_ID C32B29CB…`). A local test build of igawa6/peanuts-native#3271 at `070d19f56` with Thumb-2, #3847, #3848 and this profile built in.

2026-12-23, from a new game to Motorville, 20.9 minutes to frame 44,818, no mod:

- 16.5 of those minutes were at the game's 30 fps: mean 30.0, slowest five seconds 30.0. The rest is the logos, the menus and the films, which run at 60 or change between the two.
- 6 of 44,555 counted frames dropped. Memory peak 1,217 MiB. The game was saved. No crash.
- That build had `baseline 4`, from #3271's tree. `dev` ends at 3, which this kit has.
- Two `[RED]` lines, once each at the start: `audren: no DeviceSink` (the sound was right) and a call answered with a placeholder (`SVC 0x5f`).

2026-12-24, a separate local build at 60 fps with a translation mod on, 81 minutes in two sessions: battles, the open world map, the Dark Forest and Whispering Waterfalls, no crash. It says that those places run. It is not a run of this profile's 30 fps.

Preparing on the phone took 7 min 43 s for the three modules, 6 s for the split and 11 s for the shaders. The translated modules are a PC's, byte for byte.

## Builds

- `v131072` (`1.0.2`): `main=c32b29cb5fba96d9cbae5927951d3589`, `sdk=df8e03941d2c1b847fe69b8c070a249f`, `subsdk0=8c7efbf9ec30fbec1463fb1fb28487a2`. The packed version.
- The base game alone was not run and is not registered.

## Shaders

2,163 (1,060 vertex, 1,103 pixel), nearly all in `data.vfs`. [`shader_files.tsv`](shaders/base/shader_files.tsv) names the files. The targeted split's tables are the full split's, byte for byte.

## Open

- The 32-bit engine of 0.3.0: this kit was not run on it yet. `profile/game.tsv` gets `arch 32` when `kitctl` reads that key.
- A smoke route, the pipeline keys from a fresh cache.
- Later parts of the game at 30 fps, docked mode, Qualcomm's driver, other phones.
