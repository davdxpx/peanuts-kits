# Crysis 3 Remastered (`0100CD3010AE2000`)

Switch update 1.3.0 (`v262144`), SDK 10.8.0. CryEngine with NVN graphics and FMOD. Same engine family as Crysis Remastered (`0100E66010ADE000`).

## Status

**Playable at 30 fps on an AYN Odin 2 and an AYN Thor** through the first level (`jailbreak`), and about a minute in each of ten levels, docked at 1440x900. The app imported the base and the update and prepared the game on the device.

## What the app has to bring

The runs below used an app that has all of this. An app without it cannot play the game right. The kit offers the three switches as options and recommends them on every phone, so they are on unless the player turns them off; the app still has to have them.

- **The shader reader.** Nearly all of the game's shaders are in CryEngine `CPCK` v10 caches. Peanuts Native's core branch reads them (`crates/shader-split/src/extract/cpck.rs`); the `dev` branch does not until [#1273](https://github.com/igawa6/peanuts-native/pull/1273) lands.
- **The shaders in the program.** 23 shaders, 3 of them compute, are in `main` and in no RomFS file, each in a record that begins with `Shader`. The core branch reads them since `c4b527cce4` ([davdxpx/peanuts-native#250](https://github.com/davdxpx/peanuts-native/pull/250)); its app made all 3,326 shaders on the phone. In Crysis Remastered, objects vanish a second or two after the camera stops without its compute shader.
- **`DM_VK_UB_ROUND=1`.** The colour-grading pass sometimes binds 64 of the 128 constant bytes its shader reads, and the 3D picture turns black for a frame or more. The core branch has the switch, off by default; for `dev` it is [#2670](https://github.com/igawa6/peanuts-native/pull/2670).
- **`DM_VK_DRAW_TEXTURE=1`.** The core branch skips NVN's `DrawTexture` without it, and says nothing in the log. In Crysis Remastered the sky was washed out and pink for that reason. This game's `main` has the same routine with its one `DrawTexture` call. On the core branch, the start of `Swamp` looked the same with the switch on and off; no other place was compared.
- **A UDP socket on 127.0.0.1 inside the game.** The engine wakes its network thread through one, and the offline socket service refuses it ([#667](https://github.com/igawa6/peanuts-native/issues/667)). The core branch has it since `9be2d59c7` ([davdxpx/peanuts-native#277](https://github.com/davdxpx/peanuts-native/pull/277)), `DM_NET_LOOPBACK=1`, off by default. On the core branch, same phone and same build: with the switch the first level starts, without it the game still showed INITIALIZING MISSION after more than 3 minutes. Those runs set the switch by hand. On 2026-12-26 the kit's own options turned all three switches on, with nothing set by hand: same phone, an app built from the core branch at `e257442fd` with this kit's profile. New Campaign reached the first level, and `Canyon` and `Fields` ran for about 8 minutes of walking around: lowest / median 25.4 / 29.8 fps and 20.9 / 29.2 fps, 0 audio underruns, no crash.

## Tested on

AYN Odin 2, Adreno 740, Turnip 27.0.0-R2 (Vulkan 1.4.367), version 1.3.0, 2026-12-24: 44 minutes in the first level, about 8 of them moving. No window of 150 frames in the level was under 29.9 fps, the highest GPU p90 was 19.1 ms, and there were 0 audio underruns and 0 Vulkan errors. The menu shows the version as 0.1.3.0.

The same day, on the build with the missing terrain writes fixed: about 15 minutes on the Odin 2 (30.0 to 30.3 fps in every 5-second window, GPU p90 at most 17.0 ms, 0 underruns) and 31 minutes on an AYN Thor (Adreno 740, same driver; 30 fps except at loads and while a diagnostic log was on, GPU p90 at most 17.6 ms, 0 underruns after start-up). The last minutes on the Thor ran the build with the fade fix below.

2026-12-25, Odin 2, with `fps_limit 30`: 11 minutes in the control room and the hangar, moving and fighting, with armour and cloak on: 30.0 fps in play, GPU p90 at most 17.2 ms, 0 audio underruns.

The same day, a tour of ten levels on the Odin 2 (`Jailbreak`, `Fields`, `Canyon`, `Swamp`, `River`, `River2`, `Islands`, `Cave`, `Endgame`, `Tutorial`), each started through the menu and played for about a minute. The lowest 5-second window was 29.8 to 30.0 fps, except one of 28.9 fps in `River2`: five frames of 58 to 90 ms in a row, in which the game's main thread slept and the GPU had little to do. Both causes are found: [Short stops in play and while a level starts](#short-stops-in-play-and-while-a-level-starts). `Fields` and `Tutorial` match a PC emulator's picture at the same place; the other levels were compared by eye at different moments of the same scenes. `Islands` was seen in its opening scene and `Endgame` up to its first failed objective.

2026-12-26, on the core branch: Retroid Pocket Flip 2 (Snapdragon 865, Adreno 650, TurnipZ v0.5.0, Android 13), an app built from the core branch at `8884761603` with davdxpx/peanuts-native#277 and this profile. The app read base and update from their NSP files and prepared the game on the phone in 7 min 26 s. About 17 minutes of play:

| Level | Minutes | fps, 5-second windows: lowest / median | Audio underruns |
|---|---|---|---|
| First level | 8 | 21.4 / 25.8 | 0 |
| `Canyon` | 6 | 25.8 / 29.8 | 0 |
| `Swamp`, until the player was shot | 3 | 20.2 / 28.5 | 0 |

No crash and no wrong picture was seen. **This phone does not hold 30 fps:** the GPU alone needs up to 35 ms a frame.

## Builds

| Version | Display | `main` | `sdk` |
|---|---|---|---|
| `v262144` | 1.3.0 | `53ea0196a4aeb260900e812de7fb0121` | `2f08862a30911f87a13b11f7dd0f509d` |

## Starting a new campaign

As in Crysis Remastered, CryNetwork's campaign server asks the offline socket service for a UDP socket. The [rewrite row](profile/patches.tsv) selects CryNetwork's in-process transport at `main+0x23f7f20` and preserves the port.

The engine also wakes its network thread through a UDP socket on 127.0.0.1 (above).

## A menu choice could stop the game

A menu choice runs inside the Flash player's lock on the main thread. When the choice loads a level, the load waits for the render thread, and the render thread waits for the same lock to draw the menu. The [rewrite rows](profile/patches.tsv) let the draw try the lock for about 0.1 s and then skip that one draw.

## A dialogue that stopped for good

A sound loaded in the background has three flags: 1 background, 2 loading, 4 loaded. The game stores 1, asks FMOD to load, and only then sets 2, with no lock. When FMOD's loading thread is done first, 2 comes back after 4 and stays: the game waits for ever for a voice that is loaded, and the dialogue, with the script behind it, never gets past that line. This stopped the suit's dialogue in Crysis Remastered (`0100E66010ADE000`); this game has the same code and was not seen to stop. The [rewrite rows](profile/patches.tsv) store both bits before FMOD is asked and drop the late write.

## Crates turned flat for a moment

While the game swaps an object's detail level, its fade shader throws pixels away before it samples the textures. In the first hangar the crates lost their texture between about 26 and 28 m. Fixed in the replay for every game ([davdxpx/peanuts-native#215](https://github.com/davdxpx/peanuts-native/pull/215)).

## Short stops in play and while a level starts

Two waits stopped the game for a moment, both with the GPU idle.

**The sound engine.** FMOD Studio's flush makes the main thread sleep until FMOD's update thread has gone round twice. It leaves the wake-ups to the mixer and asks for one itself only when the mixer asked for none in the last 51 ms, so every FMOD thread was idle while the main thread slept. The [cut](profile/patches.tsv) makes it ask after 1 ms.

**The job lock.** The main thread and the three job threads pass one lock back and forth, and nearly every handover waited for the phone to wake a sleeping thread: about 14,000 sleeps a second. `PN_LOCK_SPIN=50` lets a thread look at the lock for up to 50 µs before it sleeps ([Lock handoffs to a sleeping waiter](../../peanuts-docs/reference/threads.md#lock-handoffs-to-a-sleeping-waiter-queue-up-threads-that-share-a-lock-android)). **This kit does not set it:** an `option` row can only turn a `DM_` switch on, and this one takes a number. Until a kit can, the column "cut only" is what a player gets.

On an AYN Odin 2 (Turnip 27.0.0-R2), `River2` and `Swamp` started through the menu:

| | neither (3 runs) | cut only (9 runs) | cut and `PN_LOCK_SPIN=50` (7 runs) |
|---|---|---|---|
| longest frame while the game starts | 602 to 687 ms | 75 to 110 ms | 76 to 95 ms |
| longest frame while the level opens | 205 to 242 ms | 60 to 112 ms | 54 to 76 ms |
| runs with a frame over 40 ms once the level runs | 2, up to 155 ms | 5, up to 104 ms | 0 |
| lowest 5 s in play | 29.3 fps | 26.9 fps | 29.8 fps |
| sleeps on the lock | 12,000 to 14,000 a second | 9,000 to 21,000 a second | 1,200 to 2,400 a second |

Of 27 thread dumps from long frames with the cut alone, the main thread was in the flush in none and waiting for the job lock in 21.

## Even frames at 30 fps

The game asks for a new picture on every refresh of the screen (present interval 1) and holds 30 fps with a timer of its own. The host aimed its present times at 60 fps, so nothing kept the frames on every second refresh: the average said 30.0 fps, but some frames stayed up for three refreshes and others for one. `fps_limit 30` in the profile puts the present times on steps of two refreshes ([DM_VK_PRESENT_GRID](../../peanuts-docs/reference/env_switches.tsv)).

On an AYN Odin 2 (60 Hz, Turnip 27.0.0-R2), first level:

| | Frames on screen for 1 / 2 / 3 / 4+ refreshes | Uneven |
|---|---|---|
| Without the limit | 218 / 29,849 / 217 / 6 | 1.5 % |
| With the limit | 0 / 20,399 / 1 / 0 | 0.00 % |

## Online service

The game loads `hydra5-nx64.nro` (Saber's online service) with `nn::ro`. It is rewritten with the other modules.

## Shaders

The shaders are in CryEngine `CPCK` v10 caches inside zip paks and in `main`: 3,326 (992 vertex, 2,328 pixel, 3 geometry and 3 compute), found in 13 RomFS archives ([file list](shaders/base/shader_files.tsv)). The Rust and Python splitters write the same tables.

## Red lines about a storage buffer in `Swamp`

The log says that shader `d40131e7fb5bfb60` binds a storage buffer of 7 to 9 KB with only 4,096 bytes there. The compute shader merges small plants into one mesh. The game gives its index input the size of the output: in 370 of 370 dispatches the two sizes were equal, and the plant's next buffer started at most 256 bytes after the indices. The real indices are all bound, so no plant loses any.

## Open

- The transport patch may no longer be needed with a local UDP socket; a start without it has not been tried.
- Sound against picture was measured in one recorded film only: the voice about 0.17 s late on the slower audio output used while recording, 0.02 s on a PC emulator.
- The picture matches a PC emulator from the same save at the hangar checkpoint and at the crates. The deck and the rain on the visor were not compared.
- The game turns on conservative rasterization (`SetConservativeRasterEnable`), which the host leaves out. No visible effect was found.
