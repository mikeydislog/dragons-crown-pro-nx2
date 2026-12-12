
Dragon's Crown Pro — Nintendo Switch 2 (KaiHEN)

A Nintendo Switch 2 setup and configuration guide for Dragon's Crown Pro running via KaiHEN (hbmenu / Title Takeover).

⚠️ Important Performance & Boot Notes

• Initial Boot Time (~1 Minute): Please be patient on launch—it takes approximately 1 minute to load past the initial black/loading screens and reach the title screen. Do not close the app while it initializes.
• Shader & JIT Compilation Stutter: You will experience brief stutters the first time new animations, spell effects, or particles appear on screen. This is caused by on-the-fly Mesa shader compilation and Box64 JIT translation. Once cached, repeat animations will run smoothly at 60 FPS—do not delete your cache/ folder once built.

📋 Requirements

• Switch 2 console running KaiHEN.
• Title Takeover mode for full memory access (avoid Applet Mode).
• Fast U3/A2 microSD card formatted as FAT32.
• Personal backup of PS4 Dragon's Crown Pro files (eboot.bin, DRACRO.CPK).

📦 Step 1: Game Files & SD Card Setup

1. Extract your legal PS4 .pkg backup using a PKG unpacker (orbis-pub-cmd or shadPS4).
2. Copy the extracted data (eboot.bin and DRACRO.CPK) to sdmc:/switch/dragons_crown_pro/game/.
3. Place dragons_crown_pro.nro and nx.ini inside sdmc:/switch/dragons_crown_pro/.

⚙️ Step 2: Recommended nx.ini Settings

Download `nx.ini` from this repo or save these core settings in `sdmc:/switch/dragons_crown_pro/nx.ini`:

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

Use code with caution.
(Also keep NX_BOOST=1, NX_DMEM_MB=2560, NX_JIT_MB=32, and all debug/dump flags set to 0, matching the nx.ini file in this repository.)

🛠️ Step 3: Building dragons_crown_pro.nro (Switch 2 / libounce)

1. Prepare Environment:
	• Install devkitPro (devkitA64, libnx, Switch portlibs), CMake, Ninja, and Python 3.
	• Set up the Switch 2 (libounce / ounce-devkit) toolchain variables (DEVKITPRO, DEVKITA64, switch2vars.sh).
	• Clone into a folder path without spaces (e.g., C:\devkitPro\dragons-crown-pro-nx).
2. Clone & Patch Source:
	• Clone DevCrashDay/dragons-crown-pro-nx using gh repo clone DevCrashDay/dragons-crown-pro-nx.
	• Apply Switch 2 (libounce) compatibility changes to src/loader.c alongside patches/box64-switch.patch and patches/mesa-switch.patch.
3. Compile Release Build:
	• Run .\tools\build_nx.ps1 without -StockMesa, or configure CMake manually with -DCMAKE_BUILD_TYPE=RelWithDebInfo (never use Debug mode, which causes slow-motion gameplay).
	• Copy the built dragons_crown_pro.nro to sdmc:/switch/dragons_crown_pro/.

🎮 Controls & Troubleshooting

• Overlay Menu: Press L3 + R3 together in-game to open settings.
• Startup / Loading Crashes: Launch via Title Takeover (hold R on a game title). Keep NX_JIT_MB=32 and NX_SCHED=spread. If crashes occur, clear sdmc:/switch/dragons_crown_pro/cache/ or back up and reset user/savedata/.
• Slow Motion: Verify NX_SAFE=0, GL_MODE=gles, and a RelWithDebInfo/Release build.
• Logs: Check sdmc:/switch/dragons_crown_pro/logs/ for game logs and sdmc:/nx2/ or sdmc:/ns2-trace.log for KaiHEN logs.

🙏 Credits

• Upstream port by DevCrashDay/dragons-crown-pro-nx on GitHub.
Select everything above (from # Dragon's Crown Pro down to the credits line), paste it into your README.md on GitHub, and click Commit changes—let me know once it's saved!
