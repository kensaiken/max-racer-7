<p align="center">
  <img src="assets/banner.webp" alt="Max Racer 7 - Native Port" width="100%">
</p>

# Max Racer 7

🇬🇧 **English** · 🇪🇸 [Español](README.es.md)

A native PC (Windows) port of the PS3 racing game **Ridge Racer 7**, built by
statically recompiling the game's executable on top of a custom C/C++ runtime
(based on [ps3recomp](https://github.com/sp00nznet/ps3recomp)). It is not an
emulator: the game code is translated to native x86-64 code and rendering goes
through DirectX 12.

> **Version v0.0.8 — early development stage (alpha).**
> It boots, plays the videos and reaches the menus and races, but there are
> graphical, video and performance issues. It is not yet playable from start
> to finish.

## What's new in v0.0.8

- **Fixed:** nitro flames, drift smoke, confetti and other particles now show.
- **Fixed:** boot logo hang; it is now very rare.
- **Fixed:** red screen when you get a new car.
- **Fixed:** remaining crackles in the race music.
- **Fixed (to be confirmed):** headlights showing through the road in replays.
- **New:** internal resolution 2x/3x (F1 > Graphics; applies on restart).
- **Fewer hitches:** from the second session on, no stalls the first time
  something appears (nitro, a new track...).

Full changelog: [Releases](https://github.com/kensaiken/max-racer-7/releases)
or `CAMBIOS.txt` inside the zip.

## ❤️ Support the project

If you want the port to keep moving forward with new updates, you can support
it on Patreon:

**👉 [patreon.com/cw/ilesraider](https://www.patreon.com/cw/ilesraider/membership)**

## Download

Get the latest zip from
[Releases](https://github.com/kensaiken/max-racer-7/releases).

**The package does not include the game.** You need your own original copy
(European disc **BCES00009**).

## Installation

Full guide: [INSTALL.md](INSTALL.md). Quick version:

1. Install the [Visual C++ Redistributable x64](https://aka.ms/vs/17/release/vc_redist.x64.exe).
2. Extract `MaxRacer7-v0.0.8.zip` to a folder.
3. Copy the **decrypted EBOOT.elf** from your disc to `game\EBOOT.elf`
   (with RPCS3: *Utilities → Decrypt PS3 Binaries* on `PS3_GAME\USRDIR\EBOOT.BIN`).
4. Run `Iniciar.bat` and point it at your ISO or disc folder:
   `Iniciar.bat -Disco "D:\Games\RR7.iso"`

## Status (v0.0.8)

| Area | Status |
|---|---|
| Game code execution (PPU + SPU) | OK |
| Loading and streaming data from disc | OK |
| Videos (MPEG-2 via FFmpeg) | OK, occasional glitches |
| Menus and HUD | OK |
| 3D races | Working, with graphical glitches |
| Performance | Steady ~60 fps in races |
| Particle effects (smoke, sparks, nitro flames) | OK |
| Trackside video screens | Stay frozen |
| Audio (music, effects, voices) | OK |
| Options | F1 menu (display, vsync, anisotropic, FPS, 2x/3x resolution); F11 or Alt+Enter = fullscreen |
| Boot | OK (logo hang very rare: close and reopen) |

To record with OBS, use **Window Capture**.

## Requirements

- Windows 10/11 64-bit
- DirectX 12 capable GPU
- XInput controller recommended (keyboard works too, see [INSTALL.md](INSTALL.md#controls))

## Reporting bugs

Open an [issue](https://github.com/kensaiken/max-racer-7/issues) with a
description, your GPU and the `log_err.txt` file created next to the
executable.

## Technical documents (Spanish)

- `INFORME_FASE4A.md` — full technical log.
- `ESTADO.md` — status and to-do.
- `INFORME_FASE1.md`, `PLAN_FASE2.md`, `FORMATOS.md`, `COMPILACION.md`, `DEPURACION.md`, `LEGAL.md`.

## Legal notice

Unofficial project, not affiliated with Bandai Namco or Sony. Neither this
repository nor the downloads include the original EBOOT, game data, textures,
music, videos, keys or firmware: all of that comes from the user's own copy.
"Ridge Racer" is a trademark of Bandai Namco; "PlayStation" is a trademark of
Sony Interactive Entertainment. More details in [LEGAL.md](LEGAL.md) (Spanish).
