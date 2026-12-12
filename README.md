# Dragon's Crown Pro — Nintendo Switch 2 (KaiHEN)

A Nintendo Switch 2 setup and configuration guide for **Dragon's Crown Pro** running via **KaiHEN** (`hbmenu` / Title Takeover).

---

## ⚠️ Important Performance & Boot Notes

* **Initial Boot Time (~1 Minute):** Please be patient on launch—it takes **approximately 1 minute** to load past the initial black/loading screens and reach the title screen. Do not close the app while it initializes.
* **Shader & JIT Compilation Stutter:** You will experience brief stutters the first time new animations, spell effects, or particles appear on screen. This is caused by on-the-fly **Mesa shader compilation** and **Box64 JIT translation**. Once cached, repeat animations will run smoothly at 60 FPS—do not delete your `cache/` folder once built.

---

## 📋 Requirements

* Nintendo Switch 2 running **KaiHEN**
* **Title Takeover mode** (required for full RAM access; do **not** launch via Applet Mode)
* A fast SD card (U3 / A2 recommended; FAT32 preferred for faster CPK streaming)
* Your own legal dump of **Dragon's Crown Pro** (PS4) game files

---

## 📦 Step 1: Extracting the PS4 Game Files

1. Dump your legal PS4 copy of **Dragon's Crown Pro** to a `.pkg` file (or use your extracted game directory).
2. Unpack the `.pkg` using a PS4 PKG extraction tool (such as `orbis-pub-cmd`, `pkg_extract.py`, or `shadPS4`'s built-in PKG extractor).
3. Locate the extracted game data folder containing `eboot.bin` and the game archives (including `DRACRO.CPK`).
4. Copy the extracted game contents into `sdmc:/switch/dragons_crown_pro/game/` on your SD card.

---

## 📁 Step 2: SD Card Setup

Ensure your SD card directory structure matches the layout below:

```text
sdmc:/
└── switch/
    └── dragons_crown_pro/
        ├── dragons_crown_pro.nro
        ├── nx.ini
        └── game/
            ├── eboot.bin
            └── DRACRO.CPK (and remaining extracted game folders)
```

---

## ⚙️ Step 3: Recommended `nx.ini` Configuration

Download `nx.ini` from this repository (or create `sdmc:/switch/dragons_crown_pro/nx.ini`) with the following settings for stable 60 FPS frame pacing and crash-free booting on KaiHEN:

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

---

## 🛠️ Building `dragons_crown_pro.nro` from Source

1. **Install Prerequisites:**
   * Install **devkitPro** (`devkitA64`, `libnx`, and Switch portlibs) along with **CMake**, **Ninja**, and **Python 3**.
   * Ensure your Switch 2 (`libounce`) toolchain environment variables (`DEVKITPRO`, `DEVKITA64`) are configured.
2. **Clone the Upstream Source Repository (`DevCrashDay/dragons-crown-pro-nx` on GitHub):**
   ```bash
   gh repo clone DevCrashDay/dragons-crown-pro-nx
   cd dragons-crown-pro-nx
   ```
3. **Compile the `.nro` (Release / RelWithDebInfo):**
   * Run the Switch build script (do **not** use `-StockMesa` or a `Debug` CMake preset, as unoptimized builds will run in slow motion):
   ```powershell
   .\tools\build_nx.ps1
   ```
   * Alternatively, if configuring CMake manually, explicitly set the build type to `Release` or `RelWithDebInfo`:
   ```bash
   cmake -B build-nx -G Ninja -DCMAKE_BUILD_TYPE=RelWithDebInfo
   cmake --build build-nx
   ```
4. Copy the compiled `dragons_crown_pro.nro` to `sdmc:/switch/dragons_crown_pro/`.

---

## 🎮 Controls & In-Game Menu

* Press **`L3 + R3`** (click both thumbsticks together) at any time in-game to open the configuration overlay.

---

## 🔧 Troubleshooting

* **Crashes on launch or at *Now Loading*:**
  * Make sure you are launching via **Title Takeover** (hold `R` while launching an installed title), not Applet Mode.
  * Verify `NX_SCHED=spread`, `NX_GPU_THREAD=off`, and `NX_JIT_MB=32` are set in `nx.ini`. Increasing `NX_JIT_MB` above `32` can trigger out-of-memory crashes.
  * If a crash corrupts cached shaders, delete the contents of `sdmc:/switch/dragons_crown_pro/cache/` and relaunch.
  * If crashes occur while mounting save data, back up and clear `sdmc:/switch/dragons_crown_pro/user/savedata/` so the game can generate a fresh save.
* **Game runs in constant slow motion:**
  * Check that `NX_SAFE=0`, `GL_MODE=gles`, and `NX_PERSISTENT_RING=1` are active in `nx.ini`.
  * Confirm the `.nro` was compiled in `Release` or `RelWithDebInfo` mode rather than `Debug`.
* **Periodic frame drops or micro-stuttering:**
  * Set `VSYNC=1` in `nx.ini` to lock frame pacing to 60 FPS.
  * Ensure `STALL_DUMP=0`, `GL_DEBUG=0`, and `FRAME_DUMP=0` are set so debug logging does not stall SD card I/O.
* **Where to find logs:**
  * Game runtime logs: `sdmc:/switch/dragons_crown_pro/logs/`
  * KaiHEN system/trace logs: `sdmc:/nx2/` or `sdmc:/ns2-trace.log`

---

## 🙏 Credits

* Upstream port by **`DevCrashDay/dragons-crown-pro-nx`** on GitHub
