# Firmware Architecture

This page documents the internal architecture of the PICO9918 firmware for developers and those interested in the technical details.

## Overview

The PICO9918 firmware runs on either the RP2040 (dual ARM Cortex-M0+) or RP2350 (dual ARM Cortex-M33) and uses both cores, all four PIO state machines, DMA, and flash storage to provide real-time TMS9918A emulation with VGA/SCART/HDMI output.

**Current version:** v1.1.1

## Dual-Core Architecture

### Core 0 - VDP Emulation & GPU

* TMS9918A register and VRAM emulation via vrEmuTms9918 library
* F18A TMS9900 GPU program execution
* Configuration management
* Flash read/write operations
* Temperature monitoring

### Core 1 - Video Output & Bus Interface

* PIO state machine management for TMS9918A bus interface
* VGA/SCART scanline rendering pipeline
* Hardware version detection
* GPIO interrupt handling (reset)
* DMA-driven video output

## Initialization Sequence

### Core 0 (`main()`)

1. Initialize GPIO pins
2. Set safe clock speed (preset 0: 252 MHz)
3. Initialize vrEmuTms9918 emulation library
4. Launch Core 1
5. Read configuration from flash
6. Handle clock preset testing/validation (10-second stability test for new presets)
7. Initialize GROMCLK and CPUCLK PIO outputs
8. Set up DMA for display
9. Initialize VGA output
10. Initialize temperature sensor (ADC channel 4 or 8 depending on package)
11. Initialize diagnostic overlays
12. Enter GPU execution loop

### Core 1 (`proc1Entry()`)

1. Initialize TMS9918A PIO interfaces (write, read, GROMCLK, CPUCLK state machines)
2. Detect hardware version (V0.3, V1.0+, V2.0+)
3. Set up GPIO interrupt for reset pin
4. Signal Core 0 that initialization is complete
5. Enter VGA scanline rendering loop

## PIO State Machines

All four PIO state machines on PIO1 are used:

| SM | Name | Purpose | Program |
|----|------|---------|---------|
| 0 | `tmsWriteSm` | Capture TMS9918 write operations | tms9918.pio |
| 1 | `tmsReadSm` | Supply TMS9918 read data (read-ahead) | tms9918.pio |
| 2 | `tmsGromClkSm` | Output GROM clock | clocks.pio |
| 3 | `tmsCpuClkSm` | Output CPU clock | clocks.pio |

### Write State Machine (SM0)

Captures writes from the host CPU to the VDP:

1. Wait for /CSW to go active (low)
2. Capture initial pin state (data bus + control signals)
3. Poll until /CSW goes high (write complete)
4. Debounce for ~32ns
5. Verify /CSW is still high (no bounce)
6. Push initial and final states to FIFO (16 bits each)

The MODE pin determines whether the write is to the data port (MODE=0) or register/address port (MODE=1).

### Read State Machine (SM1)

Supplies data for host CPU reads:

1. Wait for /CSR to go high (inactive)
2. Monitor /CSR going low (read request)
3. Debounce for ~32ns
4. Read MODE pin to determine data or status read
5. Output data byte on CD0-CD7
6. Push result back via FIFO with CSR/CSW/MODE state

### Clock State Machines (SM2, SM3)

Simple toggle programs that generate square wave clock outputs:

```
set pins, 1      ; clock high
set pins, 0      ; clock low
```

Clock dividers are set dynamically based on the TMS crystal frequency:

| Clock | Frequency | Derivation |
|-------|-----------|------------|
| **GROMCLK** | 447,443 Hz | 10,738,635 / 24 |
| **CPUCLK** | 3,579,545 Hz | 10,738,635 / 3 |

The base crystal frequency is **10,738,635 Hz** (standard TMS9918A crystal).

## GPIO Pin Assignments

### TMS9918A Bus Interface

| GPIO | Signal | TMS Pin | Direction | Notes |
|------|--------|---------|-----------|-------|
| 14 | CD7 | 24 | Bidirectional | Data bus bit 7 |
| 15 | CD6 | 23 | Bidirectional | Data bus bit 6 |
| 16 | CD5 | 22 | Bidirectional | Data bus bit 5 |
| 17 | CD4 | 21 | Bidirectional | Data bus bit 4 |
| 18 | CD3 | 20 | Bidirectional | Data bus bit 3 |
| 19 | CD2 | 19 | Bidirectional | Data bus bit 2 |
| 20 | CD1 | 18 | Bidirectional | Data bus bit 1 |
| 21 | CD0 | 17 | Bidirectional | Data bus bit 0 |
| 22 | /INT | 16 | Output | Interrupt (active low) |
| 23 | RST | 34 | Output | Reset (v0.4+ only) |
| 25 | GROMCLK | 37 | Output | GROM clock (v0.4+) |
| 24 | CPUCLK | 38 | Output | CPU clock (v0.4+) |
| 26 | /CSR | 15 | Input | Chip select read |
| 27 | /CSW | 14 | Input | Chip select write |
| 28 | MODE | 13 | Input | Data/register select |
| 29 | MODE1 | - | Input | F18A mode (v0.4+) |

