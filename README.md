# Supafaust for Gamuroid (Android)

The Super Nintendo core shipped in the **Gamuroid** Android app. This repository holds the complete source of that
core, including the script that builds it.

It is a modified copy of [libretro/supafaust](https://github.com/libretro/supafaust), the libretro port of
`snes_faust`, the fast SNES module of [Mednafen](https://mednafen.github.io) by the Mednafen Team. All credit for the
emulator goes to them. The changes here are small and only make it behave inside Gamuroid.

This project is not affiliated with Mednafen, libretro or Nintendo. Please report problems found here to this
repository, not to Mednafen or libretro. No game is included, and none can be provided.

## Which source is in which app version

Every binary we ship is built from a tag of this repository.

| Tag | Upstream commit it is based on | Used in |
| --- | --- | --- |
| `gamuroid-snes-1` | [`642d1d1`](https://github.com/libretro/supafaust/commit/642d1d1b6684aa7e306a02a89885f3f5456a5157) | Gamuroid for Android, the first version with Supafaust |
| `gamuroid-snes-2` | [`642d1d1`](https://github.com/libretro/supafaust/commit/642d1d1b6684aa7e306a02a89885f3f5456a5157) | Gamuroid for Android, fixes Supafaust SNES cheat `SIGABRT` crash (`GAMUROID_SNES_v2`) |

The core's version text ends with the short commit hash it was built from.

## What is different from upstream

Changed on 2026-12-13, marked `GAMUROID_SNES_v1` in the code, and updated on 2026-12-14 (`GAMUROID_SNES_v2`). To see the exact changes:
`git diff 642d1d1 gamuroid-snes-2`.

| File | Change | Why |
| --- | --- | --- |
| `libretro.cpp` | `retro_init()` works again after `retro_deinit()` | The app keeps the library loaded, so a second game in one session stopped on an assertion |
| `libretro.cpp` | Loading a game, saving a state and loading a state catch every C++ exception, log it and return `false` | A frontend cannot catch an exception from a C function, so the whole app would close |
| `libretro.cpp` | A save state smaller than the core's own state size is refused | It would be read past its end |
| `libretro.cpp` | `retro_run()` / `retro_cheat_set()` / `Cleanup()` catch exceptions per token, split multi-line/`+`/`,` cheat blocks, try all decoders before discarding malformed entries, and clear cheat state on unload | Entering a Game Genie, PAR, multi-line, or typo cheat previously let `Mednafen::MDFN_Error` escape `extern "C" retro_run()` and abort the process (`SIGABRT`) |
| `mednafen/mthreading/MThreading_POSIX.cpp` | The timed wait uses `pthread_cond_timedwait()` on a monotonic clock below API 28 | The function used upstream exists only from Android 9; the app supports Android 7 |
| `gamuroid/build_android.sh` | New | Builds the binary we ship |
| `README.md` | New. The original text is in [README.upstream.md](README.upstream.md) | |

## Build

Needs the Android NDK r27 (27.0.12077973) on macOS or Linux.

```bash
git clone https://github.com/dmnhat97/gamuroid-supafaust.git
cd gamuroid-supafaust
git checkout gamuroid-snes-2
ANDROID_NDK_HOME=/path/to/ndk/27.0.12077973 bash gamuroid/build_android.sh
```

The result is `out/libmednafen_supafaust_libretro_android.so`: arm64-v8a, Android 7.0 (API 24) or newer, with 16 KB
page alignment. The script checks the alignment and that the changes above are in the binary.

## Good to know

- Files: `.sfc`, `.smc`, `.swc`, `.fig`.
- Special chips listed by upstream: DSP-1, DSP-2, CX4, SuperFX, SA-1, S-DD1, MSU1. Games that need another chip may not
  run.
- The core pins its two threads to CPU 0 and 1 by default, which are the slow cores of most phones. Gamuroid sets
  `supafaust_thread_affinity_emu` and `supafaust_thread_affinity_ppu` to `0x0`, which leaves this to Android.
- Save states of other SNES cores (Snes9x, bsnes) cannot be loaded. In-game saves (`.srm`) are plain cartridge RAM.

## License

Supafaust is free software: you can redistribute it and/or modify it under the terms of the **GNU General Public
License, version 2**, or (where a file's own notice says so) any later version. The changes made here are under the
same terms, version 2 or later. The full text is in [COPYING](COPYING), and each source file keeps its original
copyright notice.

It is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU General Public License for more details.

Copyright (C) Mednafen Team and the libretro contributors. Changes: copyright (C) 2026 dmnhat97.
