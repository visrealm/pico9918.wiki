# Configurator

The PICO9918 Configurator is a software tool for modifying PICO9918 settings. It is available in two forms: a **native configurator** that runs directly on retro hardware, and a **web-based configurator** that runs in any modern browser.

## Configuration Options

All configurators support the following settings:

| Option | Range | Description |
|--------|-------|-------------|
| **Clock rate** | Preset 0-2 | 252 MHz (default), 302.4 MHz, or 352 MHz |
| **CRT scanlines** | On/Off | Simulated CRT scanline effect |
| **Scanline sprite limit** | 0-3 | No limit (0), 8 (1), 16 (2), or 32 (3) sprites per scanline |
| **Default palette** | Preset or custom | TMS9918A, V9938, Greyscale, Sepia, or 16 custom 12-bit RGB colors |
| **Diagnostic overlays** | 4 individual flags | Registers, Performance, Palette, Address |

See [[Diagnostic Overlays]] for detailed information about each overlay type.

## Native Configurator

The native configurator runs directly on the retro computer and is distributed as ROM files for each supported platform. Full-featured configurators can additionally perform firmware updates by streaming UF2 data from the ROM into the PICO9918's flash.

### Full Configurator (with firmware updates)

Available for platforms with ROM banking support:

| Platform | ROM Format | Banking | Assembler | Notes |
|----------|-----------|---------|-----------|-------|
| TI-99/4A | `.bin` cartridge | 8KB banks (up to 32) | XAS99 + linkticart | Requires 32KB Memory Expansion |
| ColecoVision | `.rom` | 16KB banks | GASM80 | Standard ColecoVision ROM |
| MSX (ASCII16) | `.rom` | 16KB (ASCII16 mapper) | GASM80 | Most compatible mapper |
| MSX (Konami) | `.rom` | 16KB (Konami mapper) | GASM80 | Alternative mapper |

Banking is used to store the firmware image within the ROM. The UF2 firmware data is converted to CVBasic DATA statements and organized into banks using `uf2cvb.py`. Each bank holds approximately 30 blocks (8KB banks) or 61 blocks (16KB banks) of firmware data after accounting for overhead.

### Lite Configurator (settings only)

Available for platforms without banking support. These provide all configuration options except firmware updates:

| Platform | ROM Format | Assembler |
|----------|-----------|-----------|
| SG-1000/SC-3000 | `.sg` | GASM80 |
| NABU | `.nabu` | GASM80 |
| CreatiVision | `.bin` | GASM80 (via CVBasic 6502 target) |

The CreatiVision is unique in that it uses a 6502 CPU rather than a Z80. CVBasic compiles to 6502 assembly via a dedicated prologue file (`cvbasic_6502_prologue.asm`).

### VDP Detection

The native configurator detects the installed VDP type at startup:

1. Writes the F18A unlock sequence to register 57
2. Triggers a GPU operation at address `>3F00`
3. Reads status register 1 to check for F18A mode bit
4. Reports whether a standard TMS9918A, F18A, PICO9918, or V9938 is detected

### Input Controls

Navigation is consistent across platforms:

| Action | Keys |
|--------|------|
| Up | E, Up arrow, or joystick up |
| Down | X, Down arrow, or joystick down |
| Left | S, Left arrow, or joystick left |
| Right | D, Right arrow, or joystick right |
| OK / Select | Space, Enter, or joystick button 1 |
| Cancel | Q or Escape |

> **TI-99 note:** CTRL maps to controller button 2, FCTN maps to secondary controller input.

### Firmware Update Process

When performing a firmware update via the native configurator:

1. The configurator reads UF2 blocks from its banked ROM data
2. Each 256-byte block is validated (magic bytes, sequence, size, address alignment)
3. Blocks are written to the PICO9918 flash via TMS9918A register interface
4. Flash status is monitored via TMS status register 2
5. The process supports both RP2040 and RP2350 firmware from a single combined ROM

Flash status register 2 provides real-time feedback:

| Bits | Field | Values |
|------|-------|--------|
| 7 | Running | Operation in progress |
| 6-5 | Retry count | 0-3 |
| 4-2 | Error code | 0=OK, 1=Header, 2=Sequence, 3=Full, 4=Size, 5=Verify |
| 1-0 | Status | 0=Idle, 1=Validating, 2=Erasing, 3=Writing |

Pre-built configurator ROMs are available from the [Releases](https://github.com/visrealm/pico9918/releases) page. To build them yourself, see [[Building from Source]].

The configurator source is written in a [custom fork of CVBasic](https://github.com/visrealm/CVBasic).

[![PICO9918 Configurator on ColecoVision](https://img.visualrealmsoftware.com/youtube/thumb/PBArYupT9qM)](https://youtu.be/PBArYupT9qM?t=9)

## Web-based Configurator

The [Web-based PICO9918 Configurator](https://visrealm.github.io/pico9918/config/index.html) generates configuration `.uf2` files compatible with both PICO9918 and PICO9918 PRO hardware. It is the only configuration method available for devices without a native configurator ROM.

### How to Use

1. Open the [configuration tool](https://visrealm.github.io/pico9918/config/index.html) in your web browser
2. Configure display settings (scanlines, sprite limit, clock preset)
3. Optionally expand the palette editor to customize colors or select a preset
4. Optionally expand diagnostic overlays and enable desired overlays
5. Review the configuration summary at the bottom
6. Click **"Generate & Download UF2"**
7. Install the file via BOOTSEL mode (see [[Firmware#Installing Firmware]])

### Web Configurator Features

* **Display settings** - CRT scanlines, sprite limit (4/8/16/32), clock frequency (252/302.4/352 MHz)
* **Palette editor** - 16-color customization with presets (TMS9918A, V9938, Greyscale, Sepia)
* **Diagnostic overlays** - Enable registers, performance, palette, and address overlays
* **Live configuration summary** - Real-time preview of all settings
* **Dual-target output** - Generated UF2 contains blocks for both RP2040 and RP2350
* **Offline support** - Works without internet once loaded
* **No dependencies** - Fully self-contained single HTML file

### Technical Details

The web configurator generates a UF2 file containing the 256-byte configuration structure:

| Property | Value |
|----------|-------|
| File size | 1024 bytes (2 UF2 blocks - one per device family) |
| Target flash address | `0x101FF000` (top 4KB of 2MB flash) |
| RP2040 family ID | `0xE48BFF56` |
| RP2350 family ID | `0xE48BFF59` |
| Browser support | Chrome, Firefox, Safari, Edge |

The firmware auto-detects which block to use based on the running hardware. The web tool produces byte-identical output to the Python command-line tool (`configtool/tools/config_uf2.py`).

### Color Format

Palette colors use 12-bit RGB with a 4-bit alpha channel:

| Component | Bits | Range |
|-----------|------|-------|
| Alpha | 15-12 | Always 0xF (opaque) for colors 1-15 |
| Red | 11-8 | 0x0 - 0xF |
| Green | 7-4 | 0x0 - 0xF |
| Blue | 3-0 | 0x0 - 0xF |

Color 0 (transparent) is always black. Each color is stored as 2 bytes (big-endian) at config bytes 128-159.

### Palette Presets

| Preset | Description |
|--------|-------------|
| **TMS9918A** | Original colorful TMS9918A palette (default) |
| **V9938** | MSX2 V9938 palette - slightly different color values |
| **Greyscale** | 16 levels of grey |
| **Sepia** | Vintage warm brown tones |

### Configuration Byte Map

The configuration structure matches the firmware's flash layout. See [[Firmware Architecture#Configuration Structure (256 bytes)]] for the complete byte map.
