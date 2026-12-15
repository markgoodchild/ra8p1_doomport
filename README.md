# Doom on the Renesas RA8P1 (EK-RA8P1): Doom port for an Arm Cortex-M85 microcontroller

[![Doom running on the Renesas EK-RA8P1 with a 7 inch LCD and a PS5 DualSense controller](docs/ra8p1_doom_demo.gif)](https://github.com/markgoodchild/ra8p1_doomport/releases/download/v1.0/ra8p1_doom_demo.mp4)

*Doom on the EK-RA8P1 with the 7" parallel display and a DualSense controller. Click for the full video with sound.*

**Doom running on a Renesas RA8P1 microcontroller.** This is a port of id Software's Doom
to the **Renesas EK-RA8P1 evaluation kit** (R7KA8P1KF MCU, **Arm Cortex-M85 at 1 GHz**). It
outputs to a 7" 1024x600 LCD, takes input from a **PS5 DualSense or PS4 DualShock 4
controller over USB**, and plays sound effects through **USB headphones**. It runs bare-metal
on the MCU (no Linux, no external application processor), using **Renesas FSP 6.5 + FreeRTOS**,
and is built with the Arm LLVM toolchain (ATfE 22.1).

The engine is [doomgeneric](https://github.com/ozkl/doomgeneric) (GPL-2.0, derived from
Chocolate Doom). Everything board-specific is in `src/port`. It plays the shareware
episode (`doom1.wad`) and also runs the full `doom.wad` and `doom2.wad`.

**Highlights**
- Doom on a Renesas RA MCU, running at a steady ~56 fps (the panel refresh rate)
- GLCDC hardware palette (CLUT8), with double buffering in SDRAM synced to vsync
- USB Host HID driver for the Sony DualSense / DualShock 4 (analog sticks, light bar)
- USB Host Audio class streaming (isochronous, 48 kHz stereo) to USB-C or USB-dongle headphones
- WAD stored in octal SPI (OSPI) flash, game runs from SDRAM
- A worked example of GLCDC, OSPI_B, SDRAM, USB Host HID, and USB Host Audio on the RA8P1

*Keywords: Doom port, Doom on microcontroller, Doom on MCU, Renesas RA8, RA8P1, EK-RA8P1,
R7KA8P1, Cortex-M85, Arm Helium, FSP, FreeRTOS, doomgeneric, Chocolate Doom, embedded Doom,
DualSense USB host, USB audio class host, GLCDC, OSPI, LLVM embedded toolchain.*

| Item       | Implementation |
|------------|----------------|
| Display    | 7" 1024x600 parallel RGB panel (RTKLCDPAR1S00001BE) on the Parallel Graphics Expansion Port. GLCDC layer in **CLUT8** mode, so Doom's palette is loaded into the hardware colour table. 320x200 is scaled to 800x600 (4:3) and double-buffered in SDRAM, with page flips on vsync. About 56 fps (panel refresh). |
| Controller | Sony DualSense (PS5) or DualShock 4 (PS4) on the **USB high-speed port**, using FSP USB Host HID (`r_usb_hhid`). The light bar turns red once the controller is recognised. |
| Audio      | Sound effects on **USB headphones** (USB-C digital headphones or a USB audio dongle) on the **USB full-speed port**, using FSP USB Host Audio (`r_usb_haud`). Software mixer, 16 channels, resampled to 48 kHz stereo (falls back to 32/24/16 kHz and mono or 24-bit if needed), streamed isochronously. |
| WAD        | Stored in the external octal flash at `0x90000000` and copied to SDRAM at boot (~1 s). |
| Memory     | Doom zone 24 MB, WAD copy and RAM file system all in SDRAM; D-cache enabled. |
| Console    | `printf` output goes to SEGGER RTT channel 0 (use J-Link RTT Viewer). |

## Getting started

1. **Hardware:** fit the parallel display board on J1 (SW4-6 must be OFF, per the
   EK-RA8P1 user manual), plug the controller into the USB high-speed connector
   with a USB cable, plug USB headphones into the USB full-speed connector (the board must
   be set up to supply VBUS in host mode on that port, see the EK-RA8P1 user manual), and
   connect the debug USB port (J10) to the PC.
2. **Program the WAD (one time):** run the VS Code task **"Flash Doom WAD to OSPI"**,
   or `scripts\flash_wad.bat [path\to\iwad]`. This takes about a minute. To use a
   different IWAD (`doom.wad`, `doom2.wad`, up to 16 MB), pass its path; the game type
   is detected from the WAD's contents.
3. **Build and run:** to skip building, download `ra8p1_doom.hex` from the
   [latest release](https://github.com/markgoodchild/ra8p1_doomport/releases/latest) and program
   it with J-Link or Renesas Flash Programmer. Otherwise build as described below, then download and run with the
   "Renesas GDB Debugging" configuration. A normal download only rewrites the
   internal MRAM, not the WAD.

If the screen shows **"NO IWAD IN OSPI FLASH"** (and the red LED blinks), step 2 hasn't been done.

## Controls

| Button            | In game                         | In menus |
|-------------------|---------------------------------|----------|
| Left stick        | Move / strafe (analog)          | Navigate |
| Right stick       | Turn (analog)                   | -        |
| D-pad             | Move / turn                     | Navigate |
| R2 or Square      | Fire                            | Select   |
| Cross             | Use (doors, switches)           | Select / "Yes" |
| Circle            | -                               | Back / "No" |
| L2 (hold)         | Toggle run (inverts always-run) | -        |
| L3 (click)        | Always-run on/off (default on)  | -        |
| R1 / L1           | Next / previous weapon          | -        |
| Triangle, touchpad| Automap                         | -        |
| Options, PS       | Menu                            | Close menu |
| Create            | Pause                           | -        |

Choosing an empty save slot with Cross names it automatically (e.g. `E1M3 SLOT1`).
Choosing *Quit Game* from the menu restarts the board.

## Port structure

```
doom/engine/            doomgeneric engine sources (third party, built with warnings suppressed)
doom/tools/patch_engine.py  small RA8_DOOM-guarded engine patches (already applied, idempotent)
doom/wad/doom1.wad      shareware IWAD v1.9 (MD5 f0cefca49926d00903cf57551d901abe)
scripts/flash_wad.bat   programs the IWAD into OSPI flash with J-Link
scripts/ra8p1_ospi_reset.JLinkScript  resets the octal flash before J-Link programs it
src/new_thread0_entry.c boot sequence and main game loop
src/port/i_video_ra8.c  GLCDC CLUT8 video, palette, scaling, boot/error screen
src/port/i_input_ra8.c  game pad -> Doom key events, menu repeat, analog axes
src/port/usb_gamepad.c  USB host task, DualSense / DS4 report parsing, light bar
src/port/usb_audio.c    USB host audio task (USBFS): format selection, sample rate, isochronous streaming
src/port/i_sound_ra8.c  Doom sound module: SFX mixer feeding usb_audio.c (music is a silent stub)
src/port/wad_loader.c   OSPI (1S-1S-1S memory mapped) -> SDRAM IWAD copy
src/port/ramfs.c        RAM file system behind fopen() (WAD, default.cfg, save games)
src/port/doom_platform.c  DG_* hooks, SDRAM arena, memory-mapped WAD class, quit/exit
src/port/rtt_log.c      SEGGER RTT console (stdout/stderr)
```

FSP configuration changes (in `configuration.xml`): SDRAM and D-cache enabled; heap 512 KB;
GLCDC (CLUT8 1024x600, panel timings for the 7" display, pixel clock 48 MHz);
OSPI_B unit 0 / CS1 with 4-byte addressing and OCTACLK /4; USB Host HID on USB_IP1 (USBHS)
in full-speed mode (the FSP HHID class does not support Hi-Speed); USB Host Audio (HAUD) on USB_IP0
(USBFS, pins P814/P815, VBUS P407, VBUSEN P500) with callback `usb_audio_callback`; USB Multiport
enabled so each port only registers its own class (otherwise HID grabs headsets with buttons, and
audio would compete for the DualSense's audio interfaces); FreeRTOS dynamic allocation
with Heap 4 (64 KB), and a 64 KB stack for the game thread.

Known limitations:
- **No music**, only sound effects (Doom's MUS music needs an OPL FM synthesiser).
- Only digital USB audio class headphones work; passive (analog) USB-C headphones don't.
- `usb_audio.c` works around two FSP 6.5 HAUD issues: the class check never reports success under
  FreeRTOS (wrapped at run time), and the descriptor helpers only read the low byte of
  `wTotalLength` (descriptors are parsed locally instead).
- **Save games and settings live in RAM** and are lost on reset or power off.

## FAQ

**Can Doom run on a Renesas RA microcontroller?**
Yes. This project runs Doom on the Renesas RA8P1 (Arm Cortex-M85, 1 GHz) on the EK-RA8P1
evaluation kit, at about 56 fps on a 7" 1024x600 display.

**Which hardware do I need?**
An EK-RA8P1 kit, the 7" parallel RGB display (RTKLCDPAR1S00001BE), a PS5 DualSense or PS4
DualShock 4 controller with a USB cable, and optionally digital USB headphones (USB-C or a USB
audio dongle).

**Does it use Linux or an RTOS?**
It doesn't use Linux. It runs on FreeRTOS with the Renesas Flexible Software Package (FSP 6.5)
drivers, directly on the MCU.

**Which Doom versions are supported?**
The shareware `doom1.wad` is included. The registered `doom.wad` and `doom2.wad` (up to 16 MB)
also work once they're flashed to OSPI.

**Can I use a PS5 / PS4 controller with a Renesas RA MCU?**
Yes. `src/port/usb_gamepad.c` uses the FSP USB Host HID class to parse DualSense and
DualShock 4 reports and set the light bar, so it's also usable as a standalone example.

**How do I stream audio to USB headphones from a Renesas RA MCU?**
See `src/port/usb_audio.c`. It uses the FSP USB Host Audio class (`r_usb_haud`) with
isochronous streaming, and includes workarounds for two FSP 6.5 HAUD issues.

---

# Renesas RA CMake Project

This project is generated by RASC.

###  Building via CLI:
Configure: ```cmake -DARM_TOOLCHAIN_PATH="/your/toolchain/path" -DCMAKE_TOOLCHAIN_FILE=cmake/gcc.cmake  -G Ninja -B build/Debug```

- Ex.: ```cmake -DARM_TOOLCHAIN_PATH="C:/LLVMEmbeddedToolchainForArm-17.0.1-Windows-x86_64/bin" -DCMAKE_TOOLCHAIN_FILE=cmake/llvm.cmake  -G Ninja -B build/Debug```
- Ex.: ```cmake -DARM_TOOLCHAIN_PATH="C:/LLVMEmbeddedToolchainForArm-17.0.1-Windows-x86_64/bin" -DCMAKE_TOOLCHAIN_FILE=cmake/llvm.cmake  -DCMAKE_BUILD_TYPE=Release -G Ninja -B build/Release```

Build: ```cmake --build build/Debug```


### Configure via Visual Studio Code
- Set ARM_LLVM_TOOLCHAIN_PATH as an environment variable before starting VS code or alternatively set ARM_TOOLCHAIN_PATH in .vscode/cmake-kits.json
- Select "ARM LLVM kit with toolchainFile" kit in VS Code status bar
- It is recommended to avoid spaces in the toolchain and project paths as they might be interpreted as delimiters by CMake and the other build tools.

Example:

```set ARM_LLVM_TOOLCHAIN_PATH=C:/LLVMEmbeddedToolchainForArm-17.0.1-Windows-x86_64/bin```
```cd "c:/data/Work/workspaces_vscode/ra8p1_doom/" && code .```

- Click build in VS Code status bar
