# Dragon's Crown Pro - Switch 2 (KaiHEN) Setup & Build Guide

Complete guide for compiling, configuring, and running **Dragon's Crown Pro** natively on **Nintendo Switch 2** under **KaiHEN** (`hbmenu` / Title Takeover).

## Important Boot & Performance Notes

* **Initial Startup Delay (~1 Minute):** Expect roughly 60 seconds of black or loading screens on launch before the title screen appears. Leave the console running while initialization finishes.
* **First-Time Animation Stutter:** Brief hitches occur whenever new spells, effects, or animations play for the first time. On-the-fly Mesa shader compilation and Box64 ARM64 dynamic translation cause this delay; once cached, repeat actions hold 60 FPS. Keep your `cache/` directory intact.

## Prerequisites

* Nintendo Switch 2 running **KaiHEN**
* **Title Takeover** launch mode (hold `R` while starting an installed game for full RAM access; avoid Applet Mode)
* Fast U3/A2 microSD card formatted as **FAT32**
* Legal decrypted PS4 backup of Dragon's Crown Pro

## 1. Switch 1 vs. Switch 2 (`libounce`) Build Differences

A standard Switch 1 `.nro` will not boot properly on Switch 2 because of kernel ABI, memory layout, and JIT permission differences:

| Component | Switch 1 (`libnx`) | Switch 2 (`libounce`) |
| :--- | :--- | :--- |
| **Toolchain & Runtime** | Links stock `libnx` via `switchvars.sh` and `Switch.cmake` | Links `libounce` via `switch2vars.sh` and Switch 2 CMake toolchain flags |
| **JIT Code Memory (`src/loader.c` & Box64)** | Uses Switch 1 `jitCreate` / RWX aliasing workarounds | Uses Switch 2 `libounce` `Jit` (`src_addr` / `rx_addr` / `rw_addr`) code memory alignment and explicit DCache/ICache invalidation |
| **Virtual Address Space & DMEM** | 36-bit user VA space (`NX_DMEM_MB=2560`) | Wider user VA space; `src/loader.c` and `mesa-switch` must reserve guest DMEM and GPU mappings inside valid Switch 2 VA bounds |
| **`.nro` Binary Target** | Standard Switch 1 NRO packaged via `elf2nro` | Switch 2 `libounce`-linked ELF packaged via `elf2nro` for KaiHEN `hbmenu` |

## 2. Preparing Game Assets & SD Card Layout

1. Extract your decrypted PS4 `.pkg` using `orbis-pub-cmd`, `shadPS4`, or the repository's Python helper scripts (`scripts/prepare_game.py` followed by `scripts/prepare_image.py` to generate `boot.bin` and `content.bin`).
2. Copy the extracted game files (`boot.bin`, `content.bin`, `eboot.bin`, `DRACRO.CPK`, etc.) into `sdmc:/switch/dragons_crown_pro/game/`.
3. Place `dragons_crown_pro.nro` and `nx.ini` directly inside `sdmc:/switch/dragons_crown_pro/`.

```text
sdmc:/
└── switch/
    └── dragons_crown_pro/
        ├── dragons_crown_pro.nro
        ├── nx.ini
        └── game/
            ├── boot.bin
            ├── content.bin
            ├── eboot.bin
            └── DRACRO.CPK
```

## 3. Recommended `nx.ini` Settings

Download `nx.ini` from this repository or save these exact values to `sdmc:/switch/dragons_crown_pro/nx.ini`:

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

## 4. Building `dragons_crown_pro.nro` for Switch 2 (`libounce`)

### A. Toolchain & Environment Setup
1. Install devkitPro (`devkitA64`, `libnx`, and Switch portlibs: `switch-sdl2`, `switch-freetype`, `switch-libpng`, `switch-glad`, `switch-libdrm_nouveau`, `switch-zlib`) alongside CMake, Ninja, Git, and Python 3.10+.
2. Overlay the Switch 2 (`libounce`) headers, libraries, and `switch2vars.sh` into your `devkitPro` directory.
3. Choose a working directory path without spaces (for example, `/c/devkitPro/dragons-crown-pro-nx`).
4. Load the Switch 2 build environment in MSYS2 / bash:

