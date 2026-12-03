The PICO9918 Configurator is a software tool for modifying PICO9918 settings. It is available in two forms: a **native configurator** that runs directly on retro hardware, and a **web-based configurator** that runs in any modern browser.

## Configuration Options

All configurators support the following settings:

| Option | Range | Description |
|--------|-------|-------------|
| **Clock rate** | Preset 0-2 | 252 MHz (default), 302.4 MHz, or 352 MHz |
| **CRT scanlines** | On/Off | Simulated CRT scanline effect |
| **Scanline sprite limit** | 0-3 | 4 (0), 8 (1), 16 (2) or 32 (3) sprites per scanline |
| **Default palette** | Preset or custom | TMS9918A, V9938, EGA, Greyscale, Sepia, or 16 custom 12-bit RGB colors |
| **Diagnostic overlays** | 4 individual flags | Registers, Performance, Palette, Address |
| **Base VDP** | TMS9918A / V9938 | Native configurator, shown only when the firmware has the V9938 (v2.0.0 V9938 image, in development). Requires a reboot. On the TI-99/4A and MSX, picking V9938 tests the MDE1 pin and reports full or limited mode; other configurators list it as V9938L, limited. See [Selecting the Base](V9938-Emulation#selecting-the-base) |
| **F18A mode** | Allow / Block | Native configurator, v2.0.0 on. Block makes the board refuse the F18A unlock, so software that switches to F18A features whenever it finds them runs in its standard mode. The configurator still gets in. Configurators older than v2.0.0 do not: set it back with this one or the web configurator. See [F18A Mode](PICO9918-Programmers-Reference#f18a-mode-pico9918) |
| **Device mode** | TMS9918A / TMS992xA / TMS9118 / TMS912x | Web configurator only. Sets GROMCLK/CPUCLK pin behaviour to match the original VDP. See [Device Mode Configuration](TMS9918-Family#device-mode-configuration) |

See [[Diagnostic Overlays]] for detailed information about each overlay type.

> [!TIP]
> Device mode is intentionally web-only, so it can't be changed by accident from inside a working system. Set it over USB **before** installing the PICO9918 - on a machine that won't boot without the right clock pins, the ROM configurator isn't reachable.

## Native Configurator

The native configurator runs directly on the retro computer and is distributed as ROM files for each supported platform. Full-featured configurators can additionally perform firmware updates by streaming UF2 data from the ROM into the PICO9918's flash.

### Supported Platforms

| Platform | Tier | ROM Format | Notes |
|----------|------|-----------|-------|
| TI-99/4A | Full (config + firmware update) | `.bin` cartridge | Requires 32KB Memory Expansion |
| ColecoVision | Full (config + firmware update) | `.rom` | Standard ColecoVision ROM |
| MSX (ASCII16) | Full (config + firmware update) | `.rom` | Most compatible mapper |
| MSX (Konami) | Full (config + firmware update) | `.rom` | Alternative mapper |
| SG-1000/SC-3000 | Lite (settings only) | `.sg` | No firmware update |
| NABU | Lite (settings only) | `.nabu` | No firmware update |
| CreatiVision | Lite (settings only) | `.bin` | **Planned: does not ship yet** |

Pre-built configurator ROMs are available from the [Releases](https://github.com/visrealm/pico9918/releases) page. To build them yourself, see [[Building from Source]].

### VDP Detection

The native configurator detects the installed VDP type at startup and reports whether a standard TMS9918A, F18A, PICO9918, or V9938 is detected.

### Input Controls

Navigation is consistent across platforms:

| Action | Keys |
|--------|------|
| Up | E, Up arrow, or joystick up |
| Down | X, Down arrow, or joystick down |
| Left | S, Left arrow, or joystick left |
| Right | D, Right arrow, or joystick right |
| OK / Select | Space, Enter, or joystick button 2 |
| Cancel | Q, Escape, or joystick button 1 |

Left and Right also accept `,` and `.`, and menu items can be picked directly by number.

> [!NOTE]
> On the TI-99 the joystick OK path is not built, because CTRL and FCTN land on the button inputs the configurator would otherwise use. Use Space or Enter instead.

### Firmware Updates

Full-tier configurators (TI-99, ColecoVision, MSX) can update the PICO9918 firmware directly from the retro hardware. The firmware image is stored within the ROM banks and streamed to the PICO9918's flash during the update process. Both RP2040 and RP2350 firmware are supported from a single combined ROM.

The configurator source is written in a [custom fork of CVBasic](https://github.com/visrealm/CVBasic).

[![PICO9918 Configurator on ColecoVision](https://img.visualrealmsoftware.com/youtube/thumb/PBArYupT9qM)](https://youtu.be/PBArYupT9qM?t=9)

## Web-based Configurator

The [Web-based PICO9918 Configurator](https://visrealm.github.io/pico9918/config/index.html) generates configuration `.uf2` files compatible with both PICO9918 and PICO9918 PRO hardware. It is the only configuration method available for devices without a native configurator ROM.

### How to Use

1. Open the [configuration tool](https://visrealm.github.io/pico9918/config/index.html) in your web browser
2. Configure display settings (scanlines, sprite limit, clock preset)
3. Optionally set the [device mode](TMS9918-Family#device-mode-configuration) to match the VDP you're replacing
4. Optionally expand the palette editor to customize colors or select a preset
5. Optionally expand diagnostic overlays and enable desired overlays
6. Review the configuration summary at the bottom
7. Click **"Generate & Download UF2"**
8. Install the file via BOOTSEL mode (see [Installing Firmware](Firmware#installing-firmware))

### Features

* **Display settings** - CRT scanlines, sprite limit (4/8/16/32), clock frequency (252/302.4/352 MHz)
* **Device mode** - Match GROMCLK/CPUCLK pin behaviour to the TMS9918 family variant being replaced (web-only setting)
* **Palette editor** - 16-color customization with presets (TMS9918A, V9938, EGA, Greyscale, Sepia)
* **Diagnostic overlays** - Enable registers, performance, palette, and address overlays
* **Live configuration summary** - Real-time preview of all settings
* **Dual-target output** - Generated UF2 works on both RP2040 and RP2350
* **Offline support** - Works without internet once loaded
* **No dependencies** - Fully self-contained single HTML file

### Palette Presets

| Preset | Description |
|--------|-------------|
| **TMS9918A** | Original colorful TMS9918A palette (default) |
| **V9938** | MSX2 V9938 palette - slightly different color values |
| **EGA** | IBM EGA 16-colour palette |
| **Greyscale** | 16 levels of grey |
| **Sepia** | Vintage warm brown tones |

---

For technical details on the configuration byte map, color format, ROM banking internals, and flash update protocol, see [[Configurator Technical Reference]].
