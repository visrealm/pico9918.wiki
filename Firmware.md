# Firmware

The PICO9918 firmware is the core component - a real-time TMS9918A VDP emulator running on the Raspberry Pi Pico (RP2040 or RP2350). It handles VDP register emulation, VRAM management, scanline rendering, video output, and configuration storage.

For deep technical details about the firmware internals, see [[Firmware Architecture]].

## Downloading Firmware

Pre-built firmware is available from the [Releases](https://github.com/visrealm/pico9918/releases) page.

Firmware filenames follow the pattern:
```
pico9918-[vga|rgbs-ntsc480i|rgbs-pal576i]-v1.1.1.uf2
```

The **combined** UF2 file (`pico9918-vga-<version>.uf2`) works on both RP2040 (PICO9918) and RP2350 (PICO9918 PRO) hardware - this is the recommended download for most users.

If you want to build the firmware yourself, see [[Building from Source]].

## Installing Firmware

> **Note:** For PICO9918 version 1.2 and old, it's recommended to remove the PICO9918 from your device before connecting USB. For v1.3 and newer hardware (including PRO), that isn't necessary. The newer devices can be updated in place as long as the host system is powered off.

1. Hold the **BOOT** (BOOTSEL) button while plugging the Pico into a PC via USB
2. A new USB drive will appear with the volume label **RPI-RP2** (RP2040) or **RP2350** (PICO9918 PRO)
3. Drag the `.uf2` file onto the drive
4. The Pico will restart and disconnect automatically

The same process is used for:
* Initial firmware installation
* Firmware updates
* Applying configuration files from the [[Configurator#web-based-configurator|Web-based Configurator]]

> **Note:** Your configuration is stored at the top of flash memory (address 0x1FF000) and is preserved across firmware updates.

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

HDMI output is provided via the optional [[Digital AV Dongle]], which connects through the FFC connector on v1.2+ boards. The dongle provides both video and audio output to any HDMI-compatible display.

### SCART RGBs

Two SCART output modes are available as compile-time options:

| Mode | Resolution | Field Rate | Build Flag |
|------|-----------|------------|------------|
| NTSC | 720x480i | 60 Hz | `-DPICO9918_SCART_RGBS=ON` |
| PAL | 720x576i | 50 Hz | `-DPICO9918_SCART_RGBS=ON -DPICO9918_SCART_PAL=ON` |

SCART modes use 1x vertical scaling (no line doubling) and interlaced output. See [[SCART Output Reference]] for detailed timing and voltage specifications.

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

The PICO9918 includes F18A-compatible features in firmware v1.0.0+. The F18A is an FPGA-based TMS9918A replacement created by Matthew Hagerty, and the PICO9918 supports many of its enhanced features.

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

## Configuration

The firmware supports persistent configuration stored in flash. Options include:

| Option | Range | Description |
|--------|-------|-------------|
| Clock preset | 0-2 | 252 MHz (default), 302.4 MHz, 352 MHz |
| CRT scanlines | 0-1 | Simulated CRT scanline effect |
| Scanline sprite limit | 0-3 | No limit, 8, 16, or 32 sprites per scanline |
| Default palette | 16 x 12-bit RGB | TMS9918A, V9938, Greyscale, Sepia, or custom |
| Diagnostic overlays | 5 flags | Master enable + 4 individual overlay flags |

See [[Configurator]] for how to modify these settings, and [[Diagnostic Overlays]] for detailed overlay documentation.

Configuration is stored at flash address `0x1FF000` (top 4KB of 2MB flash) and survives firmware updates. See [[Firmware Architecture#configuration-storage|Configuration Storage]] for the full configuration byte map.

## Clock Presets

| Preset | Clock Speed | PLL | Voltage | Notes |
|--------|------------|-----|---------|-------|
| 0 (default) | 252 MHz | 1512 MHz / 6 | 1.15V | Safe default |
| 1 | 302.4 MHz | 1512 MHz / 5 | 1.20V | Higher performance |
| 2 | 352 MHz | 1056 MHz / 3 | 1.30V | Maximum speed |

When a new clock preset is selected, the firmware runs a **10-second stability test** (600 frames). If the system fails to boot at a higher preset, it automatically falls back to the last known good preset.

## Build Status

### Main Branch

| Build | Windows | Linux | macOS |
|-------|---------|-------|-------|
| Firmware | [![Windows](https://github.com/visrealm/pico9918/actions/workflows/firmware-windows.yml/badge.svg?branch=main)](https://github.com/visrealm/pico9918/actions/workflows/firmware-windows.yml) | [![Linux](https://github.com/visrealm/pico9918/actions/workflows/firmware-linux.yml/badge.svg?branch=main)](https://github.com/visrealm/pico9918/actions/workflows/firmware-linux.yml) | [![macOS](https://github.com/visrealm/pico9918/actions/workflows/firmware-macos.yml/badge.svg?branch=main)](https://github.com/visrealm/pico9918/actions/workflows/firmware-macos.yml) |
| Configurator | [![Windows](https://github.com/visrealm/pico9918/actions/workflows/configurator-windows.yml/badge.svg?branch=main)](https://github.com/visrealm/pico9918/actions/workflows/configurator-windows.yml) | [![Linux](https://github.com/visrealm/pico9918/actions/workflows/configurator-linux.yml/badge.svg?branch=main)](https://github.com/visrealm/pico9918/actions/workflows/configurator-linux.yml) | [![macOS](https://github.com/visrealm/pico9918/actions/workflows/configurator-macos.yml/badge.svg?branch=main)](https://github.com/visrealm/pico9918/actions/workflows/configurator-macos.yml) |
