<!-- games table row: sdk=13.3.0 | engine=Unreal Engine 4, Wwise, CRIWARE -->
# Life is Strange 2 (`0100FD101186C000`)

Update 1.1.0 (v65536) over the base game (v0), SDK 13.3.0, NVN. Modules `main`, `subsdk0` (NintendoSDK_movie) and `sdk`.

**Status: experimental.** The kit starts the game with `-nothreadtimeout`, because all 8 starts without it stopped after the logos (davdxpx/peanuts-kits#716). With that switch set by hand in the app, on test kit 0.1.0, the game was played for 61 minutes, and a later start loaded the save. Kit 1.0.0 differs from it in this one row and has not run on a phone itself: the app takes the row only from a signed kit. Made from the owner's own dump: the survey's provisional profile and a full shader split on a PC (Linux).

## Shaders

40,214 shaders (711 compute, 53 geometry, 30,251 pixel, 9,199 vertex). Many cooked files in `LIS2-Switch-Cooked.pak` do not decode with the current reader (`block 0 does not decode`), the single-block fault igawa6/peanuts-native#2557 (EctoInkDev) describes. No shader is known to be missing: EctoInkDev's split of the base game with that fix found the same number, 40,214.

## Memory

The survey's Unreal layout with a 640 MiB heap region in place of 128 MiB. The 514 MiB startup heap request is EctoInkDev's (igawa6/peanuts-native#3166, base 1.0.0) and seedds/nxnative's (1.1.0) measurement.

It held in every logged run: a 0.50 GB heap in a 0.62 GB region.

## Startup: Unreal's heartbeat check (davdxpx/peanuts-kits#716)

All runs: kit 0.1.0, OnePlus CPH2771 (SM8845, Adreno 829, 12 GB, Android 17), Turnip Gen8 V41 (Mesa 27.0.0-devel git-da3f9ea9b1), app 0.2.3.

| Starts | Settings | Result |
|---|---|---|
| Normal, 1 | 2x, frame generation on, empty shader cache | stopped at about frame 860, 83 s after launch |
| Normal, 7 | 1x, frame generation off, filled shader cache | all stopped at about frame 860 to 880, about 32 s after launch |
| `DM_GAME_ARGS_ADD=-nothreadtimeout`, 2 logged | 1x, frame generation off | 61 minutes of a new game; then 4.5 minutes from the loaded save; no crash |

Three of the seven normal starts at 1x had the switch without its dash (`nothreadtimeout`), which the game ignored.

- **The stop:** `FHeartBeatThread` wrote `0xe0000001` to address 0x3 at `main+0xb70d94`, for thread 0x52, in every normal start. That is Unreal's deliberate stop when a thread's heartbeat is overdue. seedds/nxnative's notes name the same address for this build; EctoInkDev found the same check on the base game (igawa6/peanuts-native#3166).
- **Not the cause:** resolution, frame generation and an empty shader cache.
- **When:** as the logo movies end and the game makes its 1920x1080 swap chain. The `[longframe]` line there (8 of the 10 logs have it) reports 29.2 to 29.5 s of guest sleeps, in the good runs as well. The logos cannot be skipped with A or +.
- **Likely cause**, from EctoInkDev's trace of 1.0.0 (igawa6/peanuts-native#3166): the game thread waits for the logos without refreshing its heartbeat while the check is still off; the check is then switched on and sees the old time before the first frame refreshes it. The limit there is 25 s. Not traced in 1.1.0, where the wait above is longer than that.
- **The fix belongs in the app.** EctoInkDev's candidate, not tested: a fresh heartbeat just before the check is switched on, which keeps the check for real freezes.
- **Until then** the kit has `game_args -nothreadtimeout`. It turns the check off for the whole game.

## The 61-minute diagnostic run

With `-nothreadtimeout`, cutscenes included, from a new game to the trail in the woods: median 29.9 frames a second, 7 of 735 five-second windows under 28; footprint peak 2,490 MiB; 20 save commits. Four `[RED]` lines, all from one moment when the phone's audio output was disconnected.

## Save and reload

With `-nothreadtimeout`: Continue after a full close loaded the save in the right place (2026-12-31).

## Credits

- Pwnguin0: the 1.1.0 profile, shader split and OnePlus runs.
- EctoInkDev: the base-game findings in igawa6/peanuts-native#3166 (heap size, heartbeat check and its cause, shader count).
- seedds/nxnative: the heap size and heartbeat notes for 1.1.0.
