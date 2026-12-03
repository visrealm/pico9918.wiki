The PICO9918 firmware is the core component - a real-time TMS9918A VDP emulator running on the Raspberry Pi Pico (RP2040 or RP2350). It handles VDP register emulation, VRAM management, scanline rendering, video output, and configuration storage.

For deep technical details about the firmware internals, see [[Firmware Architecture]].

## Contents

* [Downloading Firmware](#downloading-firmware)
* [Installing Firmware](#installing-firmware)
* [Video Output Modes](#video-output-modes)
* [TMS9918A Emulation](#tms9918a-emulation)
* [F18A Compatibility](#f18a-compatibility)
* [V9938 Emulation](#v9938-emulation)
* [Configuration](#configuration)
* [Clock Presets](#clock-presets)
* [Build Status](#build-status)

## Downloading Firmware

Pre-built firmware is available from the [Releases](https://github.com/visrealm/pico9918/releases) page.

Firmware filenames follow the pattern:
```
pico9918[pro][-vgaonly]-v<major>-<minor>-<patch>.uf2
```

Version numbers are hyphenated, not dotted, v1.2.0 appears as `v1-2-0`.

The **combined** UF2 (`pico9918-v1-2-0.uf2`) works on both RP2040 (PICO9918) and RP2350 (PICO9918 PRO) hardware, and is the recommended download for most users. A `pico9918pro-` prefix marks an RP2350-only build.

> [!NOTE]
> One firmware image covers every output. VGA, HDMI and SCART all come from the same file: the dongle is detected at boot and the SCART field rate comes from your saved configuration, so there is no separate SCART download. The `-vgaonly` suffix marks a build compiled without SCART detection, which is a build option rather than a release download.

If you want to build the firmware yourself, see [[Building from Source]].

## Installing Firmware

> [!CAUTION]
> On PICO9918 v1.2 and older, remove the board from your device before connecting USB. On v1.3 and newer hardware (including PRO) that isn't necessary: those can be updated in place, as long as the host system is powered off.

1. Hold the **BOOT** (BOOTSEL) button while plugging the Pico into a PC via USB
2. A new USB drive will appear with the volume label **RPI-RP2** (RP2040) or **RP2350** (PICO9918 PRO)
3. Drag the `.uf2` file onto the drive
4. The Pico will restart and disconnect automatically

The same process is used for:
* Initial firmware installation
* Firmware updates
* Applying configuration files from the [Web-based Configurator](Configurator#web-based-configurator)

> [!NOTE]
> Your configuration lives in its own sector at the top of flash (offset `0x1FF000`), with a second sector below it for a pending display change, so it survives a firmware update. Two things will still reset it: moving the flash to a different Pico model, and any stored value that falls outside its valid range. Settings introduced *after* the firmware you are upgrading from are also written fresh at their defaults rather than carried over.

> [!TIP]
> Nothing you can flash here is unrecoverable. The firmware only ever writes the first 256 KB of flash, so holding **BOOT** and dropping a release UF2 on the drive always gets you back to a working board: including after a bad configuration or an interrupted ROM update.

## Video Output Modes

### VGA (Default)

| Property | Value |
|----------|-------|
| Resolution | 640x480 @ 60Hz progressive |
| Pixel clock | 25.175 MHz |
| Color depth | 12-bit RGB (4 bits per channel, 4096 colors) |
| Scaling | 2x vertical (240 virtual pixels mapped to 480 lines; 1x in 48/60 row modes) |
| Output pins | GPIO 0-13 (sync + RGB) |

This is the default output mode. Connect via the on-board VGA connector (v0.3) or via VGA/HDMI dongle through the FFC connector (v1.2+).

### Digital A/V (HDMI)

HDMI output is provided via the optional [Digital AV Dongle](Digital-AV-(HDMI)-Dongle), which connects through the FFC connector on v1.2+ boards. The dongle provides both video and audio output to any HDMI-compatible display.

### SCART RGBs

SCART RGBs output comes from the [SCART AV Dongle](SCART-RGB-AV-Dongle). The firmware detects the dongle at boot (it bridges the hsync and vsync pins) and switches the output to RGBs. Which field rate you get is a saved setting, not a compile-time choice.

| Mode | Resolution | Field Rate | Setting |
|------|-----------|------------|---------|
| PAL | 720x576i | 50 Hz | SCART mode = PAL (default) |
| NTSC | 720x480i | 60 Hz | SCART mode = NTSC |

Set it under **Output** in the [[Configurator]], along with the display driver (Auto / VGA / SCART) if you need to override detection. SCART modes use 1x vertical scaling (no line doubling) and interlaced output, and they run on their own clock presets: 270 / 324 MHz rather than the VGA 252 / 302.4 / 352 MHz. See [[SCART Output Reference]] for detailed timing and voltage specifications.

## TMS9918A Emulation

The TMS9918A emulation is provided by the [vrEmuTms9918 library](https://github.com/visrealm/vrEmuTms9918) (C99, zero external dependencies).

### Supported Display Modes

| Mode | Resolution | Colors | Sprites | Notes |
|------|-----------|--------|---------|-------|
| Graphics I | 256x192 | 16 colors, 2 per 8x1 block | 32 | Standard game/graphics mode |
| Graphics II | 256x192 | 16 colors, 2 per 8x1 line | 32 | Three independent pattern sections |
| Multicolor | 64x48 (rendered 256x192) | 16 per 4x4 block | 32 | Low-resolution color blocks |
| Text | 240x192 (40 col x 24 rows) | 2 colors | None | 6x8 character cells |
| 80-Column (F18A) | 480x192 (80 col x 24 rows) | 2 colors | 32 | F18A enhanced text mode |

### Sprite System

* Up to **32 sprites** total, with configurable per-scanline limits
* Sprite sizes: 8x8 or 16x16 pixels (register R1 bit 1)
* Sprite magnification: 2x (register R1 bit 0)
* Collision detection via status register bit 5
* 5th-sprite-on-scanline detection via status register bit 6
* Early clock (EC) bit shifts sprite 32 pixels left

### Interrupt Generation

The PICO9918 generates the /INT signal (active low) on the original TMS9918A interrupt pin. Three interrupt sources are tracked in the status register:

| Bit | Flag | Description |
|-----|------|-------------|
| 7 | STATUS_INT | Vertical sync interrupt (cleared on status read) |
| 6 | STATUS_5S | 5th sprite on scanline detected |
| 5 | STATUS_COL | Sprite collision detected |
| 4-0 | | 5th sprite number (when bit 6 is set) |

## F18A Compatibility

The PICO9918 has included F18A-compatible features since firmware v1.0.1 (they first appeared publicly in the `v0.4.1-f18a-preview1` prerelease). The F18A is an FPGA-based TMS9918A replacement created by Matthew Hagerty, and the PICO9918 supports many of its enhanced features.

### Supported F18A Features

* **Unlock/lock mechanism** - Standard F18A unlock sequence via register 57
* **Extended registers** - Standard R0-R7 plus F18A registers R10, R11, R15, R19, R24-R35, R48-R51, R54-R59, R63
* **TMS9900 GPU** - Executes TMS9900 machine code stored in VRAM, implemented in ARM assembly
* **80-column text mode** - Extended text mode via R0 bit 2 (M4)
* **Extended palette** - 64 palette RAM entries with alpha channel
* **16 status registers** - Standard S0 plus F18A extended S1-S15
* **GPU DMA engine** - Block memory operations via command structure at VRAM + 0x8000

The F18A GPU was hand-crafted in ARM assembly by JasonACT (AtariAge), with separate implementations for Cortex-M0+ (RP2040) and Cortex-M33 (RP2350).

[![PICO9918 F18A mode demo](https://img.visualrealmsoftware.com/youtube/thumb/TabTIPL1xQY)](https://youtu.be/TabTIPL1xQY)

## V9938 Emulation

Firmware v2.0.0, in development and not yet released, adds a separate firmware image in which the board can be a Yamaha V9938 instead of a TMS9918A, with the F18A still available on unlock. The standard image is unchanged from v1.3.0. See [[V9938 Emulation]].

## Configuration

The firmware supports persistent configuration stored in flash. Options include:

| Option | Range | Description |
|--------|-------|-------------|
| Clock preset | 0-2 | 252 MHz (default), 302.4 MHz, 352 MHz |
| CRT scanlines | 0-1 | Simulated CRT scanline effect |
| Scanline sprite limit | 0-3 | 4, 8, 16 or 32 sprites per scanline |
| Default palette | 16 x 12-bit RGB | TMS9918A, V9938, Greyscale, Sepia, or custom |
| Diagnostic overlays | 5 flags | Master enable + 4 individual overlay flags |

See [[Configurator]] for how to modify these settings, and [[Diagnostic Overlays]] for detailed overlay documentation.

Configuration is stored at flash address `0x1FF000` (top 4KB of 2MB flash) and survives firmware updates. See [Configuration Storage](Firmware-Architecture#configuration-storage) for the full configuration byte map.

## Clock Presets

| Preset | Clock Speed | PLL | Voltage | Notes |
|--------|------------|-----|---------|-------|
| 0 (default) | 252 MHz | 1512 MHz / 6 | 1.15V | Safe default |
| 1 | 302.4 MHz | 1512 MHz / 5 | 1.20V | Higher performance |
| 2 | 352 MHz | 1056 MHz / 3 | 1.30V | Maximum speed |

> [!WARNING]
> A change to the clock preset, display driver, VGA mode or SCART mode does not take effect until the next power cycle, and it **reverts by itself on the power cycle after that** unless you confirm it in the configurator. The screen shows `POWER CYCLE TO TEST NEW CONFIGURATION`, then `OPEN CONFIGURATOR TO CONFIRM NEW SETTINGS`. So if a new setting leaves you with no picture, power-cycle twice and the previous setting comes back.

## Build Status

### Main Branch

| Build | Windows | Linux | macOS |
|-------|---------|-------|-------|
| Firmware | [![Windows](https://github.com/visrealm/pico9918/actions/workflows/firmware-windows.yml/badge.svg?branch=main)](https://github.com/visrealm/pico9918/actions/workflows/firmware-windows.yml) | [![Linux](https://github.com/visrealm/pico9918/actions/workflows/firmware-linux.yml/badge.svg?branch=main)](https://github.com/visrealm/pico9918/actions/workflows/firmware-linux.yml) | [![macOS](https://github.com/visrealm/pico9918/actions/workflows/firmware-macos.yml/badge.svg?branch=main)](https://github.com/visrealm/pico9918/actions/workflows/firmware-macos.yml) |
| Configurator | [![Windows](https://github.com/visrealm/pico9918/actions/workflows/configurator-windows.yml/badge.svg?branch=main)](https://github.com/visrealm/pico9918/actions/workflows/configurator-windows.yml) | [![Linux](https://github.com/visrealm/pico9918/actions/workflows/configurator-linux.yml/badge.svg?branch=main)](https://github.com/visrealm/pico9918/actions/workflows/configurator-linux.yml) | [![macOS](https://github.com/visrealm/pico9918/actions/workflows/configurator-macos.yml/badge.svg?branch=main)](https://github.com/visrealm/pico9918/actions/workflows/configurator-macos.yml) |
