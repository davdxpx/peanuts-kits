# Splatoon 2 (0100F8F0000A2000)
<!-- games table row: sdk=3.4.1 | engine=Nintendo EPD (sead, agl, gsys) -->

## Status

Update 5.5.2 plays offline: the plaza, the shops, Octo Canyon (the hub, sectors 1 and 2) and the first room of the Octo Expansion. Online play was
not tried. The plaza runs at 30 fps as on the console, everything else at 60.

On a first run without a seed list the game stops for its missing pipelines, for up to 18 s as a scene loads, and missions run below 60 fps until each thing has
been drawn once. Background pipelines avoid the stops, but are off by default here (`recommend` in `game.tsv`): the game makes a scene's reflections and ambient light
once, from a capture drawn as the scene loads, and a capture with draws left out gives a black or wrongly lit scene until the next load. See Open for the seed list.

## Tested on

AYN Thor (Snapdragon 8 Gen 2, Adreno 740), Android 13, Turnip 27.0.0-R2, at the game's own frame rate.

- **By hand**, three sessions, 33 minutes in all with menus and loading screens: a new game through the tutorial to the plaza, and Octo Canyon mission 09 from
  start to end with the gyroscope. They ran with background pipelines off, as the kit has it, and the default gates of epoch 0, before this kit took baseline 3.
  The first two came before the encrypted files were read: 6 shaders were missing in them, all in the library now; the third had none missing. In the third,
  5-second averages had a median of 59.7 fps and a 5th percentile of 36 fps, the low ones in a minute in which Android was closing other apps for memory. Largest
  footprint in the app's log 4,108 MiB (4.3 GB); Android's own PSS figure, which also counts GPU memory, 5.7 GB.
- **Scripted, with the kit's settings** (baseline 3, background pipelines off), no pipeline cache and a local seed list of 4,083 keys from those sessions: about
  3.5 minutes of "Preparing shaders" before the game starts, then the title, the Octo Canyon hub and the first half minute of mission 09 drawn right. 59.7 fps in the
  mission, longest frame 142 ms, no pipeline made on the frame path, no shader missing.

Phones with 8 GB were not tried.

## Builds

- 5.5.2 (v3342336), main 592c7051a4e620563d0296096d8f0ac5.

## Found on this game

- **The first boot crashed in `oe::EnableGamePlayRecording`**: [oe calls answered without an applet proxy](../../peanuts-docs/reference/services.md#oe-calls-answered-without-an-applet-proxy).
- **No ambient light**: [A point on a pixel boundary fills the pixel before it (Android)](../../peanuts-docs/reference/rendering.md#a-point-on-a-pixel-boundary-fills-the-pixel-before-it-android).
- **Shaders in encrypted files**: [Encrypted RomFS files in Splatoon 2](../../peanuts-docs/reference/shaders.md#encrypted-romfs-files-in-splatoon-2).
- **Dialogue with no text**: a race in the game's glyph cache. Its main thread marks the worker busy after it has woken it, and a worker that is done before that
  leaves the mark set for good, so later text waits for ever. `patches.tsv` sets the mark before the message is sent (two instructions; the addresses and the
  evidence are in the file).

## Shaders

74,598 keys from 5.5.2 and the Octo Expansion (0100F8F0000A3065). 10,342 are only in the Octo Expansion and are listed in `shader_optional.tsv`: a split of the
base game and the update alone gives the other 64,256. `System/GSys/gsys_resource_nvn.szs`, `gsys_resource_nvn_dev.szs` and `gsys_resource_nvn_win.szs` are not
read (their archives are malformed), nor is `Pack/Mush.release.pack` (encrypted, and no string of main opens it). No shader is known to be missing for them.

## Open

- Online play, local multiplayer, Salmon Run, the later sectors and most of the Octo Expansion were not tried, nor was Qualcomm's own driver.
- The kit has no seed list (`vk_prewarm.bin`) yet; the keys for one are attached to its pull request. With one the first run has no long stops (Tested on).
- The log says the learned view formats table is full (64 pairs): the game changes its resolution while it runs. Nothing wrong was seen for it.