> **Note:** v0.3 uses different GPIO assignments for GROMCLK (GPIO 29) and CPUCLK (GPIO 23) due to the external Pi Pico module layout.

### VGA Output

| GPIO | Signal | Bits |
|------|--------|------|
| 0-1 | Sync | H-sync, V-sync |
| 2-5 | Red | 4-bit (16 levels) |
| 6-9 | Green | 4-bit (16 levels) |
| 10-13 | Blue | 4-bit (16 levels) |

## Video Output Pipeline

### VGA Mode (640x480 @ 60Hz)

The VGA output uses two PIO programs on PIO0:

* **vga_sync** - DMA-driven sync pulse generation (H-sync and V-sync)
* **vga_rgb** - DMA-driven RGB color data output

**Rendering pipeline per scanline:**

1. Calculate display borders based on mode (24 or 30 rows x 8 pixels)
2. Render top/bottom border with splash screen or diagnostic overlays
3. Call `vrEmuTms9918ScanLine()` to generate TMS scanline into `tmsScanlineBuffer[264]`
4. Convert color indices to BGR16 via palette RAM cache (`pram[]`)
5. Output RGB pixels via DMA (ping-pong double buffering with two 640-pixel 16-bit buffers)
6. Apply 2x vertical scaling (240 virtual pixels mapped to 480 display lines)

**Pixel format:** BGR565 (5 bits blue, 6 bits green, 5 bits red) in 16-bit words.

### SCART Mode

| Variant | Resolution | Pixel Clock | Field Rate |
|---------|-----------|-------------|------------|
| NTSC | 720x480i | 13.5 MHz | 60 Hz |
| PAL | 720x576i | 13.5 MHz | 50 Hz |

SCART mode uses 1x vertical scaling (no doubling) and interlaced output. See [[SCART Output Reference]] for detailed timing specifications.

## Configuration Storage

### Flash Layout

| Address | Size | Content |
|---------|------|---------|
| 0x000000 - 0x0FFFFF | 1 MB | Firmware |
| 0x100000 - 0x1FEFFF | ~1 MB | Program data storage (256 x 256-byte blocks) |
| 0x1FF000 - 0x1FF0FF | 256 bytes | Configuration |

Configuration survives firmware updates because the firmware occupies the lower portion of flash and the configuration is stored at the very top.

### Configuration Structure (256 bytes)

**Hardware detection (read-only):**

| Byte | Name | Values |
|------|------|--------|
| 0 | `CONF_PICO_MODEL` | 1 = RP2040, 2 = RP2350 |
| 1 | `CONF_HW_VERSION` | 0x03 = V0.3, 0x10 = V1.0+, 0x20 = V2.0+ |
| 2 | `CONF_SW_VERSION` | Upper nibble = major, lower nibble = minor |
| 3 | `CONF_SW_PATCH_VERSION` | Patch version number |
| 4 | `CONF_CLOCK_TESTED` | Last successfully tested clock preset (0-2) |
| 5 | `CONF_DISP_DRIVER` | 0 = VGA, 1 = NTSC SCART, 2 = PAL SCART |
| 6 | `CONF_FLASH_STATUS` | Reserved for flash operations |

**User-configurable:**

| Byte | Name | Range | Default |
|------|------|-------|---------|
| 8 | `CONF_CRT_SCANLINES` | 0-1 | 0 (off) |
| 9 | `CONF_SCANLINE_SPRITES` | 0-3 | 0 (no limit) |
| 10 | `CONF_CLOCK_PRESET_ID` | 0-2 | 0 (252 MHz) |
| 16 | `CONF_DIAG` | 0-1 | 0 (off) |
| 17 | `CONF_DIAG_REGISTERS` | 0-1 | 0 |
| 18 | `CONF_DIAG_PERFORMANCE` | 0-1 | 0 |
| 19 | `CONF_DIAG_PALETTE` | 0-1 | 0 |
| 20 | `CONF_DIAG_ADDRESS` | 0-1 | 0 |
| 128-159 | `CONF_PALETTE_IDX_0` - `CONF_PALETTE_IDX_15` | 16 x 2 bytes | Default TMS9918A palette |
| 255 | `CONF_SAVE_TO_FLASH` | 0-1 | 0 |

**Sprite limit encoding:** The `CONF_SCANLINE_SPRITES` value maps as `1 << (2 + value)`: 0 = no limit, 1 = 8 sprites, 2 = 16 sprites, 3 = 32 sprites.

### Clock Presets

| Preset ID | PLL Frequency | Dividers | Core Voltage | Final Clock |
|-----------|--------------|----------|-------------|-------------|
| 0 | 1,512 MHz | 6, 1 | 1.15V | 252 MHz |
| 1 | 1,512 MHz | 5, 1 | 1.20V | 302.4 MHz |
| 2 | 1,056 MHz | 3, 1 | 1.30V | 352 MHz |

