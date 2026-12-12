# Dragon's Crown Pro - Switch 2 Setup & Build Guide

Complete instructions for compiling, configuring, and running **Dragon's Crown Pro** on Nintendo Switch 2 under KaiHEN.

## Important Boot & Performance Notes

* **Initial Startup Delay (~1 Minute):** Expect roughly 60 seconds of black or loading screens on first launch before the title screen appears. Leave the console running while initialization finishes.
* **First-Time Animation Stutter:** Brief hitches occur whenever new spells, effects, or animations play for the first time. On-the-fly shader compilation and ARM64 dynamic translation cause this delay; once cached, repeat actions hold 60 FPS. Keep your `cache/` directory intact.

## Prerequisites

* Nintendo Switch 2 running KaiHEN
* Title Takeover launch mode (hold `R` while starting an installed game for full RAM; avoid Applet Mode)
* Fast U3/A2 microSD card formatted as FAT32
* Legal decrypted PS4 backup of Dragon's Crown Pro

## 1. Preparing Game Assets

1. Extract your decrypted PS4 package using an unpacker such as `orbis-pub-cmd` or `shadPS4`, or run the repository's Python helper scripts (`prepare_game.py` followed by `prepare_image.py`) to verify hashes and build `boot.bin` and `content.bin`.
2. Copy the resulting game files (`boot.bin`, `content.bin`, `eboot.bin`, `DRACRO.CPK`, etc.) into `sdmc:/switch/dragons_crown_pro/game/`.
3. Place `dragons_crown_pro.nro` and `nx.ini` directly inside `sdmc:/switch/dragons_crown_pro/`.

## 2. Recommended `nx.ini` Settings

Use the `nx.ini` file from this repository or save these values to `sdmc:/switch/dragons_crown_pro/nx.ini`:

```ini
NX_SAFE=0
NX_BOOST=1
NX_PERSISTENT_RING=1
GL_MODE=gles
NX_DMEM_MB=2560
NX_JIT_MB=32
NX_SCHED=spread
NX_GPU_THREAD=off
VSYNC=1
STALL_DUMP=0
GL_DEBUG=0
FRAME_DUMP=0
```

## 3. Building `dragons_crown_pro.nro` from Source

### A. Toolchain Setup
1. Install devkitPro (`devkitA64`, `libnx`, and Switch portlibs including SDL2, FreeType, libpng, GLAD, libdrm_nouveau, and zlib) alongside CMake, Ninja, Git, and Python 3.10+.
2. Overlay the Switch 2 (`libounce`) toolchain files into your devkitPro installation.
3. Choose a working directory path without spaces (for example, `C:\devkitPro\dragons-crown-pro-nx`).

### B. Clone & Patch Dependencies
1. Clone the upstream repository (`DevCrashDay/dragons-crown-pro-nx` on GitHub) and enter its folder.
2. Fetch and patch `box64` (`patches/box64-switch.patch`) for ARM64 dynarec translation.
3. Fetch Mesa dependencies, clone `mesa-switch`, apply `patches/mesa-switch.patch`, and build the OpenGL/GLES 3.2 SDK into `third_party/mesa-switch/` using Meson and Ninja.
4. Ensure `src/loader.c` includes the Switch 2 (`libounce`) virtual memory and JIT allocation updates.

### C. Configure, Compile & Package `.nro`
* **Automated PowerShell Build (Windows):** Run `tools\build_nx.ps1` without `-StockMesa`. The script builds `box64` and `mesa-switch`, configures CMake in optimized release mode, compiles the ELF, and invokes `elf2nro` to output `dragons_crown_pro.nro`.
* **Manual MSYS2 / Linux Build:**
  1. Export `DEVKITPRO`, `DEVKITA64`, `PKG_CONFIG_PATH` (`$DEVKITPRO/portlibs/switch/lib/pkgconfig`), and source `switch2vars.sh`.
  2. Configure CMake with `-DCMAKE_TOOLCHAIN_FILE=$DEVKITPRO/cmake/Switch.cmake`, `-DCMAKE_BUILD_TYPE=RelWithDebInfo`, and `-DUSE_STOCK_MESA=OFF`. (Never use `Debug`, which disables dynarec optimizations and causes slow-motion gameplay.)
  3. Build with `cmake --build` to generate `dragons_crown_pro.nro`, then copy it to `sdmc:/switch/dragons_crown_pro/`.

## Controls & Troubleshooting

* **Settings Overlay:** Click `L3 + R3` together in-game to open the configuration menu.
* **Crashes on Startup or Loading:** Confirm you used Title Takeover (not Applet Mode), keep `NX_JIT_MB=32`, `NX_SCHED=spread`, and `NX_GPU_THREAD=off`, and clear `cache/` or back up and reset `user/savedata/` if needed.
* **Slow-Motion Gameplay:** Verify `NX_SAFE=0`, `GL_MODE=gles`, and an optimized `RelWithDebInfo` or `Release` build.
* **Missing SDL2 Headers:** Install `switch-sdl2` via `dkp-pacman` and verify `PKG_CONFIG_PATH` points to `portlibs/switch/lib/pkgconfig`.
* **Log Locations:** Game logs are written to `sdmc:/switch/dragons_crown_pro/logs/`; KaiHEN trace logs are saved under `sdmc:/nx2/` and `sdmc:/ns2-trace.log`.

## Credits

* Upstream Switch port by `DevCrashDay/dragons-crown-pro-nx` (based on `saulob/dragons-crown-pro-pc`).
