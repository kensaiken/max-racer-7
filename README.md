<p align="center">
  <img src="assets/banner.webp" alt="Max Racer 7 - Native Port" width="100%">
</p>

# Max Racer 7

🇬🇧 **English** · 🇪🇸 [Español](README.es.md)

A native PC (Windows) port of the PS3 racing game **Ridge Racer 7**, built by
statically recompiling the game's executable on top of a custom C/C++ runtime
(based on [ps3recomp](https://github.com/sp00nznet/ps3recomp)). It is not an
emulator: the game code is translated to native x86-64 code and rendering goes
through DirectX 12 (or Vulkan).

> **Version v0.1.4 — alpha.**
> It installs with a few clicks and runs menus and races at a steady 60 fps,
> but some bugs remain and it has not been verified from start to finish.

## What's new in v0.1.4

- **Fixed:** with frame generation on, dark patches and broken pieces of scenery
  could show for a split second.
- **Lower video memory use** on the heaviest tracks.
- **Displays that are not 16:9:** the title bar no longer shows over the black
  bars in full screen.

## What's new in v0.1.3

- **NVIDIA DLSS modes:** DLAA (best quality), Quality, Balanced and Performance,
  in F1 > Advanced, on DirectX 12 and Vulkan.
- **Fixed:** video memory grew with every race.
- **AMD FSR 3 on Vulkan in a window:** much steadier pacing on 120 Hz displays.

Vulkan has been checked on NVIDIA. On AMD and Intel it is still experimental.
DirectX 12 is the default.

## What's new in v0.1.2

- **Fixed:** the HUD and filters disappeared for a few frames when activating the
  nitro.
- **Displays that are not 16:9:** full screen keeps the aspect ratio, with black
  bars. To stretch it: F1 > Display > "Full screen image".

## What's new in v0.1.1

- **Much better frame generation:** the whole scene now moves.
- **AMD FSR 3 on Vulkan** and **NVIDIA DLSS on DirectX 12**.
- **Lighter FSR 3:** lower CPU use.
- **Fixed:** dots, smudges and tears in the nitro flame, the HUD warping and the
  FPS drops with frame generation.
- **Fixed:** trackside video screens froze from the second lap on.
- **Fixed:** gaps in voices and music. Your own music plays louder.

## What's new in v0.1.0

- **New installer and launcher.** You only need your own copy of the game (ISO
  or folder). RPCS3, `EBOOT.elf` and Visual C++ are no longer needed.
- **Updates from the launcher**, which also imports your old saves.
- **Your own music:** up to 20 songs (MP3, M4A, WMA, WAV, FLAC) on Disc 2 of
  the in-game song list.
- **Game language selector** (F1 > System): English, French, German, Italian and
  Spanish, texts and voices. The F1 menu is now also in English.
- **Frame generation** (60 to 120 fps): AMD FSR 3 on any card, or NVIDIA DLSS on
  RTX 40/50. *Experimental.*
- **Vulkan** and **NVIDIA DLSS (DLAA)**. *Experimental.*
- **Sharper image:** SMAA, sharpening, AMD FSR 1 upscaling, colour enhancement.
- **Everything unlocked** (optional), on a separate save.
- **Redesigned F1 menu**, in 4 tabs.
- **Fixed:** voices and music breaking up after several minutes of play.
- **Fixed:** the hang on the boot logo (0 of 30 boots in testing), the stall on
  the first nitro of each race, "Delete data" freezing the game, and objects
  missing in very busy scenes.
- About 5 seconds less loading per race.

Full changelog: [Releases](https://github.com/kensaiken/max-racer-7/releases).

## ❤️ Support the project

If you want the port to keep moving forward with new updates, you can support
it on Patreon:

**👉 [patreon.com/cw/ilesraider](https://www.patreon.com/cw/ilesraider/membership)**

## Author and official download

**Max Racer 7 — by ilesraider.** The only official download is this repository:
[github.com/kensaiken/max-racer-7/releases](https://github.com/kensaiken/max-racer-7/releases).
It is free. A copy from anywhere else may have been modified or passed off as
someone else's work.

Every release is **digitally signed by ilesraider** (ECDSA P-256). The
installer, the launcher and the game check that signature and show "Official
copy, signed by ilesraider", or a warning if the files were modified. The
launcher also refuses updates without a valid signature.

To check by hand, compare this with the release's `SHA256SUMS.txt`:
`certutil -hashfile MaxRacer7_Instalador_v0.1.4.exe SHA256`

## Installation

1. Download `MaxRacer7_Instalador_v0.1.4.exe` from
   [Releases](https://github.com/kensaiken/max-racer-7/releases).
2. Open it and choose your copy of the game (ISO or folder).
3. Press **INSTALL**, then **PLAY**.

**The game is not included.** You need your own original copy (European disc
**BCES00009**), decrypted. Full guide: [INSTALL.md](INSTALL.md).

## Status (v0.1.4)

| Area | Status |
|---|---|
| Installer, launcher and updates | OK |
| Menus and HUD | OK |
| 3D races | Working, with some graphical glitches |
| Performance | Steady 60 fps (up to 120 with frame generation) |
| Audio (music, effects, voices) | OK |
| Your own music | OK |
| Videos | OK, occasional glitches |
| Trackside video screens | OK (fixed in v0.1.1) |
| NVIDIA DLSS (DLAA, Quality, Balanced, Performance) | OK |
| Frame generation | OK, with an occasional imperfect frame |
| Vulkan | OK on NVIDIA; experimental on AMD and Intel |

To record with OBS, use **Window Capture**.

## Requirements

- Windows 10/11 64-bit, 8.4 GB free
- DirectX 12 capable GPU
- XInput controller recommended (keyboard works too, see [INSTALL.md](INSTALL.md#controls))
- Frame generation: 120 Hz or faster monitor

## Reporting bugs

Open an [issue](https://github.com/kensaiken/max-racer-7/issues) with a
description, your GPU and the `juego\informe_error.txt` file (or
`juego\log_err.txt`) from the installation folder.

## Technical documents (Spanish)

- `INFORME_FASE4A.md` — technical log of the first bring-up (November).
- `ESTADO.md` — status and to-do.
- `INFORME_FASE1.md`, `PLAN_FASE2.md`, `FORMATOS.md`, `COMPILACION.md`, `DEPURACION.md`, `LEGAL.md`.

## Legal notice

Unofficial project, not affiliated with Bandai Namco or Sony. Neither this
repository nor the downloads include the game's executable, data, textures,
music, videos or firmware: all of that comes from the user's own copy.
"Ridge Racer" is a trademark of Bandai Namco; "PlayStation" is a trademark of
Sony Interactive Entertainment. More details in [LEGAL.md](LEGAL.md) (Spanish).
