# Scott Pilgrim EX (`0100D59022590000`)
<!-- games table row: build=1.0.0.15225 | sdk=20.5.17 | engine=FNA / .NET NativeAOT, SDL_GPU -->

Update 1.0.0.15225 (v393216) over the base game (v0), SDK 20.5.17. FNA compiled with .NET NativeAOT (NativeAOT-NX), SDL3, FNA3D on SDL_GPU (Vulkan) with OpenGL as its other driver, FAudio. Modules `main` and `sdk`; NVIDIA's Vulkan and OpenGL drivers (`subsdk0`, `subsdk1`) are not loaded.

## Status

Tested on two phones, with a test app built from Peanuts Native `dev` 15348bac7 plus the two changes under [Picture](#picture):

| Phone | Driver | What ran | 60 cap (median / p95) | 120 cap (median / p95) |
|---|---|---|---|---|
| Motorola Signature, Adreno 829, Android 17 | Turnip T31v2 | training, the robot lab and its boss, the first street, the beach | 16.67 / 17.0 ms | 8.33 / 8.6 ms |
| Galaxy S20 FE (SM-G780G), Adreno 650, Android 13 | Turnip T31v2 | the story opening, training, the first lesson | 16.66 / 17.1 ms (without the patch) | 8.38 / 9.6 ms |

No crash on either. Scene loads show single long frames of 0.2 to 0.5 s.

## What it needs

| Setting | Why |
|---|---|
| `guest_vulkan` | `main` imports one Vulkan function, `vkGetInstanceProcAddr`, and no NVN. The shaders are D3D9 effects (`Content/Shaders/*.fxb`), which MojoShader turns into SPIR-V at run time |
| `game_env DOTNET_GCRegionRange=60000000` | the .NET GC's region range, 1.5 GB as in Absolum (`0100A83022A22000`), the same runtime on SDK 18. Not run without it |
| `game_env FNA3D_FORCE_DRIVER=SDLGPU` | keeps FNA3D on SDL_GPU (Vulkan) instead of its OpenGL driver. Not run without it |
| `stdalloc_cap`, `mem_*` | from Absolum; enough for everything played, not measured further. The overlay shows 0.9 to 1.1 GB for the game on the S20 FE |

## Picture

On a phone whose screen is turned to landscape the game needs two changes in the app, both open as pull requests: [peanuts-native#2344](https://github.com/igawa6/peanuts-native/pull/2344) (without it the picture is sideways) and [peanuts-native#2289](https://github.com/igawa6/peanuts-native/pull/2289) (without it 16:9 is stretched over a wider screen).

## DLC

"Back in the Band" (`0100D59022591001`) is a key: its RomFS holds one marker file, and the content is in the update. The kit needs nothing for it, but the game has to be built again after the DLC is added, or the DLC is not given to it. Checked on the S20 FE up to the story opening: the log reports 1 add-on and the game opens its DLC intro video. The DLC's content itself was not played.

## Frame rate

FNA's constructor sets `IsFixedTimeStep` and a `TargetElapsedTime` of 166667 ticks at `main+0x4308f4`, the only call of its setter, and the loop (`main+0x430fa0`) sleeps until that time has passed. `patches.tsv` makes it 83333 ticks (1/120 s), and the caps are 60 and 120.

Game speed at 120 against the unpatched game at 60, from films of the same button presses on the S20 FE:

| What | 60 | 120 |
|---|---|---|
| Walk left / right | 258 / 260 px/s | 256 / 256 px/s |
| A 0.6 s step | 155 px | 154 px |
| Jump to the end of the landing | 0.93 to 0.96 s | 0.95 to 0.96 s |
| X attack / Y attack | 0.40 / 0.19 s | 0.40 / 0.19 s |
| Story opening, 37 s | 1 | 1.009 |

With the patch and the 60 cap the game keeps its speed too, on the S20 FE: walk 267 / 259 px/s, three jumps of 0.95 s, X 0.40 to 0.43 s, Y 0.18 to 0.19 s, 60.0 fps, median 16.67 and p95 17.4 ms.

## Open

1. Hits, hit pauses and enemy timers were played at 120 but not timed against 60.
2. Longer sessions, local and online co-op, the movies (`Content/Videos/*.ogv`).
3. Other GPUs and Qualcomm's own driver.
