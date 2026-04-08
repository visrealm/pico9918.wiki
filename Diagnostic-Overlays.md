# Diagnostic Overlays

The PICO9918 firmware includes multiple on-screen diagnostic overlays that display real-time information about VDP state, performance, and configuration. These are rendered directly onto the video output using a 6x6 pixel bitmap font.

Diagnostic overlays can be enabled via the [[Configurator]] (both native and web-based) or by setting the appropriate configuration bytes.

> **Note:** Diagnostic overlays may affect rendering performance when enabled. They are intended for development and debugging.

## Overlay Types

There are four independent diagnostic overlays, each controlled by its own configuration flag. Any combination can be active simultaneously.

### Performance Overlay

Shows real-time system performance and hardware information.

| Field | Description | Example |
|-------|-------------|---------|
| **HW VER** | Hardware version | V0.3, V1.0+, V2.0+ |
| **FW VER** | Firmware version string | v1.1.1 |
| **CLOCK** | System clock frequency | 252 MHz |
| **FRAME** | Frame time in microseconds | 16667 us |
| **FPS** | Frames per second | 60.0 |
| **GPU** | GPU utilization percentage | 12% |
| **TEMP** | Core temperature (Celsius, 2 decimal places) | 42.37 C |

**FPS calculation:** Based on a 16-frame sliding window tracking dropped frames. The formula is `(16.0 - droppedFrames) * 3.75`.

**Temperature measurement:** Read from the RP2040/RP2350 internal ADC temperature sensor, averaged over 64 frames. Stored in status register 13 as `(tempC * 4 + 0.5)` encoded as uint8_t. The RP2350-B (QFN-80 package) uses ADC channel 8 instead of channel 4.

### Address Overlay

Shows the current TMS9918A display mode and VRAM table base addresses.

| Field | Description |
|-------|-------------|
| **MODE** | Current display mode: GFX I, GFX II, TEXT, MULTI, or 80 COL |
| **NAME** | Name table base address (hex) |
| **COLOR** | Color table base address (hex, with Graphics II masking applied) |
| **PATT** | Pattern table base address (hex, with Graphics II masking applied) |
| **SP ATR** | Sprite attribute table base address (hex) |
| **SP PAT** | Sprite pattern table base address (hex) |

The overlay also cycles through the first 8 sprites, showing their attributes:

| Field | Description |
|-------|-------------|
| **SP#** | Sprite number (0-7) |
| **$Y** | Y position (hex) |
| **$X** | X position (hex) |
| **$PAT** | Pattern ID (hex) |
| **$COLOR** | Color byte (hex) |

### Register Overlay

Displays the raw binary values of TMS9918A registers. This shows both the standard registers and F18A extended registers when unlocked.

**Standard registers shown:** R0-R7

**F18A extended registers shown:** R10, R11, R15, R19, R24-R35, R48-R51, R54-R59, R63

Each register is displayed in the format: `R##: #### ####` where the value is shown as two groups of 4 binary digits (upper nibble and lower nibble).

Up to 39 registers are displayed when F18A mode is active.

### Palette Overlay

Displays visual swatches of all active palette colors. Shows 4 palette sets (PALETTE 0 through PALETTE 3), each with 16 color swatches. The palette overlay is rendered at the bottom of the screen (starting at Y position 216).

## Display Details

| Property | Value |
|----------|-------|
| Character size | 6x6 pixels |
| Font | Custom bitmap font (bmp_font.h) |
| Label color | 0x0FF7 (yellow) |
| Value color | 0x0FFF (white) |
| Units color | 0x0888 (dark grey) |
| Left panel X position | 2 pixels from left edge |
| Register panel X position | Right-aligned at 636 - (13 * 6) pixels |
| Palette panel Y position | Y > 213 |

## Configuration Bytes

Diagnostic overlays are controlled by five configuration bytes:

| Byte | Name | Values | Description |
|------|------|--------|-------------|
| 16 | `CONF_DIAG` | 0 or 1 | Master enable flag for all diagnostic overlays |
| 17 | `CONF_DIAG_REGISTERS` | 0 or 1 | Enable register overlay |
| 18 | `CONF_DIAG_PERFORMANCE` | 0 or 1 | Enable performance overlay |
| 19 | `CONF_DIAG_PALETTE` | 0 or 1 | Enable palette overlay |
| 20 | `CONF_DIAG_ADDRESS` | 0 or 1 | Enable address overlay |

The master `CONF_DIAG` flag must be set to 1 for any individual overlay to appear. The overlays are applied at the end of each frame via the `applyConfig()` function.

## Enabling Diagnostic Overlays

### Via Native Configurator

Navigate to the diagnostics menu in the [[Configurator]] and enable the desired overlays.

### Via Web Configurator

In the [web-based configurator](https://visrealm.github.io/pico9918/config/index.html), expand the "Diagnostic Overlays" section and check the desired options. Generate and install the resulting UF2 file.

### Via Build Flag

Diagnostic overlays can be enabled at compile time for development builds:

```bash
cmake .. -DPICO9918_DIAG=ON
```

This enables the master diagnostic flag by default in the built firmware. Overlay output filenames include a `-diag` suffix for identification.

## Automatic Diagnostic Display

On first boot or after a firmware update, the performance diagnostic overlay is automatically shown for approximately 15 seconds (900 frames at 60 fps, controlled by `SHOW_DIAGNOSTICS_FRAMES`). This helps verify the hardware is functioning correctly.
