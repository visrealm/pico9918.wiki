The PICO9918 supports SCART RGBs output in both PAL and NTSC timing modes. This page documents the timing specifications and voltage levels for SCART output.

SCART output needs no special firmware. The shipping image supports VGA and SCART together; the dongle is detected at boot and PAL or NTSC comes from a saved setting. (`PICO9918_ENABLE_SCART` defaults to `ON`; setting it `OFF` builds a VGA-only image, suffixed `-vgaonly`.) See [[Building from Source]] for build instructions.

## Auto detection

The SCART dongle is automatically detected at power-on by testing continuity between the HSYNC and VSYNC signals. If the signals are deemed to be connected, the PICO9918 will enter SCART output mode. On the dongle, the two signals are connected via a 1kΩ resistor. 

Once the output mode is detected, the auto-detection routine is NOT re-run, so you must power off your device to change output dongles.

## Output Modes

| Mode | Raster | Active area | Field Rate | Setting |
|------|--------|-------------|------------|---------|
| PAL | 720x576i | 636 x 268 | 50 Hz | SCART mode = PAL (default) |
| NTSC | 720x480i | 636 x 220 | 60 Hz (59.94) | SCART mode = NTSC |

The active area is smaller than the raster because a 42-pixel horizontal and 10-line vertical border is folded into the porches. Set the mode under **Output** in the [[Configurator]]; the display driver can also be forced to VGA or SCART there if you would rather not rely on dongle detection.

Both modes use interlaced output at 13.5 MHz pixel clock. The PICO9918 uses 1x vertical scaling in SCART mode (no line doubling), unlike VGA mode which uses 2x scaling.

## Line Timing

Every SCART line is clocked at **13.5 MHz** (ITU-R BT.601) in both modes. PAL and NTSC differ only in their porches, and therefore in total line length.

![One SCART line to scale: sync, back porch, the 636-pixel active window and front porch, with the RGB blanking window marked](images/pico9918-scart-line-timing.svg)

| Segment | PAL px | PAL us | NTSC px | NTSC us |
|---------|-------:|-------:|--------:|--------:|
| Sync pulse (low) | 64 | 4.74 | 64 | 4.74 |
| Back porch | 110 | 8.15 | 100 | 7.41 |
| Active window | 636 | 47.11 | 636 | 47.11 |
| Front porch | 54 | 4.00 | 58 | 4.30 |
| **Total line** | **864** | **64.00** | **858** | **63.56** |
| Line frequency | | 15,625 Hz | | 15,734 Hz |

**42 px at each end of the active window is overscan folded into the porches.** That is the only reason the active window is 636 px and not the full 720. Inside those 636 pixels the split is fixed: 62 px of backdrop, 512 px carrying the VDP's 256 pixels at double width, then 62 px of backdrop again (`src/renderer.c:168`).

> [!IMPORTANT]
> The RGB outputs are held at **0 V for the whole sync pulse and back porch** - 174 px (12.89 us) on PAL, 164 px (12.15 us) on NTSC. The firmware does this itself. The [SCART AV Dongle](SCART-RGB-AV-Dongle) is passive apart from its detect resistor, so nothing external will blank the signal for you.

## Frame and Field Structure

Both modes are interlaced. The two fields differ by exactly one half-line, and that offset is the whole of the interlacing.

![PAL field boundary drawn half-line by half-line: field 1 opens its long-sync run on a whole-line boundary, field 2 half a line later](images/pico9918-scart-field-structure.svg)

| Parameter | PAL | NTSC |
|-----------|-----|------|
| Lines per frame | 625 | 525 |
| Field 1 / field 2 | 313 / 312 lines | 263 / 262 lines |
| Field rate | 50 Hz | 59.94 Hz |
| Vertical sync lines | 5 (field 1), 4 (field 2) | 6 (both fields) |
| Porch lines after vsync | 31 | 25 |
| Active lines per field | 268 | 220 |
| Trailing lines | 9 (both fields) | 12 (field 1), 11 (field 2) |
| Equalizing pulse (low) | 27 px = 2.00 us | 31 px = 2.30 us |
| Long sync pulse (low) | 405 px = 30.00 us | 398 px = 29.48 us |

A long sync is always **one half-line minus one equalizing pulse**, so it tracks the mode's half-line without a second constant (432 px on PAL, 429 px on NTSC).

Each vertical-sync line is described as a pair of half-lines - `LsLs`, `LsEq`, `EqEq`, `EqLs` - and the rest of the field is ordinary `porch` lines:

| PAL field | Vertical sync | Trailing |
|-----------|---------------|----------|
| 1 (313 lines) | `LsLs LsLs LsEq EqEq EqEq` | 8 x `porch`, then `EqLs` |
| 2 (312 lines) | `LsLs LsLs LsEq EqEq` | 9 x `porch` |

Field 1's trailing `EqLs` line is the interlace transition: an equalizing pulse in its first half, a long sync in its second. That is what puts field 2's sync group on a half-line boundary instead of a whole-line one.

> [!NOTE]
> NTSC arrives at the same offset differently. Both NTSC fields run the identical 6-line `LsLs LsLs LsLs EqEq EqEq EqEq` pattern; the shift comes from field 1's trailing lines ending `EqEq EqLs` where field 2's are all `porch`.

Active video therefore starts **36 lines after the start of vertical sync** on PAL (5 sync lines plus 31 porch lines), and 31 lines in on NTSC (6 plus 25).

## Pixel Clock

Both modes use a 13.5 MHz pixel clock, and the SCART system clock presets exist to make that exact:

| Preset | System clock | Multiple of 13.5 MHz |
|--------|--------------|----------------------|
| 0 | 270 MHz | 20 |
| 1 | 324 MHz | 24 |
| 2 | 324 MHz | 24 |

864 pixels at 13.5 MHz is exactly 64.000 us, which is why the PAL line frequency comes out at precisely 15,625 Hz. See [Clock Presets](Firmware-Architecture#clock-presets) for how the preset is chosen and stored.

## SCART Voltage Levels

### Sync (Pin 20)

| Level | Voltage |
|-------|---------|
| Sync (active low) | 0 V |
| Black | 0.3 V |

### RGB Channels (Pin 15 = R, Pin 11 = G, Pin 7 = B)

| Level | Voltage |
|-------|---------|
| Peak (full intensity) | 0.7 V |
| Off (zero intensity) | 0.0 V |

### RGB Mode Enable (Pin 16)

| Condition | Value |
|-----------|-------|
| Activation range | 1-3 V |
| Practical | 5 V through 100 Ohm gives ~2.1 V at the TV (75 Ohm load); the 180 Ohm used by a stock Sega SCART cable gives ~1.5 V, also inside the window |

### Audio (if used)

| Parameter | Value |
|-----------|-------|
| Pin 2 | Audio in, right |
| Pin 6 | Audio in, left |
| Signal level | 1 V peak-to-peak |
| Impedance | ~20 kOhm |

The [SCART AV Dongle](SCART-RGB-AV-Dongle) drives both pins from a single mono net, so audio appears on both channels regardless of which way round the cable wires them.

### Load Impedance

All signal lines present **75 Ohm** at the TV end.
