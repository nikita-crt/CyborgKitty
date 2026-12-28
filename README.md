<div align="center">

<img src="docs/assets/cyborg-kitty.png" alt="Cyborg Kitty — hand-drawn cat head, half fur and half metal plate with a glowing red eye" width="320">

# Cyborg Kitty

**Rengoku II: The Stairway to H.E.A.V.E.N.** (PSP · `ULUS-10127`), on its way to running natively on PC.<br>
The game's MIPS code is translated to C++ ahead of time and compiled for your CPU. No emulator, no JIT.

![Status](https://img.shields.io/badge/status-boots%2C%20in%20progress-orange)
![Platform](https://img.shields.io/badge/platform-Linux-informational)
![C++20](https://img.shields.io/badge/C%2B%2B-20-00599C?logo=cplusplus&logoColor=white)
![Vulkan](https://img.shields.io/badge/graphics-Vulkan-AC162C?logo=vulkan&logoColor=white)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![Crab Recomps](https://img.shields.io/badge/Crab%20Recomps-PSP-e8453c)](https://github.com/topics/crab-recomps)
[![Built on Ocean Crab](https://img.shields.io/badge/built%20on-Ocean%20Crab-e8453c)](https://github.com/nikita-crt/OceanCrab)

[Status](#status) · [Play it](#play-it) · [How it works](#how-it-works) · [Building from source](#building-from-source) · [Roadmap](#roadmap) · [Credits](#credits)

</div>

---

## What is this?

Cyborg Kitty is a static recompilation of **Rengoku II**, a PSP game from my childhood. It began as a personal
challenge: get it running natively within a few days.

It is a fork of **[Ocean Crab](https://github.com/nikita-crt/OceanCrab)**, the SpongeBob's Truth or Square
recomp, and it reuses Ocean Crab's runtime:
- the PSPRecomp translator;
- the Vulkan renderer for the PSP's graphics chip;
- the SDL window and controls;
- SAS audio and the memory stick.

Ocean Crab itself is untouched. Everything specific to Rengoku II lives here, in `profiles/rengoku2`.

<table>
  <tr>
    <td><img src="docs/assets/screenshots/rengoku-title.jpg" alt="Title screen: the Rengoku II logo over the robot, with New Game"></td>
    <td><img src="docs/assets/screenshots/rengoku-menu.jpg" alt="Status menu: the golden android with its head, arms, torso and legs slots"></td>
  </tr>
  <tr>
    <td align="center">Title screen</td>
    <td align="center">Status menu</td>
  </tr>
  <tr>
    <td><img src="docs/assets/screenshots/rengoku-floor1.jpg" alt="Floor 1: the android in a dark corridor, green enemies ahead"></td>
    <td><img src="docs/assets/screenshots/rengoku-floor8.jpg" alt="Floor 8: the android on a stone walkway under a vine-covered arch, clouds behind the glass"></td>
  </tr>
  <tr>
    <td align="center">Floor 1</td>
    <td align="center">Floor 8</td>
  </tr>
  <tr>
    <td colspan="2"><img src="docs/assets/screenshots/rengoku-floor8-psp-look.jpg" alt="Floor 8 again with the PSP look: 480x272 sharp pixels, the screen's grid, scanlines and film grain, next to the F1 graphics menu"></td>
  </tr>
  <tr>
    <td colspan="2" align="center">Floor 8 made to look like a PSP screen (F1 › Settings › Graphics: 1x, PSP screen grid, effects)</td>
  </tr>
</table>

<sub>Title, menu and floor 1 captured at 3× resolution (1440×816) with 4× MSAA.</sub>

> [!IMPORTANT]
> This repository contains **no game code or assets**. You need your own copy of Rengoku II. The translated code
> is generated on your machine from your own decrypted EBOOT, and it is never shared.

## Status

🚧 **Day one: it boots.**

| Step | State |
|---|---|
| Decrypted EBOOT analysed (17,653 functions, 271 PSP system calls) | ✅ |
| Whole game translated to C++ (92 units) and compiled | ✅ |
| Own profile on Ocean Crab's runtime (`Rengoku2Native`) | ✅ |
| Kernel parts SpongeBob never used: semaphores, event flags, sleeping threads, async reads | ✅ |
| Boot: main thread, memory, first GE display lists, controller | ✅ |
| VFPU instructions the translator lacked: `vrnds`/`vrndf1` (random numbers), `vcrs.t`, `vdet.p` | ✅ |
| VBlank interrupt handler (the game counts frames there) | ✅ |
| Game archives (`DATA000–005.BIN`) | ✅ |
| Movies (`sceMpeg`: H.264 + ATRAC3plus in PSMF, decoded with FFmpeg) | ✅ |
| Music (`sceAtrac3plus`, FFmpeg) | ✅ |
| On-screen keyboard for the player's name: type it on the keyboard, pick letters with a controller or click them with the mouse/trackpad (up to 8 letters) | ✅ |
| Purgatorium Mode multiplayer (emulated PSP ad hoc + PTP; local, LAN, or online via 6-letter room codes in F1 › Multiplayer) | ✅ |
| Konami/Hudson logos → title screen → name → first level, menus | ✅ |
| Screen-copy glow effect (textures read from inside the screen) | ✅ |
| Fonts (`sceLibFont`), saving, the rest of the game, DLC | 🔜 |

## Play it

> Linux (x86-64, glibc 2.35 or newer: Ubuntu 22.04 and later) only for now. Early days: the game reaches its first level, but saving, fonts and the rest of the
> game are still missing.

1. Download **`CyborgKitty-x86_64.AppImage`** from the [latest release](https://github.com/nikita-crt/CyborgKitty/releases/latest),
   make it executable (`chmod +x CyborgKitty-x86_64.AppImage`) and open it.
2. **Choose your game**: the `.iso` of your own Rengoku II, USA version (`ULUS-10127`). If the DLC folder
   (`ULUS10127_DATA0000`) sits next to the `.iso`, it comes along.
3. **Give it the decrypted EBOOT** (see below). The launcher finds PPSSPP's copy by itself.
4. **Build**: your game is translated and compiled for your computer, once (about a minute on a 16-thread CPU; the
   AppImage brings its own compiler).
5. **Play**. In the game, F1 opens the settings. The launcher also has a **History** page: how the game was made,
   its debt to Dante's Purgatory, and how it was received.

Everything goes to `~/.local/share/cyborgkitty` (the game's files, the compiled game and the memory stick).

### Getting the decrypted EBOOT

The EBOOT is the game's program. On the disc it is encrypted; the [PPSSPP](https://www.ppsspp.org/download/)
emulator can save a decrypted copy. You only do this once.

1. Open PPSSPP, go to **Settings > Tools > Developer tools** and tick **Dump decrypted EBOOT.BIN on game boot**.
2. Start your `.iso` in PPSSPP and wait until the first screen (the Konami logo is enough). Close PPSSPP.
3. In Cyborg Kitty, press **Look again**. PPSSPP saved it as `ULUS10127.BIN` under `PSP/SYSTEM/DUMP` in its memory
   stick folder; if the launcher does not find it there, press **Choose file** and pick it.

## How it works

```
your EBOOT ──► psp_recomp ──► C++ (one function per guest function) ──► compiler ──► Rengoku2Native
                                                                                          │
                                         PSP system calls (threads, files, GE, audio) ◄───┘
                                         answered by the HLE runtime in profiles/rengoku2/host
```

The PSP's Allegrex CPU code becomes ordinary C++. When the game calls the PSP operating system, the runtime answers
instead ("high-level emulation"). For example, it opens files from your extracted disc and draws the GE command
lists with Vulkan.

### Smooth motion (60 fps)

Rengoku II runs at **30 frames per second**: after each frame it waits for two of the PSP screen's refreshes (60 a
second). Telling it to wait for only one does give 60 fps, but **the whole game then runs twice as fast**, because
every frame moves the world forward by the same fixed step. We checked it: any given frame is the same picture at 30
and at 60. PPSSPP's 60 fps patch has the same problem.

So the game keeps running at 30, and the **renderer draws the missing frames itself**:

```
game frames         N-1                  N                   N+1
screen (60 Hz)  ──── N-1 ──── ½(N-1,N) ──── N ──── ½(N,N+1) ──── N+1 ──►
```

1. When the game finishes frame N, the renderer keeps it instead of showing it right away.
2. On the screen refresh in between, it draws a picture **halfway between N-1 and N**. Each draw in N is paired with
   the same object in N-1: same texture, same target, same number of vertices, and nearest in the world. Their
   positions and matrices are averaged. Characters are averaged after their skeleton has posed them, so animations
   come out smooth too.
3. On the next refresh it shows N itself, as the game drew it.

Some things are left exactly as the game drew them:
- **2D and the HUD**: health bar, map and menus.
- **Camera cuts**: when the camera jumps, there is nothing to blend between.
- **Menus that already run at 60.**
- **Effects with nothing to pair**, such as a glow whose texture changes every frame. These follow the camera only.

**Cost.** Pictures arrive ~17 ms later (one refresh), and the graphics card does twice the work. A GTX 1650 still
holds 60 at 6× resolution with 4× MSAA. The game itself is unchanged: same logic, same timing, same saves.

**Turning it on:** F1 › Settings › Graphics › Motion › *Smooth motion (60 fps)*, or `[Rendering] FrameInterpolation =
true`. It needs the Vulkan window, and it does not work in split screen. Leave it off on slow computers: there,
*Skip frames when the PC falls behind* keeps the game at full speed instead, and the two cannot be on together.

## Building from source

> Linux only for now. You need the same tools as Ocean Crab: CMake 3.20+, Ninja, a C++20 compiler, Vulkan, SDL2 and
> `glslangValidator`.

### 1. Prepare your game files

```
profiles/rengoku2/original/
├── ULUS10127_EBOOT.ELF      ← your decrypted EBOOT
└── PSP_GAME/                ← extracted from your UMD image
    └── USRDIR/ …
```

### 2. Build the translator

```bash
git clone https://github.com/nikita-crt/CyborgKitty.git
cd CyborgKitty
cmake -S . -B out/kitty -G Ninja -DCMAKE_BUILD_TYPE=Release -DPSPRECOMP_PROFILE=rengoku2 -DPSPRECOMP_NATIVE_CPU=ON
cmake --build out/kitty --target psp_recomp
```

### 3. Translate your EBOOT

```bash
./out/kitty/psp_recomp profiles/rengoku2/original/ULUS10127_EBOOT.ELF \
    --auto profiles/rengoku2/generated 0x08804000 0x4000
```

This takes about 5 seconds and writes about 35 MB of C++ in 92 units. Then configure again so CMake picks them up:

```bash
cmake -S . -B out/kitty
cmake --build out/kitty
```

The first build of the generated code takes about 4 minutes on a 16-thread CPU.

### 4. Run

```bash
./out/kitty/profiles/rengoku2/Rengoku2Native \
    --eboot profiles/rengoku2/original/ULUS10127_EBOOT.ELF --game-dir profiles/rengoku2/original
```

Run this way, saves go to `~/.local/share/oceancrab/rengoku2-memstick`, apart from Ocean Crab's (the launcher uses
its own folder). The F1 menu (graphics, audio, controls) comes from Ocean Crab.

To build the launcher and the AppImage yourself: `packaging/appimage/build.sh out/appimage`.

## Roadmap

1. **Run it right**: finish the VFPU, read the game's archives, and get from boot to the title screen and gameplay.
2. **Complete from the start**: movies, music, fonts, save data and the DLC.
3. **Make it nice**: high resolution, widescreen, 60 FPS, controller remapping (much of it already comes from
   Ocean Crab's renderer).

## Crab Recomps

Cyborg Kitty is part of **[Crab Recomps](https://github.com/topics/crab-recomps)**, a family of static PSP recompilations built on Ocean Crab's runtime:

- **[Ocean Crab](https://github.com/nikita-crt/OceanCrab)** — *SpongeBob's Truth or Square*
- **Cyborg Kitty** — *Rengoku II: The Stairway to H.E.A.V.E.N.* (this repo)
- **[Spooky Cerberus](https://github.com/nikita-crt/SpookyCerberus)** — *LEGO Harry Potter: Years 1-4*
- **[Gay Unicorn](https://github.com/nikita-crt/GayUnicorn)** — *Peggle*

## Credits

- **[Ocean Crab](https://github.com/nikita-crt/OceanCrab) / PSPRecomp**: the translator and the runtime this
  project stands on.
- The renderer, SDL layer and SAS audio come, through Ocean Crab, from
  [elmasas/lcs-recomp](https://github.com/elmasas/lcs-recomp) (MIT).
- [PPSSPP](https://github.com/hrydgard/ppsspp): the reference for how the PSP's system calls behave (no code copied).

Rengoku II is © its respective owners. This is a non-commercial fan preservation project, not affiliated with or
endorsed by them.
