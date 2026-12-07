# de Blob — PS Vita fan port (test build)

An unofficial, non-commercial fan port of the PC version of **de Blob** to the PlayStation Vita, by **DR34M1FY**.

> **No game files are included.** You need your **own, legally bought PC copy of de Blob** (for example from Steam)
> and copy its data to your Vita yourself. Do not ask for, or share, game files.

This is an early **test build**: the game boots, the menus work and Last Resort is playable, but expect bugs,
crashes and frame drops. Bug reports and help are welcome. Use the Issues tab and attach the log files (see below).

## Requirements

**Console and firmware**
- A PS Vita (OLED or Slim) or PS TV running **custom firmware / homebrew enabled**: HENkaku Ensō, h-encore or HENlo
  with taiHEN.
- **VitaShell**, to install the VPK.
- About **8 GB free** on `ux0:` for the game data.

**Required plugins and modules**
- **`ur0:data/libshacccg.suprx`**, the Vita's shader compiler. Without it **nothing is drawn** (black screen).
  Install it with **ShaRKBR33D**.

**Strongly recommended**

## Recommended overclock settings

de Blob runs best with an overclock plugin (for example PSVshell). Recommended settings:

| Clock | Recommended | Normal | What it does |
| --- | --- | --- | --- |
| CPU | **500 MHz** | 333 MHz | Game logic, physics and preparing each frame. The most important one: the game is limited by the CPU, and first-time shaders are prepared faster. |
| GPU (ES4) | **222 MHz** | 111 MHz | Draws the picture. |
| BUS | **222 MHz** | 222 MHz | Memory speed between the chips and RAM. |
| XBAR | **166 MHz** | 111 MHz | The internal connection between the parts of the chip. |

- All FPS numbers in this README were measured with these settings.
- Higher clocks use more battery and make the Vita warmer. If you get low-battery warnings early or the Vita gets hot, set the CPU to 444 MHz or play plugged in.

- **A CPU overclock plugin set to 500 MHz** (for example PSVshell). The game is tested at 500 MHz and runs much slower
  at the default clock.

**Optional**
- **CapUnlocker** by GrapheneCt. It unlocks the Vita's 4th CPU core. The port then runs its sound, loading and
  graphics clean-up threads on that core, for less stutter. Without it the game uses the normal cores automatically.

**On your PC**
- Your own copy of **de Blob (PC)**.
- **ffmpeg**, only needed to convert the movies.

## Installation

1. **Install the VPK** (`de_blob_vita_vX.Y.Z.vpk`) with VitaShell.
2. **Copy the game data.** From your PC install (Steam: `steamapps\common\de Blob\Data`), copy the whole `Data` folder
   to your Vita at:
   ```
   ux0:data/deblob/Data
   ```
   You can leave out `Data/Movies`, because the original `.bik.ogv` movies (1.5 GB) can't be played on the Vita.
3. **Convert the movies (optional, but needed for menu backgrounds, the map screen, loading screens and cutscenes).**
   Run the script from `tools/` on your PC. It converts the movies of your own copy to small H.264 MP4 files:
   ```
   convert_movies.bat "C:\Program Files (x86)\Steam\steamapps\common\de Blob\Data\Movies" movies_mp4
   ```
   (Linux/macOS: `./convert_movies.sh "<de Blob>/Data/Movies" movies_mp4`.) Then copy the `.mp4` files to:
   ```
   ux0:data/deblob/Data/Movies
   ```
4. Start **de Blob** from the LiveArea. The first start compiles shaders, so it is slower the first time.

## Settings (optional switch files)

Create these text files in `ux0:data/deblob/`. For files that take a value, put only the number in them.

| File | Effect |
| --- | --- |
| `resolution.txt` | Render resolution in % (default 50). Lower = faster. |
| `drawdistance.txt` | Draw distance in % (default 50). |
| `simdistance.txt` | Simulation distance in % (default 50). |
| `texturesize.txt` | Max texture size: 128 / 256 / 512 / 1024 (default 128). |
| `lightmapsize.txt` | Max lightmap size: 128 – 1024 (default 256). |
| `nomips.txt` | Turns mipmaps off. |
| `nomovies.txt` | Turns movies off. It is created automatically if the game ends during a movie twice. |

## Level status

All ten story levels can be played from start to finish.

| # | Level | Playable to the end | FPS (busy areas) | Notes |
| --- | --- | --- | --- | --- |
| 1 | Last Resort | ✅ Yes | 25–40 | |
| 2 | Uptown | ✅ Yes | 20–30 | |
| 3 | Downtown | ✅ Yes | 30–50 | |
| 4 | The Chroma Dam | ✅ Yes | 30–45 | |
| 5 | Guggentraz Island | ✅ Yes | 25-45 | |
| 6 | The Docklands | ✅ Yes | Smooth | |
| 7 | Hanging Gardens | ✅ Yes | 20-45| Wind-zone crash fixed |
| 8 | Chroma City Fun Park | ✅ Yes | 33–36 | End-of-level crash fixed |
| 9 | Ministry of Ink | ✅ Yes | Smooth | |
| 10 | Lake Raydia | ✅ Yes | 30–45 | Final level; the boss fight is the slowest part (25–30) |

- FPS was measured with a 500 MHz overclock, after the first time through (the first time is slower while shaders are prepared, see Known issues).
- Reports from full play-throughs of the story are very welcome.

## Logs and crash reports

When reporting a bug, attach:
- the newest `ux0:data/deblob/vitaboot_*.log`
- any `ux0:data/psp2core-*.psp2dmp` crash dump from that time

## Credits and legal

- **Port:** DR34M1FY.
- **Based on the OpenToshi decompilation project** by **AdventureT** and **InfiniteC0re**
  (https://github.com/AdventureT/OpenToshi), a decompilation of the Toshi engine. It is used under its license,
  included as [`LICENSE-OpenToshi.md`](LICENSE-OpenToshi.md): non-commercial use only, with credit to its authors,
  and no game assets distributed.
- Original game and Toshi engine: **Blue Tongue Entertainment / THQ**, now owned by **THQ NORDIC**.
- Uses VitaSDK, vitaGL (Rinnegatamante) and Bullet Physics.

**de Blob** is a trademark of its owners. This project is not affiliated with, endorsed by or connected to
THQ Nordic, Blue Tongue Entertainment or Sony. It is free and must never be sold. No copyrighted game files are
included; you must own the game. If a rights holder asks for this project to be removed, it will be.
