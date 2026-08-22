# SCART Output Reference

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

## PAL Timing

### Frame / Field Timing

| Parameter | Value |
|-----------|-------|
| Total lines per frame | 625 |
| Field rate | 50 Hz |
| Field structure | Interlaced (odd/even fields, 312-313 lines each) |
| Recommended visible lines | ~288 (safe across all TVs) |
| Actual visible lines (typical) | ~266, starting ~28 lines below vsync |

**Non-interlaced mode:** Using identical sync pulse train (Field 1 format) for both fields produces 312-line fields at 50.0801 Hz (negligible deviation).

### Horizontal Line Timing (64 us total)

```
|<-- 4us -->|<-- 8us -->|<------------ 52us ------------>|
   HSYNC lo   back porch       picture data
              (color burst
               goes here)
```

| Segment | Duration | Notes |
|---------|----------|-------|
| Hsync pulse (low) | 4 us | Active low |
| Back porch | 8 us | Required even in RGB mode |
| Picture data | 52 us | Full window |
| Visible pixel window (typical) | ~48.5 us | Starts ~1.25 us into picture data |
| Hsync frequency | 15,625 Hz | |
| Total line period | 64 us | |

### Pixel Clock Options

| Rate | Notes |
|------|-------|
| 14.75 MHz | Standard PAL pixel clock |
| 7.375 MHz | Non-interlaced variant |
| 8 MHz | Simplifies sync calculations |

### Vertical Sync Pulse Structure

Each field's vsync region consists of three pulse groups: pre-equalizing, long sync, and post-equalizing.

#### Field 1

```
[6 pre-equalizing] [5 long sync] [5 post-equalizing]
```

#### Field 2

```
[5 pre-equalizing] [5 long sync] [4 post-equalizing]
```

#### Pulse Formats (each group occupies half a line = 32 us)

| Pulse Type | Low Duration | High Duration |
|------------|-------------|---------------|
| Equalizing pulse | 2 us | 30 us |
| Long sync pulse | 30 us | 2 us |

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

**Important:** RGB outputs **must be blanked (held low)** during sync and back porch periods - the first 12 us of each line.

### RGB Mode Enable (Pin 16)

| Condition | Value |
|-----------|-------|
| Activation range | 1-3 V |
| Practical | 5V through 100 Ohm gives ~2.1V at TV (75 Ohm load) |

### Audio (if used)

| Parameter | Value |
|-----------|-------|
| Pin 2 | Left / mono |
| Pin 6 | Right |
| Signal level | 1 V peak-to-peak |
| Impedance | ~20 kOhm |

### Load Impedance

All signal lines present **75 Ohm** at the TV end.
