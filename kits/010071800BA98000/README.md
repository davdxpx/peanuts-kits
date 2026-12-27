# Darksiders II Deathinitive Edition

## Status

Experimental Android support. Successfully boots and reaches playable gameplay on Adreno 740.

## Game identification

Title ID: 010071800BA98000

Game version: 0 (base game)

Main build: 173e2edea9e5d9408b125f2cb3436422

SDK build: 3ae34e689d7a35f13cbf42bfd672af8b

Nintendo SDK: 8.2.0

Graphics API: NVN

Middleware: Havok and Wwise

Game engine: Unknown

## Device testing

Device: AYN Odin 2 Portal Base

SoC: Snapdragon 8 Gen 2

GPU: Adreno 740

RAM: 8 GB

Runtime: Peanuts Native 0.2.3

Driver: Turnip T31v2

Tester: Kasderty

The game boots successfully. Initial gameplay, character controls and audio work.

## Performance

The game runs at its original 30 FPS target by default.

Experimental unlocked performance of 40–60 FPS was observed using:

DM_PRESENT_INTERVAL=display

DM_FPS_LIMIT=60

Game speed appeared normal during initial testing.

## Known issues

Graphical issues affecting the character model in the inventory.

Unlocked performance does not consistently hold 60 FPS.

Full gameplay, save/load behavior and long-term stability have not been verified.

Qualcomm system driver remains untested.

## Shaders

The generic GLSLC scanner successfully extracts shaders from darksiders2.nsl.

Unique shaders: 2724

Pixel shaders: 1198

Vertex shaders: 1526

Shader pair entries: 1852

All 2724 shaders translated successfully.

All 3027 generated SPIR-V modules passed Vulkan 1.3 validation.

## Startup memory correction

The initial launch failed because the game's requested heap and rewritten modules exceeded the application memory pool by 13 MiB.

The profile sets mem_used to 0x5200000 (82 MiB), accounting for 78 MiB of modules plus 4 MiB of headroom.

Successful gameplay was observed after this correction.

## Contributors

Kasderty — kit preparation and device testing.
