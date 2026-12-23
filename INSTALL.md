# Installing Max Racer 7 (v0.1.1)

🇬🇧 **English** · 🇪🇸 [Español](INSTALACION.md)

## 1. Requirements

- Windows 10 or 11, 64-bit, and 8.4 GB of free space.
- A graphics card with DirectX 12.
- Your own original copy of Ridge Racer 7 for PS3, **European version
  BCES00009**, as a decrypted ISO or a folder containing `PS3_GAME`.

Nothing else: RPCS3, `EBOOT.elf` and Visual C++ are no longer needed.

## 2. Install

1. Download `MaxRacer7_Instalador_v0.1.1.exe` from
   [Releases](https://github.com/kensaiken/max-racer-7/releases).
2. Open it. If Windows shows "Windows protected your PC", press *More info →
   Run anyway*: the program has no paid Microsoft certificate. Check that the
   window then says **"Official copy, signed by ilesraider"**.
3. Choose your ISO or folder, or drop it on the window. The installer checks
   that it is the right version.
4. Choose where to install and press **INSTALL**.

The game data is copied from your disc, so the ISO is not needed to play.

## 3. The launcher

Open **Ridge Racer 7** from the desktop shortcut.

| Button | What it does |
|---|---|
| PLAY | Starts the game |
| Check for updates | Downloads and installs the latest version; saves, settings and music are kept |
| My music | Opens the folder for your songs |
| Import saves | Brings saves and settings from an older version |
| Open folder | Opens the installation folder |
| Repair | Restores damaged or modified files |
| Uninstall | Removes the game; asks whether to keep your saves |

### Coming from v0.0.8 or older

Install v0.1.1, press **Import saves** and choose your old folder (the one with
`MaxRacer7.exe`). Once you have checked your saves, you can delete it.

## 4. Your own music

1. Press **My music** and copy up to 20 songs there (MP3, M4A, AAC, WMA, WAV or FLAC).
2. Start the game. When choosing the music for a race, switch to **Disc 2**.

The folder is read when the game starts: restart it after adding songs.

## 5. Options

Press **F1**, or **L3 + R3** on the controller. Options marked *RESTART*
apply after restarting the game (Advanced > Restart the game).

**Language:** System > Game language: English, French, German, Italian or
Spanish, texts and voices. By default it follows Windows.

DLSS anti-aliasing and AMD FSR 3 frame generation work on both DirectX 12 and
Vulkan, and can be combined. NVIDIA DLSS frame generation needs DirectX 12 and an
RTX 40/50.

### Controls

XInput (Xbox) controller recommended. Keyboard:

| Key | PS3 button |
|---|---|
| Arrows | D-pad |
| Z | ✕ (cross) |
| X | ○ (circle) |
| A | □ (square) |
| S | △ (triangle) |
| Q / W | L1 / R1 |
| 1 / 2 | L2 / R2 |
| Enter | START |
| Tab | SELECT |
| F11 / Alt+Enter | Toggle fullscreen |

## 6. Troubleshooting

| Symptom | Fix |
|---|---|
| "The European version, BCES00009, is needed" | Your copy is from another region; it is not supported. |
| "Encrypted ISO" | Use a decrypted ISO, or the disc folder. |
| "Modified or unofficial copy" | Download it again from [Releases](https://github.com/kensaiken/max-racer-7/releases). |
| `MaxRacer7.exe` says the game is not installed | That file is only the program: open the installer. |
| Disc 2 is greyed out | The music folder was empty when the game started. Add songs and restart. |
| Black screen or crash | Open an [issue](https://github.com/kensaiken/max-racer-7/issues) with `juego\informe_error.txt` or `juego\log_err.txt`, and your GPU model. |
| Black window in OBS | Use **Window Capture** instead of Game Capture. |

## Support the project

[patreon.com/cw/ilesraider](https://www.patreon.com/cw/ilesraider/membership)
