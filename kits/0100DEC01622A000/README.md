# Chicory: A Colorful Tale

Build kit for **Chicory: A Colorful Tale** (`0100DEC01622A000`, update `1.0.4` / `v262144`, GameMaker Studio 2 LLVM-Switch YYC, NintendoSDK `13.3.0`).

## Build notes

- Modules: `main`, `subsdk1` (`NintendoSDK_movie`), `sdk` (`subsdk0` `NintendoSDK_OpenGL` is not loaded; the host EGL/GL layer answers `main`'s EGL imports).
- Shaders: `0` NVN shaders — GameMaker renders via OpenGL/EGL and compiles GLSL ES shaders at runtime.
- Core dependency: requires standalone Android EGL window presentation from [`igawa6/peanuts-native#4372`](https://github.com/igawa6/peanuts-native/pull/4372) (planned for `0.3.0`). Kept at `min_app = "0.2.3"` in Draft until the core PR lands and its feature ID is registered in both repositories.

## Device testing

- **Device:** AYN Thor Max (Android 13, Adreno 740, Turnip T31v2 / `PurpleVK 27.0.0-devel`).
- **Build:** Isolated core-fix build (`igawa6/peanuts-native#4372`, commit `7bae2ada6`) with unsigned `.pnk` kit (`1.0.0`).
- **Result:** Playable across `38,100+` EGL window frames (~`637 s` / ~`10.6 min`).
  - **Window sizing:** unsized initial EGL window opened at `1280x720` (splash screen full-screen and properly aligned), then transitioned cleanly to `1920x1080` upon `vi::CreateLayer 1920x1080`.
  - **FPS:** `59.8` FPS median (`16.7 ms`, `44` readings: `6.9` at startup, `43.8–61.4` steady), replay worker `0.2 ms` busy / `0.0 ms` game wait, thermal status `0 / 0 / 0`.
  - **GL & audio:** `384/384` `eglGetProcAddress` names resolved (`96` wrapped, `288` forwarded, `0` null); `audio #1`: `1` underrun (`2.7 ms`) across `172,000` callbacks (`86` windows; `0` in the other `85`).
  - **Known notes:** `1` benign `[RED] SystemEvent ... signalled off a guest thread after the game destroyed it: skipped`; user-stopped (`cut_short` in `log_digest`).
