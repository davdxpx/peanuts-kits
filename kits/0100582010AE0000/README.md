# Crysis 2 Remastered (`0100582010AE0000`)

Switch update 1.3.0 (`v196608`), SDK 10.8.0. CryEngine with NVN graphics and FMOD. Same engine family as Crysis Remastered (`0100E66010ADE000`).

## Status

**Playable at 30 fps on an AYN Odin 2 and an AYN Thor** from the intro through the first warehouse, and about a minute in each of the 20 levels, docked at 1440x900. The app imported the base and the update and prepared the game on the device.

## What the app has to bring

The runs below used an app that has all of this. An app without it cannot play the game right. The kit offers the two switches as options and recommends them on every phone, so they are on unless the player turns them off; the app still has to have them.

- **The shader reader.** Nearly all of the game's shaders are in CryEngine `CPCK` v10 caches. Peanuts Native's core branch reads them (`crates/shader-split/src/extract/cpck.rs`); the `dev` branch does not until [#1273](https://github.com/igawa6/peanuts-native/pull/1273) lands.
- **The shaders in the program.** 22 shaders, 2 of them compute, are in `main` and in no RomFS file, each in a record that begins with `Shader`. The core branch reads them since `c4b527cce4` ([davdxpx/peanuts-native#250](https://github.com/davdxpx/peanuts-native/pull/250)); its app made all 22,962 shaders on the phone. In Crysis Remastered, objects vanish a second or two after the camera stops without its compute shader.
- **`DM_VK_UB_ROUND=1`.** The colour-grading pass sometimes binds 64 of the 128 constant bytes its shader reads, and the 3D picture turns black for a frame or more. The core branch has the switch, off by default; for `dev` it is [#2670](https://github.com/igawa6/peanuts-native/pull/2670).
- **`DM_VK_DRAW_TEXTURE=1`.** The core branch skips NVN's `DrawTexture` without it, and says nothing in the log. In Crysis Remastered the sky was washed out and pink for that reason. This game's `main` has the same routine with its one `DrawTexture` call; that was read in the code. The runs on the core branch had the switch on; off was not tried.

## Tested on

AYN Odin 2, Adreno 740, Turnip 27.0.0-R2 (Vulkan 1.4.367), version 1.3.0, 2026-12-24: two runs, about 7 minutes of them moving. The only windows under 29.9 fps were in the menus and level loads. The highest GPU p90 was 20.8 ms, and there were 0 audio underruns and 0 Vulkan errors.

The same day, on the build with the missing terrain writes fixed: about 25 minutes on the Odin 2 (29.8 to 30.2 fps in every 5-second window, GPU p90 at most 20.3 ms, 0 underruns) and 30 minutes on an AYN Thor (Adreno 740, same driver; 29.8 to 30.0 fps in every window, GPU p90 at most 17.0 ms, 2 underruns in the first window and 0 after).

2026-12-25, Odin 2: about 45 minutes from the first warehouse to a firefight in Battery Park (tactical visor, decontamination shower, the jump over the missing floor), 30.0 fps in play, GPU p90 at most 21.3 ms, 0 audio underruns. With `fps_limit 30`, 4 minutes from the last checkpoint into the park.

The same day, a tour of all 20 levels on the Odin 2, from `intro` to `convoy`. Each level was started once with the developer command `map` and played for about a minute (walking, turning, firing). The lowest 5-second window was 29.5 to 30.0 fps, except two with one long frame each at a scripted cut: `roosevelt` (28.6 fps) and `cityhall` (22.3 fps, a frame of 1.26 s where the opening film hands over to the level). `terminal`, `centralstation`, `bryantpark`, `timessquare` and `alienvessel` match a PC emulator's picture at the same place.

2026-12-25, a later session on the Odin 2: about 12 minutes in `convoy`, `centralpark`, `terminal` and `madisonsquare`, with `PN_LOCK_SPIN` off and at 50. Every 5-second window in play was 29.8 to 30.0 fps, no frame in play was over 40 ms, and there were 0 audio underruns in play. The switch changes nothing here, so the profile leaves it off. These runs also had the shorter FMOD wait of Crysis Remastered, which made no measurable difference and is not in this profile.

2026-12-26, on the core branch: Retroid Pocket Flip 2 (Snapdragon 865, Adreno 650, TurnipZ v0.5.0, Android 13), an app built from the core branch at `8884761603` with this profile. The app read base and update from their NSP files and prepared the game on the phone in 10 min 2 s. New Campaign works, with its film. About 15 minutes of play:

| Level | fps, 5-second windows: lowest / median | Audio underruns |
|---|---|---|
| `convoy` | 24.1 / 29.7 | 0 |
| `cityhall`, its opening film included | 19.3 / 29.9 | 0 |
| `madisonsquare` | 26.7 / 30.0 | 0 |
| `centralpark` | 29.1 / 30.0 | 0 |

No wrong picture was seen in the levels started through the menu. **This phone does not hold 30 fps everywhere:** the GPU alone needs up to 36 ms a frame. One of 128 starts crashed: [Open: a crash at the start](#open-a-crash-at-the-start-seen-once).

Levels started with the developer command `map` show plain green, blue and purple ground in `centralpark` and green water in others. That comes from the command: a PC emulator shows the same, and the same places are right when the level starts through the menu.

## Open: a crash at the start, seen once

On the Flip 2, 1 of 128 starts ended about 3 seconds in, in the logo film. The main thread asked the film's Flash player for `m_status` (`main+0x2ba9110`) and jumped to address 0 at `main+0x269198`; the film object it read (`+0x50` of the movie) looked like freed memory. The cause is not known, and it did not come back in the 124 starts after it. The Odin 2 and the Thor have not shown it.

## Builds

| Version | Display | `main` | `sdk` |
|---|---|---|---|
| `v196608` | 1.3.0 | `b3967105033acc08a1860971b3a914b2` | `2f08862a30911f87a13b11f7dd0f509d` |

## Starting a new campaign

As in Crysis Remastered, CryNetwork's campaign server asks the offline socket service for a UDP socket. The [rewrite row](profile/patches.tsv) selects CryNetwork's in-process transport at `main+0x3338500` and preserves the port.

## A menu choice could stop the game

A menu choice runs inside the Flash player's lock on the main thread. When the choice loads a level, the load waits for the render thread, and the render thread waits for the same lock to draw the menu. The [rewrite rows](profile/patches.tsv) let the draw try the lock for about 0.1 s and then skip that one draw.

## A level that could stay on its loading screen

The thread that reads files stops when more than 10 MB of read data waits to be unpacked, and puts the request back in its queue. Unpacking makes room again but wakes nobody: the thread goes on when a new request comes. When the main thread waits for a file that is in that queue, no new request comes. Fast storage fills the 10 MB sooner.

This stopped "Recovery" in Crysis Remastered (`0100E66010ADE000`) for good; this game has the same code (`main+0x2bd3720`) and was not seen to stop. The [rewrite rows](profile/patches.tsv) let the thread look again every 5 ms while its queue holds requests. The 10 MB limit stays. The engine of Crysis 3 Remastered (`0100CD3010AE2000`) wakes the thread when room is made, so it has no such row.

## A dialogue that stopped for good

A sound loaded in the background has three flags: 1 background, 2 loading, 4 loaded. The game stores 1, asks FMOD to load, and only then sets 2, with no lock. When FMOD's loading thread is done first, 2 comes back after 4 and stays: the game waits for ever for a voice that is loaded, and the dialogue, with the script behind it, never gets past that line. This stopped the suit's dialogue in Crysis Remastered (`0100E66010ADE000`); this game has the same code and was not seen to stop. The [rewrite rows](profile/patches.tsv) store both bits before FMOD is asked and drop the late write.

## Even frames at 30 fps

The game asks for a new picture on every refresh of the screen (present interval 1) and holds 30 fps with a timer of its own. The host aimed its present times at 60 fps, so nothing kept the frames on every second refresh: the average said 30.0 fps, but some frames stayed up for three refreshes and others for one. `fps_limit 30` in the profile puts the present times on steps of two refreshes ([DM_VK_PRESENT_GRID](../../peanuts-docs/reference/env_switches.tsv)).

On an AYN Odin 2 (60 Hz, Turnip 27.0.0-R2), first warehouse and Battery Park:

| | Frames on screen for 1 / 2 / 3 / 4+ refreshes | Uneven |
|---|---|---|
| Without the limit | 1,277 / 72,292 / 1,431 / 0 | 3.6 % |
| With the limit, loading included | 1 / 6,895 / 1 / 3 | 0.07 % |

## Online service

The game loads `hydra5-nx64.nro` (Saber's online service) with `nn::ro`. It is rewritten with the other modules.

## Shaders

The shaders are in CryEngine `CPCK` v10 caches inside zip paks and in `main`: 22,962 (2,113 vertex, 20,844 pixel, 3 geometry and 2 compute), found in 23 RomFS archives ([file list](shaders/base/shader_files.tsv)). The Rust and Python splitters write the same tables.

## Door glass that ripples is the game's own

The first warehouse's wire-glass panes bend what is behind them, near and far. The material asks for it (`%REFRACTION_MAP`, `RefrBumpScale=0.5`, a wire-weave normal map), and broken panes turn clear. The shader scales the bend by how far the scene lies behind the pane, read from the depth buffer. For each pane the game draws the glass first and the same pane into the depth buffer right after, with no barrier in between for most of them. The host keeps that order, so the depth read is the scene's and the panes always ripple. One PC emulator shows a race there: panes switch between rippled and clear with the view, and one half of a door can ripple while the other half is clear. A frame captured there while the panes were clear shows it: replayed up to the glass draws, the panes ripple as here; with the depth writes that follow, they turn clear, and the pixels change from replay to replay. Not compared with a console.

The thin white lines in the water of the decontamination shower are the game's own too: the water's shader adds a highlight where its normal map changes sign, and a PC emulator draws the same lines.

## Other pictures that are the game's own

- **Bright green water and purple ground.** They appear in `floodedstreets`, `bryantpark` and `centralpark` only when the level is started with the developer command `map`. A PC emulator shows the same colours. Started from the menu, the colours are normal: checked on the Odin 2 in `floodedstreets` and on the PC emulator in `bryantpark` and `centralpark`.
- **Thin curved lines over the picture in `convoy`.** They are water on the visor. A PC emulator draws them at the same moment.

## One cut command list when `prism` starts

The log prints one red line, `command record of size 0 ... the list is cut here`, at every start of `prism` (9 of 9 on the Odin 2). The game draws its loading picture from one fixed piece of command memory. It starts to record the next list there 22 ms after it submitted the one before, and only then waits for that one's fence. The first frame of the level takes about 175 ms to replay, so the replay reaches the older list when its start is already overwritten. A screen recording of the start shows the loading picture, black, then the fade-in, as on a PC emulator, with no stray frame.

## Open

- The transport patch may no longer be needed with a local UDP socket; a start without it has not been tried.
- Sound against picture was measured in two recorded films only: one voice about 0.2 s late, one about 0.03 s early, on the slower audio output used while recording.
- The game turns on conservative rasterization (`SetConservativeRasterEnable`), which the host leaves out. No visible effect was found.