When a new clock preset is selected, the firmware runs a 10-second (600-frame) stability test. The `CONF_CLOCK_TESTED` byte records which preset last passed successfully; if the system fails to boot at a higher preset, it falls back to the last known good preset.

## Hardware Version Detection

The firmware detects the hardware version at startup:

* **V0.3**: Detected by checking GPIO_RESET pin pull-up/pull-down behavior (external Pi Pico module)
* **V1.0+**: Reset pin driven externally (integrated RP2040)
* **V2.0+**: Automatically detected via `PICO_RP2350` compile-time macro (RP2350 processor)

## TMS9918A Emulation

The emulation is provided by the [vrEmuTms9918](https://github.com/visrealm/vrEmuTms9918) library (C99, zero external dependencies).

### Display Modes

| Mode | Resolution | Colors | Sprites | Pattern Size |
|------|-----------|--------|---------|--------------|
| Graphics I | 256x192 | 16 colors, 2 per 8x1 block | 32 (8x8 or 16x16) | 8x8 |
| Graphics II | 256x192 | 16 colors, 2 per 8x1 line | 32 (8x8 or 16x16) | 8x8 (3 sections) |
| Multicolor | 64x48 (rendered as 256x192) | 16 colors per 4x4 block | 32 (8x8 or 16x16) | 8x8 |
| Text | 240x192 (40 columns x 24 rows) | 2 colors | None | 6x8 |
| 80-Column (F18A) | 480x192 (80 columns x 24 rows) | 2 colors | None | 6x8 |

### Interrupt Sources

| Flag | Bit | Description |
|------|-----|-------------|
| STATUS_INT | 7 | Vertical sync interrupt (cleared when status register read) |
| STATUS_5S | 6 | 5th sprite on scanline detected |
| STATUS_COL | 5 | Sprite collision detected |

### VRAM Layout (16KB)

VRAM table addresses are configured via registers R2-R6:

| Register | Table | Address Calculation |
|----------|-------|-------------------|
| R2 | Name table | (R2 & 0x0F) << 10 |
| R3 | Color table | R3 << 6 (Graphics I) or R3 & 0x80 << 6 (Graphics II) |
| R4 | Pattern table | (R4 & 0x07) << 11 (Graphics I) or (R4 & 0x04) << 11 (Graphics II) |
| R5 | Sprite attribute table | (R5 & 0x7F) << 7 |
| R6 | Sprite pattern table | (R6 & 0x07) << 11 |

## F18A GPU

The F18A GPU emulates a TMS9900 processor executing code stored in VRAM. The implementation uses ARM Thumb assembly (Cortex-M0+ for RP2040 in `thumb9900_m0.S`, Cortex-M33 for RP2350 in `thumb9900_m33.S`).

### GPU Execution

* GPU triggered by writing bit 5 of register 0x32
* Program loaded from VRAM address `>4000` or `>4800` (512-byte preload areas)
* Executes until bit 0 of register 0x38 is set (stop flag)
* Memory Protection Unit (MPU) guards a 32-byte page at VRAM + 0x8000
* Hard fault handler restarts GPU on invalid memory access

### GPU DMA

The GPU provides a DMA engine at VRAM + 0x8000 for block memory operations.

## Flash Operations (Firmware Update)

The firmware supports receiving UF2 firmware updates via the [[Configurator]]:

| Property | Value |
|----------|-------|
| UF2 block payload | 256 bytes |
| RP2040 family ID | 0xE48BFF56 |
| RP2350 family ID | 0xE48BFF59 |
| Flash target range | 0x10000000 - 0x10040000 (256KB) |
| Max blocks | 1024 |
| Write retries | Up to 5 with verification |

Flash status is exposed via TMS status register 2:

| Bits | Field | Values |
|------|-------|--------|
| 7 | Running | Operation in progress |
| 6-5 | Retry count | 0-3 |
| 4-2 | Error code | 0=OK, 1=Header, 2=Sequence, 3=Full, 4=Size, 5=Verify |
| 1-0 | Status code | 0=Idle, 1=Validating, 2=Erasing, 3=Writing |

## Key Constants

```
TMS_CRYSTAL_FREQ_HZ    = 10,738,635  (TMS9918A crystal frequency)
TMS9918_PIXELS_X       = 256         (TMS horizontal resolution)
TMS9918_PIXELS_Y       = 192         (TMS vertical resolution)
VIRTUAL_PIXELS_X       = 640 (VGA) / 720 (SCART)
VIRTUAL_PIXELS_Y       = 240 (VGA) / 288 (PAL) / 240 (NTSC)
VRAM_SIZE              = 16,384      (16KB)
CONFIG_BYTES           = 256
SHOW_DIAGNOSTICS_FRAMES = 900        (~15 seconds at 60fps)
```
