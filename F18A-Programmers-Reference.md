# F18A Programmer's Reference

This page is a programmer's reference for the F18A-compatible enhanced features available on the PICO9918 (firmware v1.0.0+). The F18A is an FPGA-based TMS9918A replacement created by Matthew Hagerty. The PICO9918 implements many of its enhanced features.

The F18A extensions are fully backwards-compatible. When locked (the default state at power-on), the PICO9918 behaves as a standard TMS9918A. Enhanced features are only available after performing the [Unlock-sequence](#unlock-sequenece).

> Items marked **(PICO9918)** are specific to the PICO9918 and are not present on the original F18A hardware.

## Memory Map (F18A Mode)

When F18A mode is active, the GPU can access a 16-bit address space. The following regions have defined purposes:

| Address Range | Size | Contents |
|---------------|------|----------|
| `0x0000`-`0x3FFF` | 16 KB | Base VRAM (standard TMS9918A compatible) |
| `0x4000`-`0x47FF` | 2 KB | GRAM - GPU RAM (mirrored at `0x4800`-`0x4FFF`) |
| `0x5000`-`0x507F` | 128 B | PRAM - Palette RAM (64 entries x 2 bytes, mirrored throughout `0x5000`-`0x5FFF`) |
| `0x6000`-`0x603F` | 64 B | VREG - VDP Registers (memory-mapped, read/write) |
| `0x7000` | 1 B | Current scanline (read-only) |
| `0x7001` | 1 B | Blanking status (read-only) |
| `0xB000`-`0xB00F` | 16 B | Status registers (read-only) |

On the original F18A, only the regions listed above are implemented. The GRAM at `0x4000` is 2KB (mirrored once). Addresses outside these defined regions are unimplemented.

On the PICO9918, the full 64KB address space is backed by RAM **(PICO9918)**. The gaps between the defined regions are usable as additional GPU RAM:

| Address Range | Size | Contents |
|---------------|------|----------|
| `0x6040`-`0x6FFF` | ~4 KB | GRAM2 **(PICO9918)** |
| `0x7002`-`0xAFFF` | ~16 KB | GRAM3 **(PICO9918)** |
| `0xB010`-`0xFFFF` | ~20 KB | GRAM4 **(PICO9918)** |

The base VRAM at `0x0000`-`0x3FFF` remains accessible via the standard VRAM address mask (`0x3FFF`) for normal TMS9918A operations. The extended address space is only accessible to the GPU.

## Unlock Sequence

F18A enhanced features are accessed by unlocking the extended register set. The unlock sequence writes the value `0x1C` to register 57 twice:

```
Write 0x1C to register 57    ; first unlock step
Write 0x1C to register 57    ; second unlock step - F18A now unlocked
```

The value `0x1C` was deliberately chosen because on a real TMS9918A, writing to register 57 maps to register 1 (only the low 3 bits are used). The value `0x1C` in register 1 sets 4K VRAM, blanks the screen, disables interrupts, selects an illegal mode (both M1 and M2 set), and sets the reserved bit 5 — a combination no working software would ever use, let alone write twice consecutively.

> **Important:** After unlocking, you should immediately restore register 1 to a sane value (e.g. `0xE0`) since the unlock writes affected it on non-F18A hardware.

**Effects of unlocking:**
* Register write mask changes from `0x07` (registers 0-7 only) to `0x3F` (registers 0-63)
* All F18A enhanced registers (8-63) become accessible
* Enhanced display features (tile layers, bitmap layer, ECM, GPU) become available
* Palette RAM access becomes available

**Locking (reset to standard TMS9918A):**

Writing any value with bit 7 set to register 50 performs a reset (re-locks F18A, restores register defaults, palette preserved). If bit 6 is also set (`0xC0`), the palette is also reset to defaults **(PICO9918)**.

**Detection:**

Status register 1 returns `0xE8` when F18A mode is available (`0xE0` = F18A identifier, `0x08` = emulation marker indicating this is in fact a PICO9918).

## Standard Registers (R00-R07)

These registers are always accessible, whether locked or unlocked.

### Register 00 (0x00) - Mode Control 1

| Bit | Name | Description |
|-----|------|-------------|
| 7-4 | - | Reserved (0) |
| 3 | M5 | Extended row mode select **(PICO9918)** |
| 2 | M4 | 80-column text mode select |
| 1 | M3 | Graphics II mode select |
| 0 | EVD | External VDP enable (0 = disabled, 1 = enabled) |

### Register 01 (0x01) - Mode Control 2

| Bit | Name | Description |
|-----|------|-------------|
| 7 | RAM | RAM size (0 = 4KB, 1 = 16KB) |
| 6 | BL | Display active (0 = blank, 1 = active) |
| 5 | IE0 | Vertical interrupt enable (0 = disabled, 1 = enabled) |
| 4 | M1 | Text mode select |
| 3 | M2 | Multicolor mode select |
| 2 | - | Reserved (0) |
| 1 | SI | Sprite size (0 = 8x8, 1 = 16x16) |
| 0 | MAG | Sprite magnification (0 = 1x, 1 = 2x) |

**Display mode selection (M1-M4 bits):**

| M1 (R01.4) | M2 (R01.3) | M3 (R00.1) | M4 (R00.2) | Mode |
|------------|-----------|-----------|-----------|------|
| 0 | 0 | 0 | 0 | Graphics I |
| 0 | 0 | 1 | 0 | Graphics II |
| 1 | 0 | 0 | 0 | Text (40 column) |
| 0 | 1 | 0 | 0 | Multicolor |
| 1 | 0 | 0 | 1 | Text 80-column |

### Register 02 (0x02) - Name Table Base Address

| Bits | Description |
|------|-------------|
| 3-0 | Name table address bits 13-10 |

Address = `(R02 & 0x0F) << 10`

### Register 03 (0x03) - Color Table Base Address

| Mode | Bits Used | Address Calculation |
|------|-----------|-------------------|
| Graphics I | 7-0 | `R03 << 6` |
| Graphics II | 7 only | `(R03 & 0x80) << 6` (bits 6-0 act as mask) |
| Multicolor | 7-0 | `R03 << 6` |

### Register 04 (0x04) - Pattern Table Base Address

| Mode | Bits Used | Address Calculation |
|------|-----------|-------------------|
| Graphics I | 2-0 | `(R04 & 0x07) << 11` |
| Graphics II | 2 only | `(R04 & 0x04) << 11` (bits 1-0 act as mask) |

### Register 05 (0x05) - Sprite Attribute Table Base Address

Address = `(R05 & 0x7F) << 7`

### Register 06 (0x06) - Sprite Pattern Table Base Address

Address = `(R06 & 0x07) << 11`

### Register 07 (0x07) - Foreground / Background Color

| Bits | Description |
|------|-------------|
| 7-4 | Foreground color (text mode) |
| 3-0 | Background / border color |

## F18A Enhanced Registers (R08-R63)

These registers are only accessible when F18A mode is [unlocked](#unlock-mechanism).

### Register 10 (0x0A) - Name Table 2 Base Address

| Bits | Description |
|------|-------------|
| 3-0 | Tile layer 2 name table address bits 13-10 |

Same format as R02. Address = `(R10 & 0x0F) << 10`

### Register 11 (0x0B) - Color Table 2 Base Address

| Bits | Description |
|------|-------------|
| 7-0 | Tile layer 2 color table address bits |

Same format as R03. Address = `(R11 & mask) << 6` (mask depends on mode, same rules as R03).

### Register 15 (0x0F) - Status Register Select

| Bit | Name | Description |
|-----|------|-------------|
| 7 | - | Reserved (0) |
| 6 | CNT_RST | Counter reset (write 1 to reset timer) |
| 5 | CNT_SNAP | Counter snapshot (captures current time without stopping) |
| 4 | CNT_START | Counter start/stop (1 = start, 0 = stop) |
| 3-0 | SR_SEL | Status register index to read (0-15) |

When bits 3-0 are 0, reading the status port returns standard S0 (with the usual interrupt flag clear side-effect). When non-zero, reading returns the selected extended status register without clearing interrupt flags.

### Register 19 (0x13) - Horizontal Interrupt Line

| Bits | Description |
|------|-------------|
| 7-0 | Scanline number for horizontal interrupt (0 = disabled) |

When non-zero, a horizontal interrupt is generated when the VDP reaches the specified scanline. The HF flag in status register 1 (bit 0) is set when the interrupt triggers.

### Register 24 (0x18) - Palette Select

| Bits | Description |
|------|-------------|
| 1-0 | Tile layer 1 palette select (0-3) |
| 3-2 | Tile layer 2 palette select (0-3) |
| 5-4 | Sprite palette select (0-3) |

Selects which of the four 16-color palettes is used for each rendering layer. The selected palette value is shifted left by 4 and OR'd with the color index to form the final 6-bit palette address.

### Register 25 (0x19) - Tile 2 Horizontal Scroll

| Bits | Description |
|------|-------------|
| 2-0 | Horizontal pixel offset (0-7 pixels) |
| 7-3 | Horizontal tile offset (0-31 tiles) |

Controls the horizontal scroll position for tile layer 2.

### Register 26 (0x1A) - Tile 2 Vertical Scroll

| Bits | Description |
|------|-------------|
| 7-0 | Vertical scroll offset (0-255 pixels) |

Vertical pixel scroll offset for tile layer 2. The value is added directly to the Y position. When the result exceeds the display height (192 or 240 in row-30 mode), it wraps and may trigger a page swap (see R29 bit 4).

### Register 27 (0x1B) - Tile 1 Horizontal Scroll

| Bits | Description |
|------|-------------|
| 2-0 | Horizontal pixel offset (0-7 pixels) |
| 7-3 | Horizontal tile offset (0-31 tiles) |

Controls the horizontal scroll position for tile layer 1. Same format as R25.

### Register 28 (0x1C) - Tile 1 Vertical Scroll

| Bits | Description |
|------|-------------|
| 7-0 | Vertical scroll offset (0-255 pixels) |

Vertical pixel scroll offset for tile layer 1. Same behavior as R26.

### Register 29 (0x1D) - Page Size and Pattern Offset Control

| Bit | Name | Description |
|-----|------|-------------|
| 7-6 | SPGS | Sprite pattern generator offset size (11=256, 10=512, 01=1K, 00=2K bytes) |
| 5 | HPSIZE2 | Tile 2 horizontal page size (0 = 1 page, 1 = 2 pages / 64 tiles wide) |
| 4 | VPSIZE2 | Tile 2 vertical page size (0 = 1 page, 1 = 2 pages / Y page swap) |
| 3-2 | TPGS | Tile pattern generator offset size (11=256, 10=512, 01=1K, 00=2K bytes) |
| 1 | HPSIZE1 | Tile 1 horizontal page size (0 = 1 page, 1 = 2 pages / 64 tiles wide) |
| 0 | VPSIZE1 | Tile 1 vertical page size (0 = 1 page, 1 = 2 pages / Y page swap) |

The pattern generator offset size controls the byte offset between ECM bitplanes: `ecmOffset = 0x800 >> SPGS` for sprites, `ecmOffset = 0x800 >> TPGS` for tiles. This determines how far apart each additional bitplane is stored in the pattern table.

### Register 30 (0x1E) - Maximum Scanline Sprites

Maximum number of sprites rendered per scanline. Default is 31 (all sprites). Writing 0 resets to the default (31).

### Register 31 (0x1F) - Bitmap Layer Control

| Bit | Name | Description |
|-----|------|-------------|
| 7 | BML_EN | Bitmap layer enable (0 = disabled, 1 = enabled) |
| 6 | BML_PRI | Bitmap layer priority (0 = below sprites, 1 = above tiles) |
| 5 | BML_TRANS | Transparency enable (0 = opaque, 1 = palette index 0 is transparent) |
| 4 | BML_FAT | Fat pixels (0 = 1x1 pixels / 2bpp, 1 = 2x1 pixels / 4bpp) |
| 3-0 | BML_PAL | Bitmap layer palette select |

One byte of bitmap data always represents 4 pixels. In 2bpp mode (BML_FAT=0), each pixel is 1x1. In 4bpp mode (BML_FAT=1), each pixel is 2x1 (doubled width). The palette select is shifted left by 2 and combined with the pixel value to form the palette address.

### Register 32 (0x20) - Bitmap Layer Base Address (MSB)

High byte of bitmap layer VRAM address. Actual VRAM address = `R32 << 6`.

### Register 33 (0x21) - Bitmap Layer X Position

Horizontal offset for the bitmap layer (0-255).

### Register 34 (0x22) - Bitmap Layer Top Row

First scanline where the bitmap layer is rendered. Scanlines above this value show no bitmap content.

### Register 35 (0x23) - Bitmap Layer Width

Width of the bitmap data in bytes. 0 = 64 bytes; otherwise `R35 >> 2` bytes. Since each byte always represents 4 pixels, the pixel width is `width * 4` (2bpp) or `width * 4` at 2x1 pixel size (4bpp).

### Register 36 (0x24) - Bitmap Layer Height

Number of rows for bitmap layer rendering. The bitmap is rendered from R34 (top row) for R36 rows.

### Register 47 (0x2F) - Palette Data Port Control

| Bit | Name | Description |
|-----|------|-------------|
| 7 | DPM | Data port mode (0 = VRAM, 1 = palette) |
| 6 | AI | Auto-increment palette index after write |
| 5-0 | PAL_IDX | Palette entry index (0-63) |

When bit 7 is set, subsequent writes to the data port are directed to palette RAM instead of VRAM. Each palette entry requires two data port writes (low byte first, then high byte). See [Palette RAM](#palette-ram) for the color format.

When auto-increment (bit 6) is set, the palette index in bits 5-0 advances after each complete 2-byte entry write, allowing sequential palette fills without re-writing R47.

When auto-increment is not set, DPM (bit 7) is automatically cleared after each complete 2-byte entry write, returning the data port to VRAM mode.

Reading status register 0 also clears DPM (bit 7), returning the data port to VRAM mode.

### Register 48 (0x30) - VRAM Address Increment

Signed 8-bit value added to the VRAM address pointer after each read or write. Default is 1. This allows reverse scanning (negative values), skip patterns, or holding the address steady (0).

### Register 49 (0x31) - Enhanced Features 1

| Bit | Name | Description |
|-----|------|-------------|
| 7 | T2_EN | Tile layer 2 enable |
| 6 | ROW30 | Row 30 mode (0 = 24 rows, 1 = 30 rows) |
| 5-4 | ECMT | Tile 1 ECM level (0 = none, 1 = 1-bit, 2 = 2-bit, 3 = 3-bit) |
| 3 | Y_REAL | Sprite Y coordinate mode (0 = normal with -1 offset, 1 = real coordinates) |
| 2 | - | Reserved (0) |
| 1-0 | ECMS | Sprite ECM level (0 = none, 1 = 1-bit, 2 = 2-bit, 3 = 3-bit) |

### Register 50 (0x32) - Enhanced Features 2

| Bit | Name | Description |
|-----|------|-------------|
| 7 | VR_RST | Reset: re-locks F18A, restores register defaults (palette preserved) |
| 6 | GPU_HTRIG | Trigger GPU execution on each horizontal sync (scanline) |
| 5 | GPU_VTRIG | Trigger GPU execution on each vertical sync (frame) |
| 4 | TL1_OFF | Tile layer 1 disable (0 = enabled, 1 = disabled) |
| 3 | RPT_MAX | Scanline sprite report mode (0 = strict 4-sprite limit, 1 = use R30 value) |
| 2 | SCANLINES | CRT scanline effect (0 = off, 1 = simulated scanlines) |
| 1 | POS_ATTR | Position-based tile attributes (0 = per name, 1 = per position) |
| 0 | T2_PRI | Tile layer 2 priority (0 = always on top, 1 = vs sprite priority) |

**Reset behavior:** Writing any value with bit 7 set re-locks the VDP and resets all registers to power-on defaults. The palette is preserved. If bit 6 is also set (writing `0xC0`), the palette is also reset to defaults **(PICO9918)**.

### Register 51 (0x33) - Maximum Sprites Per Frame

Total number of sprites to process (0-32). Default is 32. Values above 32 are clamped.

### Register 54 (0x36) - GPU Program Counter (MSB)

High byte of the GPU program start address. Default is `0x40` (pointing to GRAM1 at `0x4000`).

### Register 55 (0x37) - GPU Program Counter (LSB)

Low byte of the GPU program start address. **Writing this register triggers GPU execution** at the address formed by `(R54 << 8) | R55`.

### Register 56 (0x38) - GPU Control / Status

| Operation | Bit | Description |
|-----------|-----|-------------|
| Write | 0 | 0 = reset PC and load new address, 1 = trigger execution |
| Read | 0 | GPU running status (1 = running) |

### Register 57 (0x39) - F18A Unlock

Write `0x1C` twice consecutively to unlock F18A enhanced features. Any other write to any register between the two writes cancels the unlock sequence. Once unlocked, any further write to register 57 re-locks the F18A. See [Unlock Sequence](#unlock-sequence).

### Register 58 (0x3A) - Configuration Option Index (PICO9918)

Selects which configuration option to read/write via R59. Writing this register also updates status register 12 with the current value of the selected option.

### Register 59 (0x3B) - Configuration Option Value (PICO9918)

Writes the specified value to the configuration option selected by R58. Only writable for option indices >= 8 (read-only hardware info options cannot be changed). The written value is also mirrored in status register 12.

### Register 63 (0x3F) - Firmware Update Control (PICO9918)

| Bit | Description |
|-----|-------------|
| 7 | Execute firmware update operation |
| 6 | Operation type (0 = verify, 1 = write) |
| 5-0 | Address for 256-byte page access |

Used by the [[Configurator]] for firmware updates via the VDP interface. Reads one UF2 frame (512 bytes). Will not execute if the GPU is currently running (sets error status in SR02).

## Reading Status Registers

The TMS9918A has a single status port. On a standard TMS9918A, reading this port always returns status register 0 (S0). The F18A extends this to 16 status registers (S0-S15), selected via R15.

### How It Works

1. **S0 (default):** When R15 bits 3-0 are `0` (the power-on default), reading the status port returns S0 — the standard TMS9918A status with interrupt, 5th-sprite, and collision flags. **Reading S0 has side effects:** it clears the interrupt flag, resets the collision/5th-sprite bits, and clears the data port palette mode.

2. **S1-S15:** To read an extended status register, first write the desired register number (1-15) to R15 bits 3-0. Then read the status port — it will return the selected status register **without** the S0 side effects (no interrupt flag clearing).

### Example: Reading Status Register 1 (F18A Detection)

```
; Requires F18A to be unlocked first (R15 is an extended register)

; Step 1: Select status register 1
write 0x01 to register 15     ; R15 bits 3-0 = 1 (select S1)

; Step 2: Read the status port
value = read status port       ; returns S1, not S0

; Step 3: Check the result
if (value == 0xE8):
    ; PICO9918 detected
else if ((value & 0xE0) == 0xE0):
    ; Real F18A detected

; Step 4: Restore S0 selection (important!)
write 0x00 to register 15     ; R15 bits 3-0 = 0 (back to S0)
```

> **Important:** After reading an extended status register, you should restore R15 to `0x00` so that subsequent status port reads return S0 again. If you leave R15 pointing at a non-zero register, the host system's interrupt handler will read the wrong status register and interrupts will not be acknowledged.

### TMS9900 Assembly Example

```
; Read status register 1 (assumes F18A unlocked, using TI-99/4A I/O)
      LI   R0,>0F01          ; R15 = 0x01 (select S1)
      BL   @VWTR             ; Write register
      MOVB @VDPSTA,R1        ; Read status port → R1 MSB has S1
      LI   R0,>0F00          ; R15 = 0x00 (restore S0 selection)
      BL   @VWTR             ; Write register
      ; R1 MSB now contains S1 value
```

## Status Registers

Status register 0 is always accessible. Registers 1-15 require [selecting the status register](#reading-status-registers) via R15.

### Status Register 0 - Standard Status

| Bit | Name | Description |
|-----|------|-------------|
| 7 | INT | Interrupt flag (set on VBlank, cleared on read) |
| 6 | 5S | 5th sprite on scanline detected |
| 5 | C | Sprite collision detected |
| 4-0 | NUM | 5th sprite number (when bit 6 set) or collision sprite |

Reading S0 (when R15 bits 3-0 = 0) clears the interrupt flag, resets the data port palette mode, and resets the 5th sprite / collision flags to `0x1F`.

### Status Register 1 - F18A Identification

See [Reading Status Registers](#reading-status-registers) for how to select and read this register.

| Bit | Name | Description |
|-----|------|-------------|
| 7-5 | ID | Device identification (111 = F18A/PICO9918) |
| 4 | - | Reserved (0) |
| 3 | ID3 | Emulation marker (1 = not real F18A hardware) |
| 2 | - | Reserved (0) |
| 1 | BLANK | Horizontal or vertical blanking active |
| 0 | HF | Horizontal interrupt flag (set when scanline matches R19) |

| Value | Meaning |
|-------|---------|
| `0xE0` | Real F18A hardware |
| `0xE8` | F18A-compatible emulation (PICO9918) |

### Status Register 2 - GPU / Flash Status

| Bit | Description |
|-----|-------------|
| 7 | GPU or flash operation running |
| 6-0 | GPU: 7 bits of user-programmable data |

**During firmware operations (PICO9918):**

| Bit | Description |
|-----|-------------|
| 7 | Operation running |
| 6-5 | Retry count |
| 4-2 | Error code: 0=OK, 1=Header, 2=Sequence, 3=Size, 4=Verify, 5=Busy |
| 1-0 | Status: 0=Idle, 1=Validating, 2=Erasing, 3=Writing |

### Status Register 3 - Current Scanline

Current scanline number (0 when not in active display area).

### Status Registers 6-7 - Microsecond Counter

16-bit little-endian microsecond remainder of elapsed time. Range 0-999.

### Status Registers 8-9 - Millisecond Counter

16-bit little-endian millisecond remainder of elapsed time. Range 0-999.

### Status Registers 10-11 - Second Counter

16-bit little-endian second count (quotient of milliseconds / 1000). Range 0-65535.

Timing counters are controlled via R15 bits 4-6. Write R15 with CNT_RST (bit 6) to reset the timer, CNT_SNAP (bit 5) to capture the current time, and CNT_START (bit 4) to start/stop.

### Status Register 12 - Configuration Mirror (PICO9918)

Mirrors the current configuration option value. Updated when R58 (option index) or R59 (option value) is written.

### Status Register 13 - Temperature (PICO9918)

Contains the RP2040/RP2350 core temperature encoded as `(tempC * 4 + 0.5)` as a uint8_t. Updated every 64 frames. To decode: `tempC = value / 4.0`.

### Status Register 14 - Version

Returns `0x1A` — the F18A version identifier (version 1.A in hex).

### Status Register 15 - Register Select Mirror

Mirrors the status register select value (bits 3-0) written to R15.

## Enhanced Color Modes (ECM)

ECM allows tiles and sprites to use more than 2 colors by combining multiple bitplanes from the pattern table.

### ECM Levels

| ECM Value | Colors Per Tile/Sprite | Bitplanes | Description |
|-----------|----------------------|-----------|-------------|
| 0 | 2 (standard) | 1 | Traditional TMS9918A foreground/background |
| 1 | 4 | 2 | 1-bit ECM - 2 pattern planes, 4-color palette selection |
| 2 | 8 | 3 | 2-bit ECM - 3 pattern planes |
| 3 | 16 | 4 | 3-bit ECM - 4 pattern planes, full palette |

### ECM Pattern Table Layout

ECM bitplanes are stored at offsets in the pattern table. The offset between planes is controlled by R29:

```
Plane 0: Pattern table base
Plane 1: Pattern table base + ecmOffset
Plane 2: Pattern table base + ecmOffset * 2
Plane 3: Pattern table base + ecmOffset * 3
```

Where `ecmOffset = 0x800 >> (R29 control bits)`. For tiles, the TPGS bits (R29 bits 3-2) are used. For sprites, the SPGS bits (R29 bits 7-6) are used.

| TPGS/SPGS Value | Offset Between Planes |
|-----------------|----------------------|
| 00 | 2048 bytes (0x800) |
| 01 | 1024 bytes (0x400) |
| 10 | 512 bytes (0x200) |
| 11 | 256 bytes (0x100) |

### ECM for Sprites

Sprite ECM is controlled by R49 bits 1-0. The pattern offset for sprite ECM planes is controlled by R29 bits 7-6.

### ECM for Tiles

Tile 1 ECM is controlled by R49 bits 5-4. The pattern offset for tile ECM planes is controlled by R29 bits 3-2.

## Tile Layers

The F18A supports two independent tile layers when unlocked.

### Tile Layer 1 (T1)

The standard tile layer, using the normal name table (R02) and pattern table (R04). Enhanced features:

* **Horizontal scroll:** R27 (tile + pixel offset)
* **Vertical scroll:** R28 (0-255 pixel offset)
* **Horizontal page size:** R29 bit 1 (0 = 1 page / 32 tiles, 1 = 2 pages / 64 tiles wide)
* **Vertical page size:** R29 bit 0 (enables Y page swap on vertical scroll overflow)
* **ECM:** R49 bits 5-4
* **Row 30 mode:** R49 bit 6 extends display to 30 rows (240 pixels)
* **Doubled rows:** R00 bit 3 + R49 **(PICO9918)**
* **Disable:** R50 bit 4

### Tile Layer 2 (T2)

An independent second tile layer, enabled by R49 bit 7:

* **Name table:** R10 (same format as R02)
* **Color table:** R11 (same format as R03)
* **Horizontal scroll:** R25 (tile + pixel offset)
* **Vertical scroll:** R26 (0-255 pixel offset)
* **Horizontal page size:** R29 bit 5
* **Vertical page size:** R29 bit 4 (enables Y page swap on vertical scroll overflow)
* **Priority:** R50 bit 0 (0 = T2 always on top of sprites, 1 = T2 respects sprite priority)
* **Position-based attributes:** R50 bit 1
* **Shares the same pattern generator table as T1**

### Scroll Page Addressing

When scrolling is enabled, the tile layers can address more than one screenful of name table data. The page mechanism works by toggling address bits in the name table base address. The color table automatically derives its page offset from the name table address — you only need to set the name table register to select pages.

**How it works:**

Each name table page is 1KB (32 columns x 32 rows, or 32 x 30 in row-30 mode). The name table base address set by R02 (for T1) or R10 (for T2) points to the first page. Additional pages are accessed by flipping address bits:

| Page Type | Address Bit Toggled | Effect |
|-----------|-------------------|--------|
| Horizontal page (HPSIZE) | Bit 10 (XOR `0x400`) | Second 1KB page, 1KB above the first |
| Vertical page (VPSIZE) | Bit 11 (XOR `0x800`) | Second 1KB page, 2KB above the first |

**Horizontal paging:** When the horizontal scroll tile offset reaches column 32 (the end of the first page), the name table address is XOR'd with `0x400` to switch to the second horizontal page. This gives a virtual screen 64 tiles (512 pixels) wide.

**Vertical paging:** When the vertical scroll offset causes the Y position to wrap past the bottom of the display (192 or 240 pixels), and VPSIZE is enabled, the name table address is XOR'd with `0x800`. This allows seamless vertical wraparound between two pages.

**Color table page tracking:**

The color table uses the same page address bits as the name table, but you do not need to change the color table register (R03 / R11) when switching pages. The page offset bits come from the name table address automatically. Set R03 to the base color table address and it will track the correct page. When position-based attributes are enabled (R50 bit 1), the color/attribute table additionally follows the per-row offset from the name table.

The pattern table (R04) is always shared across all pages.

**Example — T1 two-page horizontal scroll:**

```
R02 = 0x06        ; Name table at 0x1800 (page 0)
                   ; Page 1 is automatically at 0x1800 ^ 0x400 = 0x1C00
R03 = 0x00        ; Color table at 0x0000 (base — page bits come from name table)
R29 bit 1 = 1      ; HPSIZE1: enable 2-page horizontal mode
R27 = scroll value  ; Horizontal scroll (tile offset + pixel offset)
```

## Bitmap Layer

An independent pixel-mapped layer for bitmap graphics.

**Enable:** R31 bit 7

| Register | Parameter | Notes |
|----------|-----------|-------|
| R31 | Control | Enable, priority, transparency, fat pixels, palette |
| R32 | Base address MSB | `address = R32 << 6` |
| R33 | X position | Horizontal offset |
| R34 | Top row | First visible scanline |
| R35 | Width | 0 = 64 bytes, else `R35 >> 2` bytes |
| R36 | Height | Number of rows |

### Pixel Formats

| R31 bit 4 | Format | Pixel Size | Pixels/Byte |
|-----------|--------|-----------|-------------|
| 0 | 2bpp | 1x1 | 4 |
| 1 | 4bpp | 2x1 (fat) | 4 |

One byte of bitmap data always represents 4 pixels. The palette select (R31 bits 3-0) is shifted left by 2 and combined with the pixel value.

**Priority:** When R31 bit 6 is set, the bitmap layer is rendered above tiles.

**Transparency:** When R31 bit 5 is set, palette index 0 pixels are transparent (lower layers show through).

## Sprite Enhancements

### Extended Sprite Attribute Byte 3

In F18A mode, sprite attribute byte 3 (color) gains additional functionality:

| Bit | Standard | F18A Enhanced |
|-----|----------|---------------|
| 7 | Early clock (EC) | Early clock (EC) - shift 32px left |
| 6 | - | Flip X (horizontal flip) |
| 5 | - | Flip Y (vertical flip) |
| 4 | - | Opaque sprite flag (16x16 mode) **(PICO9918)** |
| 3-0 | Color | Color / ECM palette select |

### Sprite Limits

| Register | Default | Description |
|----------|---------|-------------|
| R30 | 31 | Max sprites per scanline |
| R51 | 32 | Max sprites per frame |
| R50 bit 3 | 0 | Report mode: 0 = strict 4-sprite limit, 1 = use R30 value |

### Row 30 Mode Sprites

When R49 bit 6 is set (30-row mode), the sprite Y terminator changes from `0xD0` (208) to `0xF0` (240) to accommodate the extended display area.

## Layer Priorities

When unlocked, the F18A composites up to five sources into each pixel: sprites, tile layer 2, tile layer 1, the bitmap layer, and the backdrop color. Priority is resolved per pixel rather than per layer, so the same tile layer can appear both above and below sprites on one scanline depending on the attributes of the tiles involved.

### Tile Attribute Byte (ECM1-3)

In ECM1-3 the color table entry for a tile becomes an attribute byte:

| Bit | Name | Description |
|-----|------|-------------|
| 7 | PRI | Tile has priority over sprites |
| 6 | FLIP-X | Flip the tile horizontally |
| 5 | FLIP-Y | Flip the tile vertically |
| 4 | TRANS | Treat color index 0 as transparent |
| 3-0 | PS | Palette select (see Enhanced Color Modes) |

In ECM0 this byte keeps its standard meaning of a foreground / background color pair, so none of these flags are available. ECM0 tiles can still gain priority as a whole layer through T2_PRI.

### Resolution Order

Each pixel is resolved in two stages.

**Stage 1 - tiles and the bitmap layer:**

1. T1 supplies the initial pixel.
2. T2 replaces it wherever T2 has a non-transparent pixel.
3. The surviving tile pixel carries a priority flag, set when either the tile's PRI attribute bit is set, or the pixel came from T2 and T2_PRI (R50 bit 0) is clear.
4. The bitmap layer replaces the tile pixel when the bitmap layer is enabled, the pixel lies inside its area, the bitmap pixel is not transparent, and either BML_PRI (R31 bit 6) is set or the tile pixel is transparent.
5. If the bitmap layer supplied the pixel, the priority flag is cleared.

**Stage 2 - sprites:**

| Condition | Result |
|-----------|--------|
| Stage 1 pixel exists and has priority | Stage 1 pixel |
| Sprite pixel present | Sprite pixel |
| Stage 1 pixel exists | Stage 1 pixel |
| Otherwise | Backdrop color (R07) |

### Notes

* **The bitmap layer is never drawn above sprites.** BML_PRI positions the bitmap layer against tiles only. Because a bitmap pixel clears the priority flag, a sprite wins over the bitmap layer even where BML_PRI is set and the tile beneath it had priority.
* **Transparent pixels forfeit priority.** A transparent tile pixel has nothing to prioritize, so sprites, the bitmap layer and the backdrop show through it regardless of the PRI bit.
* **T2_PRI is active low.** Clearing R50 bit 0 places T2 above sprites unconditionally; setting it makes T2 obey the per-tile PRI bit in the same way as T1.
* **A non-priority bitmap layer still shows through transparent tiles.** With BML_PRI clear the bitmap layer sits below the tile layers, but it remains visible wherever the tile pixel above it is transparent.
* **Sprite to sprite priority** is unchanged from the TMS9918A: the lowest numbered sprite in the attribute table wins.

## Palette RAM

The F18A provides 64 palette entries organized as 4 palettes of 16 colors each.

### Color Format

Each palette entry is 16 bits (2 bytes) in `0xARGB` format:

| Bits | Component | Range |
|------|-----------|-------|
| 15-12 | Alpha | 0x0 - 0xF (0xF = fully opaque) |
| 11-8 | Red | 0x0 - 0xF (16 levels) |
| 7-4 | Green | 0x0 - 0xF (16 levels) |
| 3-0 | Blue | 0x0 - 0xF (16 levels) |

Color 0 in palette 0 is always treated as transparent (shows the background/border color from R07).

### Writing Palette Entries

1. Write to R47 with bit 7 set, palette index in bits 5-0, and optionally bit 6 for auto-increment:
   ```
   R47 = 0x80 | (auto_increment ? 0x40 : 0x00) | palette_index
   ```
2. Write low byte (GB: Green in bits 7-4, Blue in bits 3-0) to data port
3. Write high byte (AR: Alpha in bits 7-4, Red in bits 3-0) to data port

If auto-increment (bit 6) is enabled, the palette index advances after each complete entry, allowing sequential palette fills without re-setting R47. If auto-increment is not set, DPM (bit 7) is cleared after each complete entry, returning the data port to VRAM mode.

> **Endianness note:** The palette bytes are stored in little-endian order internally (ARM native). The low byte is written first (containing Green and Blue nibbles), then the high byte (containing Alpha and Red nibbles).

### Default Palettes

**Palette 0 - TMS9918A Standard Colors:**

| Index | Color | Value (0xARGB) |
|-------|-------|---------------|
| 0 | Transparent | `0x0000` |
| 1 | Black | `0xF000` |
| 2 | Medium Green | `0xF2C3` |
| 3 | Light Green | `0xF5D6` |
| 4 | Dark Blue | `0xF54F` |
| 5 | Light Blue | `0xF76F` |
| 6 | Dark Red | `0xFD54` |
| 7 | Cyan | `0xF4EF` |
| 8 | Medium Red | `0xFF54` |
| 9 | Light Red | `0xFF76` |
| 10 | Dark Yellow | `0xFDC3` |
| 11 | Light Yellow | `0xFED6` |
| 12 | Dark Green | `0xF2B2` |
| 13 | Magenta | `0xFC5C` |
| 14 | Grey | `0xFCCC` |
| 15 | White | `0xFFFF` |

**Palette 1** - ECM1 version of palette 0 (index 0 always transparent)

**Palette 2** - IBM CGA colors

**Palette 3** - ECM1 version of palette 2

## GPU (TMS9900 Processor)

The F18A includes a programmable TMS9900 processor ("GPU") that can execute code from VRAM. On the PICO9918, this is implemented in ARM Thumb assembly (Cortex-M0+ for RP2040 in `thumb9900_m0.S`, Cortex-M33 for RP2350 in `thumb9900_m33.S`).

### Starting the GPU

1. Write the program start address MSB to R54
2. Write the program start address LSB to R55 (triggers execution)

```
; Start GPU program at VRAM address >4000
Write 0x40 to R54     ; address MSB
Write 0x00 to R55     ; address LSB - triggers execution
```

The default GPU program addresses are `>4000` and `>4800` (preload areas in GRAM1).

### GPU Auto-Trigger

The GPU can be set to automatically trigger on each scanline or frame:
* **R50 bit 6 (GPU_HTRIG):** Triggers GPU on every horizontal sync (each scanline)
* **R50 bit 5 (GPU_VTRIG):** Triggers GPU on every vertical sync (each frame)

### GPU Status

* **S2 bit 7:** Set while GPU is executing
* **R56 read bit 0:** GPU running flag

### GPU Memory Access

The GPU has full access to the 64KB F18A VRAM address space, including the memory-mapped registers at `0x6000` and status registers at `0xB000`. The MPU guards a region at `0x8000` — accessing this address triggers DMA operations.

### GPU DMA

The GPU provides a block DMA engine controlled via a command structure at VRAM address `0x8000`:

| Offset | Size | Field | Description |
|--------|------|-------|-------------|
| `+0x00` | 2 bytes | Source | Source VRAM address (big-endian) |
| `+0x02` | 2 bytes | Dest | Destination VRAM address (big-endian) |
| `+0x04` | 1 byte | Width | Bytes to copy per row |
| `+0x05` | 1 byte | Height | Number of rows |
| `+0x06` | 1 byte | Stride | Row width in VRAM |
| `+0x07` | 1 byte | Params | Bit 0: source fixed (no increment), Bit 1: dest reverse |
| `+0x08` | 1 byte | Status | 0 = ready, non-zero = busy |

DMA is triggered by accessing the protected memory page at `0x8000`. The MPU fault handler intercepts the access and performs the DMA operation.

## VRAM Access Protocol

### Address Register (Two-Stage Write)

VRAM access requires writing two bytes to the address/register port (MODE=1):

**Stage 1:** Address low byte (bits 7-0)

**Stage 2:** Control byte:

| Bit | Description |
|-----|-------------|
| 7 | Must be 0 for address operations |
| 6 | Read/Write mode (0 = read with prefetch, 1 = write) |
| 5-0 | Address high bits (13-8) |

Full address = `(low_byte) | ((high_byte & 0x3F) << 8)`

For reads (bit 6 = 0), the read-ahead buffer is immediately populated with the byte at the target address and the address is incremented.

### Auto-Increment

After each data port read or write, the address pointer is incremented by the signed value in R48 (default: 1). This allows:
* Forward scanning: R48 = 1 (default)
* Reverse scanning: R48 = 0xFF (-1)
* Skip patterns: R48 = 2, 4, etc.
* Hold address: R48 = 0

### Register Write (Two-Stage Write)

**Stage 1:** Register value

**Stage 2:** Register number with bit 7 set:

| Bit | Description |
|-----|-------------|
| 7 | Must be 1 for register operations |
| 6 | Must be 0 |
| 5-0 | Register number (0-7 when locked, 0-63 when unlocked) |

## VDP Detection Code

The widely accepted method for detecting an F18A or PICO9918 is to use a self-modifying GPU program. A tiny 6-byte TMS9900 program is written to VRAM and triggered via the GPU. If the F18A/PICO9918 is present, the GPU executes the program which clears its own first instruction — proving the GPU exists. On a stock TMS9918A, the GPU registers (54 and 55) map to registers 6 and 7, so no GPU executes and the program bytes remain unchanged.

### GPU Detection Program (TMS9900 Machine Code)

```
>3F00:  04E0 3F00    CLR  @>3F00    ; clear the word at >3F00 (this instruction itself)
>3F04:  0340         IDLE           ; halt the GPU
```

Total: 6 bytes. The `CLR @>3F00` instruction zeroes address `>3F00`, which is the opcode of the `CLR` instruction itself. After the GPU runs, the byte at `>3F00` will be `>00`. If no GPU is present, it remains `>04` (the high byte of the `CLR` opcode).

### C Example

```c
const uint8_t gpu_detect[] = { 0x04, 0xE0, 0x3F, 0x00, 0x03, 0x40 };

// Returns: 0 = stock TMS9918A, 1 = F18A, 2 = PICO9918
int detect_f18a(void)
{
    vdp_wreg(57, 0x1C);                      // unlock (x2)
    vdp_wreg(57, 0x1C);
    vdp_wreg(1, 0xE0);                       // restore R01 (unlock clobbered it on stock VDP)
    vdp_vwrite(0x3F00, gpu_detect, 6);        // load GPU program
    vdp_wreg(54, 0x3F);                       // GPU PC = >3F00
    vdp_wreg(55, 0x00);                       // trigger GPU

    if (vdp_vread(0x3F00) != 0x00) {
        vdp_wreg(6, 0x00);                    // restore R06/R07 (R54/R55 mapped to these on stock VDP)
        vdp_wreg(7, 0xF0);
        return 0;                              // stock TMS9918A
    }

    vdp_wreg(15, 0x01);                       // select S1
    uint8_t sr1 = vdp_status_read();
    vdp_wreg(15, 0x00);                        // restore S0 selection
    return (sr1 == 0xE8) ? 2 : 1;             // PICO9918 or real F18A
}
```

> **Note:** Writing to registers 54 and 55 on a stock TMS9918A maps to registers 6 and 7 (only the low 3 bits of the register number are used). After a failed detection, restore these to appropriate values for your application.
