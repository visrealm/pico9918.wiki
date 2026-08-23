# Diagnostic Overlays

The PICO9918 firmware includes multiple on-screen diagnostic overlays that display real-time information about VDP state, performance, and configuration. These are rendered directly onto the video output using a 6x6 pixel bitmap font.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/pico9918-diagnostic-overlays-annotated-dark.png">
  <img alt="All four diagnostic overlays on at once, with each panel marked" src="images/pico9918-diagnostic-overlays-annotated.png">
</picture>

Diagnostic overlays can be enabled via the [[Configurator]] (both native and web-based) or by setting the appropriate configuration bytes.

> [!NOTE]
> Diagnostic overlays cost rendering time, and the setting is stored in flash so it survives a firmware update. They are intended for development and debugging - turn them off before judging performance.

## Overlay Types

There are four independent diagnostic overlays, each controlled by its own configuration flag. Any combination can be active simultaneously.

### Performance Overlay

Shows real-time system performance and hardware information.

| Field | Description | Example |
|-------|-------------|---------|
| **HWVER** | Hardware version | V0.3, V1.0+, V2.0+ |
| **FWVER** | Firmware version string | v1.2.0 |
| **CLOCK** | System clock frequency | 252 MHz |
| **OUTPUT** | Active display driver | VGA, NTSC, PAL |
| **FRAME** | Total per-scanline work in one frame, in milliseconds | 2.184 mS |
| **RENDER** | Per-scanline render time in microseconds. **Development branch only** - no release displays this row | 38 us |
| **FPS** | Frames per second | 60.0 |
| **GPU** | GPU utilization percentage | 12% |
| **TEMP** | Core temperature (Celsius, 2 decimal places) | 42.37 C |

> [!NOTE]
> **The performance panel's row set has changed between versions.** `RENDER` exists only on the development branch, `GPU FR` appears only in a `PICO9918_GPU_FRAME_COUNTER` build, and `OUTPUT` arrived during the v1.2.0 cycle - the capture above predates it. Read the panel on your own board rather than the row count in this table.

The **FRAME** row is easy to misread. It is not the frame period, and it is not in microseconds: the firmware sums how long each rendered scanline took, averages that over four frames and divides by 1000 (`diag.c:255`), so what you see is the total render work in one frame. Expect single-digit milliseconds - a 60 Hz frame is 16.667 ms long, and the gap between the two numbers is the headroom. See [[Performance and Timing]] for what eats it.

**FPS calculation:** Based on a 16-frame sliding window, scaled by the live mode's frame rate: `(16.0 - droppedFrames) * (frameRateHz / 16.0)`. At 60 Hz that is the familiar `* 3.75`; a PAL SCART mode gives `* 3.125`.

> [!NOTE]
> A "dropped frame" here is a frame the **host** never acknowledged - the firmware counts frames where the status register was still holding an unread interrupt. It is not a measure of the renderer falling behind.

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

These six address rows are the whole overlay - it does not cycle through individual sprite attributes.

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
| 16 | `CONF_DIAG` | 0 or 1 | Derived: set automatically when any of bytes 17-20 is set. Not settable |
| 17 | `CONF_DIAG_REGISTERS` | 0 or 1 | Enable register overlay |
| 18 | `CONF_DIAG_PERFORMANCE` | 0 or 1 | Enable performance overlay |
| 19 | `CONF_DIAG_PALETTE` | 0 or 1 | Enable palette overlay |
| 20 | `CONF_DIAG_ADDRESS` | 0 or 1 | Enable address overlay |

`CONF_DIAG` is recomputed by `applyConfig()` as the logical OR of the four individual flags, so enabling any one overlay is enough - there is no master switch to set separately, and writing to byte 16 directly has no lasting effect.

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

If the host has not enabled the display within about 15 seconds of power-on, the PICO9918 turns **all** the overlays on by itself and leaves them on.

The trigger is not a timer on its own. `src/renderer.c:196-208` waits for `frameCount` to pass `SHOW_DIAGNOSTICS_FRAMES` (900 frames, ~15 s at 60 Hz) *while* the host still has not written R1 bit 6 to un-blank the display. When that happens it sets every diagnostic flag - master, registers, performance, palette and address. As soon as the host does un-blank the display, `readConfig()` reloads the saved settings (`src/renderer.c:112-117`) and the overlays go away.

> [!TIP]
> That makes it a useful signal in its own right. **Overlays you did not ask for mean the host never enabled the display** - it is not talking to the VDP, or not getting far enough into its boot to try. See [[Troubleshooting]].

There is no firmware-update condition; a normal boot on a working host never reaches the 900-frame mark with the display still blanked.