```bash
export DEVKITPRO=/opt/devkitpro
export DEVKITA64=$DEVKITPRO/devkitA64
source $DEVKITPRO/switch2vars.sh
export PKG_CONFIG_PATH="$DEVKITPRO/portlibs/switch/lib/pkgconfig:$PKG_CONFIG_PATH"
```

### B. Clone & Apply Switch 2 Patches
1. Clone the upstream repository (`DevCrashDay/dragons-crown-pro-nx` on GitHub) and enter the directory:

```bash
cd /c/devkitPro
gh repo clone DevCrashDay/dragons-crown-pro-nx
cd dragons-crown-pro-nx
```

2. Fetch and patch `box64` (`patches/box64-switch.patch`) for ARM64 dynarec translation.
3. Fetch Mesa dependencies, clone `mesa-switch`, apply `patches/mesa-switch.patch`, and build the OpenGL/GLES 3.2 SDK into `third_party/mesa-switch/` using Meson and Ninja.
4. Update `src/loader.c` and the Switch JIT wrapper so dynamic code allocation (`Jit` `rx_addr` / `rw_addr` mapping, cache flushing, and DMEM base address reservation) targets `libounce` on Switch 2 rather than Switch 1 `libnx` JIT calls.

### C. Configure, Compile & Package `.nro` (Release / RelWithDebInfo)
> **Warning:** Never compile a `Debug` build—unoptimized builds disable Box64 dynarec optimizations and cause permanent slow-motion gameplay. Do not pass `-StockMesa` if you want `GL_MODE=gles` and Mesa 26.2.4 performance fixes.

1. Configure CMake against the Switch 2 (`libounce`) toolchain and custom `mesa-switch` prefix:

```bash
cmake -B build-nx2 -G Ninja \
  -DCMAKE_TOOLCHAIN_FILE=$DEVKITPRO/cmake/Switch2.cmake \
  -DCMAKE_BUILD_TYPE=RelWithDebInfo \
  -DUSE_STOCK_MESA=OFF
```

*(Note: If your `libounce` overlay modifies `Switch.cmake` directly instead of providing a separate `Switch2.cmake`, pass `-DCMAKE_TOOLCHAIN_FILE=$DEVKITPRO/cmake/Switch.cmake` while `switch2vars.sh` is sourced.)*

2. Build the ELF and package `dragons_crown_pro.nro` via `elf2nro`:

```bash
cmake --build build-nx2 -j$(nproc)
```

3. Copy `build-nx2/dragons_crown_pro.nro` to `sdmc:/switch/dragons_crown_pro/dragons_crown_pro.nro`.

## 5. Controls & Troubleshooting

* **In-Game Settings Overlay:** Click `L3 + R3` together at any time to open the configuration menu.
* **Crashes on Startup or *Now Loading*:** Launch via Title Takeover (hold `R` on an installed title, never Applet Mode). Keep `NX_JIT_MB=32`, `NX_SCHED=spread`, and `NX_GPU_THREAD=off` in `nx.ini`. Clear `cache/` or back up and reset `user/savedata/` if a crash corrupts cached shaders or save mounts.
* **Constant Slow-Motion Gameplay:** Confirm `NX_SAFE=0`, `GL_MODE=gles`, and `NX_PERSISTENT_RING=1` are set in `nx.ini`, and verify the `.nro` was compiled in `RelWithDebInfo` or `Release` mode.
* **Missing SDL2 Headers During CMake:** Install `switch-sdl2` via `dkp-pacman -S switch-sdl2` and verify `PKG_CONFIG_PATH` points to `$DEVKITPRO/portlibs/switch/lib/pkgconfig`.
* **Log Locations:** Game runtime logs are saved in `sdmc:/switch/dragons_crown_pro/logs/`; KaiHEN trace and crash logs are located under `sdmc:/nx2/` and `sdmc:/ns2-trace.log`.

## Credits

* Upstream Switch port by `DevCrashDay/dragons-crown-pro-nx` (forked from `saulob/dragons-crown-pro-pc`).
