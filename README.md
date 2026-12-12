# Dragon's Crown Pro — Nintendo Switch 2 (KaiHEN)

A setup, configuration, and build guide for **Dragon's Crown Pro** running on **Nintendo Switch 2** via **KaiHEN** (`hbmenu` / Title Takeover).

## Important Performance & Boot Notes

* **Initial Boot Time (~1 Minute):** The first launch takes about one minute to pass the initial black and loading screens. Do not close the app while it initializes.
* **Shader & JIT Compilation Stutter:** You will experience brief stutters the first time new animations, spell effects, or particles appear on screen. This is caused by on-the-fly **Mesa shader compilation** and **Box64 JIT translation**. Once cached, repeat animations run smoothly at 60 FPS—do not delete your `cache/` folder once built.

## Requirements

* Nintendo Switch 2 running **KaiHEN**
* **Title Takeover mode** (required for full RAM access; do **not** launch via Applet Mode)
* Fast U3/A2 microSD card (FAT32 preferred for faster CPK streaming)
* Personal legal dump of PS4 **Dragon's Crown Pro** files (`eboot.bin`, `DRACRO.CPK`, etc.)

## Step 1: Game Files & SD Card Setup

1. Dump your legal PS4 copy of **Dragon's Crown Pro** to a `.pkg` file (decrypted fPKG) and unpack it using `orbis-pub-cmd` or `shadPS4`.
2. Alternatively, use the upstream helper scripts (`scripts/prepare_game.py` and `scripts/prepare_image.py`) to unpack and verify your package.
3. Copy the extracted game data into `sdmc:/switch/dragons_crown_pro/game/` on your SD card.
4. Place `dragons_crown_pro.nro` and `nx.ini` inside `sdmc:/switch/dragons_crown_pro/`.

### SD Card Directory Layout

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

## Step 2: Recommended `nx.ini` Settings

Download `nx.ini` from this repository or save these exact settings to `sdmc:/switch/dragons_crown_pro/nx.ini`:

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

* **Important:** Keep `NX_BOOST=1`, `NX_DMEM_MB=2560`, `NX_JIT_MB=32`, and all debug/dump flags set to `0` to avoid out-of-memory crashes and SD card I/O stalls.

## Step 3: Building `dragons_crown_pro.nro` (Switch 2 / `libounce`)

### 1. Install Toolchain & Dependencies
Install **devkitPro** (`devkitA64`, `libnx`, and Switch portlibs):

```bash
dkp-pacman -S switch-dev switch-sdl2 switch-freetype switch-libpng switch-glad switch-mesa switch-libdrm_nouveau switch-zlib
```

* Install the Switch 2 (`libounce` / `ounce-devkit`) toolchain files into your `devkitPro` directory.
* Ensure **CMake**, **Ninja**, **Git**, and **Python 3.10+** are installed.

### 2. Clone the Upstream Repository (No Spaces in Path)
Clone into a directory path without spaces (spaces in folder names break `make` and Ninja build rules):

```bash
cd /c/devkitPro
gh repo clone DevCrashDay/dragons-crown-pro-nx
cd dragons-crown-pro-nx
```

### 3. Load Switch 2 Environment Variables
In MSYS2 / bash, export your toolchain paths and `PKG_CONFIG_PATH` so CMake finds `switch-sdl2` and portlibs properly:

```bash
export DEVKITPRO=/opt/devkitpro
export DEVKITA64=$DEVKITPRO/devkitA64
source $DEVKITPRO/switch2vars.sh
export PKG_CONFIG_PATH="$DEVKITPRO/portlibs/switch/lib/pkgconfig:$PKG_CONFIG_PATH"
```

### 4. Apply Patches & Switch 2 Memory Adjustments
Ensure the Switch 2 (`libounce`) compatibility adjustments in `src/loader.c` and the upstream patches (`patches/box64-switch.patch` and `patches/mesa-switch.patch`) are applied (note that `tools/build_nx.ps1` applies the Box64 and Mesa patches automatically when building from scratch).

### 5. Configure & Compile (Release / RelWithDebInfo Only)
> **Warning:** Do **not** compile `Debug` builds—unoptimized builds disable Box64 dynarec optimizations and cause severe slow-motion gameplay. Do **not** pass `-StockMesa` if you want `GL_MODE=gles` and Mesa 26.2.4 performance fixes.

**Option A — PowerShell (Windows, builds `box64` and `mesa-switch` automatically):**
```powershell
powershell -ExecutionPolicy Bypass -File tools\build_nx.ps1
```

**Option B — CMake + Ninja (MSYS2 / Linux, once dependencies are built):**
```bash
cmake -B build-nx -G Ninja \
  -DCMAKE_TOOLCHAIN_FILE=$DEVKITPRO/cmake/Switch.cmake \
  -DCMAKE_BUILD_TYPE=RelWithDebInfo \
  -DUSE_STOCK_MESA=OFF

cmake --build build-nx -j$(nproc)
```

### 6. Copy the `.nro` to Your SD Card
```bash
cp build-nx/dragons_crown_pro.nro sdmc:/switch/dragons_crown_pro/dragons_crown_pro.nro
```

## Controls & Troubleshooting

* **In-Game Overlay Menu:** Press **`L3 + R3`** (click both thumbsticks together) at any time to open settings.
* **Startup / Loading Crashes:**
  * Launch via **Title Takeover** (hold `R` while opening an installed title), never Applet Mode.
  * Keep `NX_JIT_MB=32`, `NX_SCHED=spread`, and `NX_GPU_THREAD=off` in `nx.ini`.
  * If crashes occur after modifying settings, delete the contents of `sdmc:/switch/dragons_crown_pro/cache/` or back up and clear `sdmc:/switch/dragons_crown_pro/user/savedata/`.
* **Constant Slow-Motion Gameplay:**
  * Confirm `NX_SAFE=0`, `GL_MODE=gles`, and `NX_PERSISTENT_RING=1` are set in `nx.ini`.
  * Confirm the `.nro` was compiled in `RelWithDebInfo` or `Release` mode rather than `Debug`.
* **CMake `PkgConfig::SDL2` Include Path Error:**
  * Install `switch-sdl2` via `dkp-pacman -S switch-sdl2` and verify `PKG_CONFIG_PATH` includes `$DEVKITPRO/portlibs/switch/lib/pkgconfig`.
* **Where to Find Logs:**
  * Game runtime logs: `sdmc:/switch/dragons_crown_pro/logs/`
  * KaiHEN trace/crash logs: `sdmc:/nx2/` and `sdmc:/ns2-trace.log`

## Credits

* Upstream port by **`DevCrashDay/dragons-crown-pro-nx`** on GitHub (forked from **`saulob/dragons-crown-pro-pc`**).
