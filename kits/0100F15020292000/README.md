# Laika: Aged Through Blood

<!-- games table row: sdk=16.2.6 | engine=Unity 2021.3.29f1 IL2CPP, FMOD -->

- **Status:** Supported on Android (base game `v0`, tested on realme RMX3853 / Adreno 732, 7.3 GB RAM, `peanuts-native-0.2.3`).
- **Title ID:** `0100F15020292000`
- **Build:** `v0` (display version unknown; dump had no control data)
  - `main`: `ee83530aab8dd9654ef22cec50885e5c`
  - `subsdk0` (`NintendoSDK_movie`): `220d36873cbb6d5dc39a9a37127ea80d`
  - `sdk` (`nnSdk`): `a5cb2175cad2ca2afdd4c13577dbd079`
- **Engine / SDK:** Unity 2021.3.29f1 IL2CPP, NVN, FMOD, SDK 16.2.6
- **RomFS:** 238 files, 6.10 GB (`Data/resources.assets.resS` marker)
- **Shaders:** 5,357 total (compute 93, geometry 2, pixel 2,633, vertex 2,629; data 5,346, main 11; 93 compute answers; 2,631 variation pairs). All 5,357 translated cleanly on-device (`6,533` SPIR-V modules, valid for `spirv-val`, `22.9 MB` library, targeted split matched byte for byte).
- **Memory (measured):**
  - `mem_reserve 0x140000000`, `mem_alias 0x118000000`, `sys_resource 0x1000000`, `address_space 39`.
  - Guest alias region mapped up to **2.76 GB** (inside `app_pool` 3.21 GB), with sparse virtual addresses reaching **+9.00 GB** (`address_space 39` is required).
  - About **0.97–1.02 GB** of live images are GPU-written, so `DM_VK_TEX_SOFT=1` saves only **0.4–4.1 MiB** on this game.
- **Tested on realme RMX3853 (QTI SM7675, Adreno 732, 7.3 GB RAM, Android 17, handheld mode):**
  - **Qualcomm system (`fbaa41a131`) + RAM saver (`DM_MEM_FILEBACK_KINDS=shader,texture`) + `DM_APP_POOL_MB=2048` + `DM_VK_PRESENT_SGSR=0`:** best result — **30.1 fps** median (`p50 33.18 ms`, `p95 35.52 ms`), **8/3,588 dropped (0.22%)**, **0 audio underruns**, **353/618 MiB** host footprint, green thermals, 0 crashes, 0 `[RED]`.
  - **Qualcomm system baseline (`DM_VK_IMG_LIMIT_MB=3072`):** 30.2 fps median over 9,322 frames, 226/446 MiB host footprint, 1,685/2,650 MiB GPU memory, 0 crashes.
  - **Turnip PurpleVK T31v2:** 30.2 fps median over 14,086 frames, GPL working (54 linked in 4.3 ms), but ~2.0 GB host + 3.0–3.2 GB GPU memory triggered one Android OOM kill on 7.3 GB RAM without RAM saver.
  - **Turnip v27.0.0-R4-patched:** 30.1 fps median over 6,884 frames, 230 dropped, yellow throttle ×6, 2,082 MiB host + 3,356 MiB GPU memory peak.
  - **Qualcomm 886.6:** 4,987 MiB host footprint peak, red throttle ×3 in 52 s, 23 fps median, no `VK_EXT_memory_budget` or GPL (avoid).
- **Recommended settings on 7–8 GB RAM phones:** system driver, `Texture cache limit` on Auto (`DM_VK_IMG_PSI=1`), **RAM saver** on (`DM_MEM_FILEBACK_KINDS=shader,texture`), optional `DM_APP_POOL_MB=2048`, and `DM_VK_PRESENT_SGSR=0` for lower GPU power.
- **Open:** Test longer sessions (10+ min) and 60 FPS pacing (`present_interval display`, since active GPU busy is 3–7 ms); confirm display version from `control.nacp`; prewarm seeds not yet attached.
