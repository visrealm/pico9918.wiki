This page is a programmer's reference for the F18A-compatible enhanced features available on the PICO9918 (firmware v1.0.1 and newer). The F18A is an FPGA-based TMS9918A replacement created by Matthew Hagerty. The PICO9918 implements many of its enhanced features.

The F18A extensions are fully backwards-compatible. When locked (the default state at power-on), the PICO9918 behaves as a standard TMS9918A. Enhanced features are only available after performing the [unlock sequence](#unlock-sequence).

> Items marked **(PICO9918)** are specific to the PICO9918 and are not present on the original F18A hardware. Where the PICO9918 deliberately behaves differently from an F18A rather than simply adding something, it is listed under [Differences from the F18A](#differences-from-the-f18a).

## Contents

* [Memory Map (F18A Mode)](#memory-map-f18a-mode)
* [Unlock Sequence](#unlock-sequence)
* [Register Map](#register-map)
* [Standard Registers (R00-R07)](#standard-registers-r00-r07)
* [F18A Enhanced Registers (R08-R63)](#f18a-enhanced-registers-r08-r63)
* [Reading Status Registers](#reading-status-registers)
* [Status Registers](#status-registers)
* [Enhanced Color Modes (ECM)](#enhanced-color-modes-ecm)
* [Tile Layers](#tile-layers)
* [Scrolling](#scrolling)
* [Text Modes](#text-modes)
* [Double-Row Mode](#double-row-mode)
* [Bitmap Layer](#bitmap-layer)
* [Sprite Enhancements](#sprite-enhancements)
* [Compositing and Layer Priority](#compositing-and-layer-priority)
* [Palette RAM](#palette-ram)
* [GPU (TMS9900 Processor)](#gpu-tms9900-processor)
  * [Getting a Program In](#getting-a-program-in)
  * [Running a Program](#running-a-program)
  * [Calling Into a Resident Program](#calling-into-a-resident-program)
  * [What to Use It For](#what-to-use-it-for)
  * [GPU DMA](#gpu-dma)
* [VRAM Access Protocol](#vram-access-protocol)
* [VDP Detection Code](#vdp-detection-code)
* [Differences from the F18A](#differences-from-the-f18a)

## Memory Map (F18A Mode)

When F18A mode is active, the GPU can access a 16-bit address space. The following regions have defined purposes:

![The 64KB F18A mode address space on the PICO9918 and on an F18A side by side, to scale at 4KB per page. Both chips define the same structures at the same addresses - base VRAM in the low 16KB, palette RAM at 0x5000, the VDP registers at 0x6000, the raster status bytes at 0x7000, the write-trapped GPU DMA page at 0x8000, the status registers at 0xB000 and the GPU workspace register at 0xFFFE - and differ only in what fills the gaps between them: usable GPU RAM on the PICO9918, and mirrors of the structure above or no free RAM on an F18A, which also has 2KB of GRAM rather than 4KB](images/pico9918-f18a-memory-map.svg)

| Address Range | Size | Contents |
|---------------|------|----------|
| `0x0000`-`0x3FFF` | 16 KB | Base VRAM (standard TMS9918A compatible) |
| `0x4000`-`0x4FFF` | 4 KB | GRAM - GPU RAM. All 4KB is real RAM here **(PICO9918)**; on an F18A only the low 2KB exists and `0x4800`-`0x4FFF` is a mirror of it. **Nothing initialises it here (PICO9918)**, so it powers up holding whatever the RAM came up with; an F18A boots with an undocumented resident program in it, reachable at both addresses through the mirror |
| `0x5000`-`0x507F` | 128 B | PRAM - Palette RAM (64 entries x 2 bytes) |
| `0x5080`-`0x5FFF` | ~4 KB | GRAM1b - free RAM **(PICO9918)** |
| `0x6000`-`0x603F` | 64 B | VREG - VDP Registers (memory-mapped, read/write) |
| `0x6040`-`0x6FFF` | ~4 KB | GRAM2 **(PICO9918)** |
| `0x7000` | 1 B | Current scanline (read-only) |
| `0x7001` | 1 B | Blanking status (read-only) |
| `0x7002`-`0x7FFF` | ~4 KB | GRAM3 **(PICO9918)** |
| `0x8000`-`0x801F` | 32 B | Reserved. `0x8000`-`0x8008` is the [GPU DMA](#gpu-dma) command block; the whole page is write-protected to detect the trigger |
| `0x8020`-`0xAFFF` | ~12 KB | GRAM3 continued **(PICO9918)** |
| `0xB000`-`0xB00F` | 16 B | Status registers S0-S15, readable and writable by the GPU **(PICO9918)** |
| `0xB010`-`0xFFFD` | ~20 KB | GRAM4 **(PICO9918)** |
| `0xFFFE`-`0xFFFF` | 2 B | GPU workspace register R0 - **not free** |

Every address in the 64KB space is backed by real RAM on the PICO9918, so the gaps between the defined regions are usable as additional GPU RAM **(PICO9918)**. Three cautions:

* The GPU's workspace pointer is `0xFFFE`, so the last two bytes of GRAM4 hold R0. Writing there corrupts the running program's R0.
* Writes anywhere in `0x8000`-`0x801F` are trapped in order to detect a DMA trigger, so that page must not be used as general RAM.
* Because every address is real RAM, the F18A's region mirrors are not reproduced. An F18A decodes GRAM, the palette and the VDP registers on the top nibble alone, so each one repeats through its 4KB region: the 128-byte palette, for instance, can be reached at 32 different addresses between `0x5000` and `0x5FFF`. Here only the canonical address works, and a mirror alias reads or writes unrelated RAM. Address the palette at `0x5000 + index * 2` and the registers at `0x6000 + register`.

The base VRAM at `0x0000`-`0x3FFF` remains accessible via the standard VRAM address mask (`0x3FFF`) for normal TMS9918A operations. The extended address space is only accessible to the GPU. The display hardware also only ever fetches name, colour, pattern, sprite and bitmap data from the low 16KB, whatever the GPU can address.

## Unlock Sequence

F18A enhanced features are accessed by unlocking the extended register set. The unlock sequence writes the value `0x1C` to register 57 twice:

```
Write 0x1C to register 57    ; first unlock step
Write 0x1C to register 57    ; second unlock step - F18A now unlocked
```

Only the top 6 bits of the value are tested, so `0x1C`, `0x1D`, `0x1E` and `0x1F` are all accepted. `0x1C` is the conventional choice.

A PICO9918 can be set to refuse this sequence, so that software which switches to F18A features whenever it finds them shows its standard mode instead. See [F18A Mode](PICO9918-Programmers-Reference#f18a-mode-pico9918) for the PICO9918 key that unlocks it anyway.

The value was picked because on a real TMS9918A, writing to register 57 maps to register 1 (only the low 3 bits of the register number are used). The value `0x1C` in register 1 selects 4K VRAM, blanks the screen, disables interrupts, selects an illegal mode (both M1 and M2 set) and sets the unused bit 2: a combination no working software would ever use, let alone write twice consecutively.

> **Important:** After unlocking, you should immediately restore register 1 to a sane value (e.g. `0xE0`), since on non-F18A hardware the unlock writes landed in register 1. That aliasing is also what the [GPU detection](#vdp-detection-code) trick relies on: on a stock VDP the register number is masked to 3 bits, so writes to registers 8-63 land in registers 0-7. While locked, both the PICO9918 and an F18A keep that aliasing only with R00 bit 1 (M4) clear; with M4 set, writes to registers above 7 are ignored instead. Register 57 is the one exception either way, so that unlocking is always possible.

**Effects of unlocking:**
* Register write mask changes from `0x07` (registers 0-7 only) to `0x3F` (registers 0-63)
* All F18A enhanced registers (8-63) become accessible
* Enhanced display features (tile layers, bitmap layer, ECM, GPU) become available
* Palette RAM access becomes available
* Sprites become available in the text modes
* R30 (max sprites per scanline) is reset to 31

**Locking (reset to standard TMS9918A):**

Writing any value with bit 7 set to register 50 performs a reset: it re-locks the F18A and restores every register to its power-on default, leaving VRAM and the palette untouched. If bit 6 is also set (`0xC0`), palette 0 is additionally restored from the configured startup palette **(PICO9918)**. A register 57 write whose top six bits are not the unlock pattern also re-locks, immediately, without touching the other registers.

**Detection:**

Status register 1 returns `0xE8` when F18A mode is available (`0xE0` = F18A identifier, `0x08` = emulation marker indicating this is in fact a PICO9918). Bits 1-0 of that register are live status flags, so always mask them off before comparing. See [Status Register 1](#status-register-1---f18a-identification).

## Register Map

All 64 registers at a glance. Registers marked *unused* are decoded but ignored: writing them has no effect. Defaults are the values after power-on or after a register reset (R50 bit 7).

| Reg | Hex | Name | Default | Purpose |
|-----|-----|------|---------|---------|
| 0 | `0x00` | [Mode Control 1](#register-00-0x00---mode-control-1) | `0x00` | M3/M4/M5 mode bits, horizontal interrupt enable, external VDP |
| 1 | `0x01` | [Mode Control 2](#register-01-0x01---mode-control-2) | `0x40` | Blanking, vertical interrupt enable, M1/M2, sprite size and magnification |
| 2 | `0x02` | [Name Table base](#register-02-0x02---name-table-base-address) | `0x00` | Tile layer 1 name table |
| 3 | `0x03` | [Colour Table base](#register-03-0x03---color-table-base-address) | `0x10` | Tile layer 1 colour table, or attribute table in ECM1-3 |
| 4 | `0x04` | [Pattern Table base](#register-04-0x04---pattern-table-base-address) | `0x01` | Shared by both tile layers |
| 5 | `0x05` | [Sprite Attribute Table base](#register-05-0x05---sprite-attribute-table-base-address) | `0x0A` | |
| 6 | `0x06` | [Sprite Pattern Table base](#register-06-0x06---sprite-pattern-table-base-address) | `0x02` | |
| 7 | `0x07` | [Foreground / Background colour](#register-07-0x07---foreground--background-color) | `0xF2` | Text foreground, backdrop and border |
| 8-9 | `0x08`-`0x09` | *unused* | - | |
| 10 | `0x0A` | [Name Table 2 base](#register-10-0x0a---name-table-2-base-address) | `0x00` | Tile layer 2 |
| 11 | `0x0B` | [Colour Table 2 base](#register-11-0x0b---color-table-2-base-address) | `0x00` | Tile layer 2 colour or attribute table |
| 12-14 | `0x0C`-`0x0E` | *unused* | - | |
| 15 | `0x0F` | [Status Register Select](#register-15-0x0f---status-register-select) | `0x00` | Also the timing counter controls |
| 16-18 | `0x10`-`0x12` | *unused* | - | |
| 19 | `0x13` | [Horizontal Interrupt Line](#register-19-0x13---horizontal-interrupt-line) | `0x00` | 0 disables |
| 20-23 | `0x14`-`0x17` | *unused* | - | |
| 24 | `0x18` | [Palette Select](#register-24-0x18---palette-select) | `0x00` | Per-layer palette select |
| 25 | `0x19` | [Tile 2 Horizontal Scroll](#register-25-0x19---tile-2-horizontal-scroll) | `0x00` | |
| 26 | `0x1A` | [Tile 2 Vertical Scroll](#register-26-0x1a---tile-2-vertical-scroll) | `0x00` | |
| 27 | `0x1B` | [Tile 1 Horizontal Scroll](#register-27-0x1b---tile-1-horizontal-scroll) | `0x00` | |
| 28 | `0x1C` | [Tile 1 Vertical Scroll](#register-28-0x1c---tile-1-vertical-scroll) | `0x00` | |
| 29 | `0x1D` | [Page Size and Pattern Offset](#register-29-0x1d---page-size-and-pattern-offset-control) | `0x00` | |
| 30 | `0x1E` | [Max Sprites Per Scanline](#register-30-0x1e---maximum-scanline-sprites) | 4 | Power-on value comes from the [[Configurator]] sprites-per-scanline option (4, 8, 16 or 32; 4 by default) |
| 31 | `0x1F` | [Bitmap Layer Control](#register-31-0x1f---bitmap-layer-control) | `0x00` | |
| 32 | `0x20` | [Bitmap Layer base address](#register-32-0x20---bitmap-layer-base-address-msb) | `0x00` | |
| 33 | `0x21` | [Bitmap Layer X position](#register-33-0x21---bitmap-layer-x-position) | `0x00` | |
| 34 | `0x22` | [Bitmap Layer top row](#register-34-0x22---bitmap-layer-top-row) | `0x00` | |
| 35 | `0x23` | [Bitmap Layer width](#register-35-0x23---bitmap-layer-width) | `0x00` | |
| 36 | `0x24` | [Bitmap Layer height](#register-36-0x24---bitmap-layer-height) | `0x00` | |
| 37-46 | `0x25`-`0x2E` | *unused* | - | |
| 47 | `0x2F` | [Palette Data Port Control](#register-47-0x2f---palette-data-port-control) | `0x00` | |
| 48 | `0x30` | [VRAM Address Increment](#register-48-0x30---vram-address-increment) | `0x01` | |
| 49 | `0x31` | [Enhanced Features 1](#register-49-0x31---enhanced-features-1) | `0x00` | Tile 2 enable, row 30, ECM levels, sprite Y mode |
| 50 | `0x32` | [Enhanced Features 2](#register-50-0x32---enhanced-features-2) | `0x00` | Reset, GPU triggers, tile 1 disable, sprite reporting, scanlines, attributes, tile 2 priority |
| 51 | `0x33` | [Max Sprites Per Frame](#register-51-0x33---maximum-sprites-per-frame) | 32 | |
| 52-53 | `0x34`-`0x35` | *unused* | - | |
| 54 | `0x36` | [GPU Program Counter MSB](#register-54-0x36---gpu-program-counter-msb) | `0x40` | |
| 55 | `0x37` | [GPU Program Counter LSB](#register-55-0x37---gpu-program-counter-lsb) | `0x00` | Writing triggers the GPU |
| 56 | `0x38` | [GPU Control](#register-56-0x38---gpu-control--status) | `0x00` | |
| 57 | `0x39` | [F18A Unlock](#register-57-0x39---f18a-unlock) | `0x00` | |
| 58 | `0x3A` | [Configuration Option Index](#register-58-0x3a---configuration-option-index-pico9918) | `0x00` | **(PICO9918)** |
| 59 | `0x3B` | [Configuration Option Value](#register-59-0x3b---configuration-option-value-pico9918) | `0x00` | **(PICO9918)** |
| 60-62 | `0x3C`-`0x3E` | *unused* | - | |
| 63 | `0x3F` | [Flash Operation Control](#register-63-0x3f---flash-operation-control-pico9918) | `0x00` | **(PICO9918)** |

The GPU can read and write all of them at `0x6000`-`0x603F`. From the host side, a register can be read back through S15: set a *read* address of `0xrr00` and then read S15, which returns register `rr`. See [Status Register 15](#status-register-15---register-value).

## Standard Registers (R00-R07)

These eight registers are the original TMS9918A set, and they are always accessible whether locked or unlocked.

Two of them (R00 and R01) select the display mode and hold the global control bits. The other six describe where things live: the VDP has no fixed memory map, so the programmer places every table in VRAM and tells the VDP where it went. Each register holds only the **high** bits of its table's address, because the hardware supplies the low bits itself as it walks the table. That is why every table has a minimum alignment.

| Register | Points at | What it holds | Size | Alignment |
|---|---|---|---|---|
| R02 | Name table | One tile name per screen cell | 768 bytes, 960 in row 30 | 1KB |
| R03 | Colour table | Tile colours, or an attribute byte per tile in ECM1-3 | 32 bytes to 6KB, mode dependent | 64 bytes |
| R04 | Pattern table | 8 bytes of bitmap per tile shape | 2KB per bitplane | 2KB |
| R05 | Sprite attribute table | 4 bytes per sprite | 128 bytes | 128 bytes |
| R06 | Sprite pattern table | 8 bytes of bitmap per sprite shape | 2KB per bitplane | 2KB |
| R07 | Not an address | Two colour indices | | |

The name table is the screen, the pattern table is the font, and the colour table says what colour to paint it in. Sprites repeat the same idea with their own two tables.

### Register 00 (0x00) - Mode Control 1

The first of the two mode registers. Its mode bits are the high half of the mode selection (the rest are in R01); the remaining bits are the horizontal interrupt enable and the external video input.

![Register 0 Mode Control 1 bit layout: bits 7 to 5 reserved, bit 4 IE1 horizontal interrupt enable, bit 3 M5 double-row mode, bit 2 M4 80-column text mode select, bit 1 M3 Graphics II mode select, bit 0 EVD external VDP enable, not implemented](images/pico9918-bits-r00-mode-control-1.svg)

| Bit | Name | Description |
|-----|------|-------------|
| 7-5 | - | Reserved (0) |
| 4 | IE1 | Horizontal interrupt enable (0 = disabled, 1 = enabled) |
| 3 | M5 | Double-row mode **(PICO9918)** - see [Double-Row Mode](#double-row-mode) |
| 2 | M4 | 80-column text mode select |
| 1 | M3 | Graphics II mode select |
| 0 | EVD | External VDP enable. Not implemented, ignored |

**IE1** enables the horizontal (scanline) interrupt. The two interrupt sources are independent and both must be enabled separately:

| Source | Flag | Enable |
|--------|------|--------|
| End of frame | S0 bit 7 | R01 bit 5 (IE0) |
| Scanline reached R19 | S1 bit 0 (HF) | R00 bit 4 (IE1) |

With IE1 clear, R19 still sets the HF flag but `/INT` is never asserted, so the scanline interrupt can only be polled.

### Register 01 (0x01) - Mode Control 2

The second mode register. Besides the two low mode bits it carries the display enable, the frame interrupt enable, and the two sprite bits that apply to every sprite at once.

![Register 1 Mode Control 2 bit layout: bit 7 RAM size select, ignored because memory is always 16 kilobytes, bit 6 BL display active, bit 5 IE0 vertical interrupt enable, bit 4 M1 text mode select, bit 3 M2 multicolor mode select, bit 2 reserved, bit 1 SI sprite size, bit 0 MAG sprite magnification](images/pico9918-bits-r01-mode-control-2.svg)

| Bit | Name | Description |
|-----|------|-------------|
| 7 | RAM | RAM size (0 = 4KB, 1 = 16KB). Ignored - memory is always 16KB |
| 6 | BL | Display active (0 = blank, 1 = active) |
| 5 | IE0 | Vertical interrupt enable (0 = disabled, 1 = enabled) |
| 4 | M1 | Text mode select |
| 3 | M2 | Multicolor mode select |
| 2 | - | Reserved (0) |
| 1 | SI | Sprite size (0 = 8x8, 1 = 16x16) |
| 0 | MAG | Sprite magnification (0 = 1x, 1 = 2x) |

**BL** blanks the display to the backdrop colour. It does not stop the VDP or affect VRAM access, and the interrupts keep running: it simply hides the picture, which on original hardware is the polite way to load a screen without showing the process.

**SI** and **MAG** are global, resizing every sprite at once. Magnification doubles each sprite pixel, so a magnified 16x16 sprite covers 32x32 screen pixels while still using 32 bytes of pattern data. When unlocked, individual sprites can override SI - see [Extended Sprite Attribute Byte 3](#extended-sprite-attribute-byte-3).

**Display mode selection (M1-M4 bits):**

| M1 (R01.4) | M2 (R01.3) | M3 (R00.1) | M4 (R00.2) | Mode |
|------------|-----------|-----------|-----------|------|
| 0 | 0 | 0 | 0 | Graphics I |
| 0 | 0 | 1 | 0 | Graphics II |
| 1 | 0 | 0 | 0 | Text (40 column) |
| 0 | 1 | 0 | 0 | Multicolor |
| 1 | 0 | 0 | 1 | Text 80-column |

### Register 02 (0x02) - Name Table Base Address

The name table is the screen map: one byte per character cell, in reading order, left to right and then top to bottom. Each byte is a tile *name*, an index into the pattern table, so the name table is what you write to put a character on the screen.

![Register 2 Name Table Base Address bit layout: bits 7 to 4 unused, bits 3 to 0 hold name table address bits 13 to 10](images/pico9918-bits-r02-name-table-base-address.svg)

| Bits | Description |
|------|-------------|
| 3-0 | Name table address bits 13-10 |

Address = `(R02 & 0x0F) << 10`

A row is 32 bytes in the graphics modes, or 40 or 80 bytes in the text modes, so a 24-row screen occupies 768, 960 or 1920 bytes. The graphics-mode page is nevertheless a full 1KB (32 columns x 32 rows), which leaves eight rows below a 24-row display that are addressable but never displayed. [Scrolling](#scrolling) can reach them, and bits 1-0 double as the scroll page bits.

In 80-column text mode, bits 1-0 are ignored while locked, limiting the name table to 4KB boundaries for 9938 compatibility. All four bits are used once unlocked, so the T80 name table can sit on any 1KB boundary.

### Register 03 (0x03) - Color Table Base Address

The colour table gives the tiles their colours. How much of it is used, and what a single entry covers, changes completely with the mode:

| Mode | One entry covers | Table size | Entry format |
|---|---|---|---|
| Graphics I | Eight consecutive patterns (`name >> 3`) | 32 bytes | Foreground in bits 7-4, background in bits 3-0 |
| Graphics II | One row of one pattern, in parallel with the pattern table | Up to 6KB | Foreground in bits 7-4, background in bits 3-0 |
| Multicolor | Nothing, the table is unused | - | Colours come from the pattern table instead |
| Text 40/80 | Nothing, unless position attributes (R50 bit 1) are on | - | R07 supplies both colours |
| ECM1-3 | One tile, or one screen position | 256 bytes up to name table size | An [attribute byte](#tile-attribute-byte-ecm1-3) |

In Graphics I that is only 32 bytes for the whole screen, which is the mode's defining limitation: patterns 0-7 share one foreground and background pair, patterns 8-15 share the next, and so on. Graphics II removes the limit by giving every pattern row its own colour byte. A colour index of 0 in either nibble is transparent and lets the backdrop through.

| Mode | Bits Used | Address Calculation |
|------|-----------|-------------------|
| Graphics I | 7-0 | `R03 << 6` |
| Graphics II | 7 only | `(R03 & 0x80) << 6` (see below) |
| Multicolor | 7-0 | `R03 << 6` |
| ECM1-3 | 7-0 | `R03 << 6` - the table becomes an [attribute table](#attribute-table-addressing) |

In Graphics II the remaining bits are not part of the base address, they are masks: bits 6-5 mask which of the three colour thirds come from the first third, and bits 4-0 mask the tile name before it indexes **both** the colour table and the pattern table. See [Graphics II: three tables in one](#graphics-ii-three-tables-in-one).

### Register 04 (0x04) - Pattern Table Base Address

The pattern table holds the tile shapes. Each pattern is 8 bytes, one byte per row, most significant bit leftmost, so 256 patterns fill 2KB. A name table byte of `n` selects the eight bytes at `base + n * 8`, and the display reads the one byte matching the scanline's position within the cell.

Both tile layers share this one table. In ECM1-3 each extra bitplane is a further block above the base, spaced by R29's tile pattern offset - see [ECM Pattern Table Layout](#ecm-pattern-table-layout).

| Mode | Bits Used | Address Calculation |
|------|-----------|-------------------|
| Graphics I, Multicolor, Text 40/80 | 2-0 | `(R04 & 0x07) << 11` |
| Graphics II | 2 only | `(R04 & 0x04) << 11` - bits 1-0 become masks, see below |

#### Graphics II: three tables in one

Graphics II exists to escape the 256-pattern limit. The screen is divided into three **thirds** of eight rows each, and each third gets its own 2KB pattern table and its own 2KB colour table. That is 3 x 256 = 768 patterns, exactly one per cell of a 32x24 screen, so every cell of the display can be unique - which is how the mode gets used to draw full-screen bitmaps.

The address is assembled from four fields rather than added together:

![The Graphics II pattern address is four concatenated fields: the 8KB half from R04 bit 2, the screen third, the name table byte, and the row within the pattern](images/pico9918-g2-pattern-address.svg)

So **R04 bits 1-0 are not address bits, they are an AND mask applied to the third number**. With both set, the three thirds sit 2KB apart as usual. Clearing one forces the thirds it covers to fall back on the first third's table, and that is the VRAM saving: a screen that repeats the same 256 patterns in every third has no need of three copies of them.

| R04 bits 1-0 | Rows 0-7 | Rows 8-15 | Rows 16-23 | Pattern data needed |
|---|---|---|---|---|
| `11` | base | base + `0x0800` | base + `0x1000` | 6KB, three independent thirds |
| `01` | base | base + `0x0800` | base | 4KB, bottom third repeats the top |
| `10` | base | base | base + `0x1000` | 4KB, top two thirds shared, 2KB hole at `+0x0800` |
| `00` | base | base | base | 2KB, one table for the whole screen |

The colour table works the same way, one bit at a time, using **R03 bits 6-5** in place of R04 bits 1-0 (bit 6 masks the `0x1000` step, bit 5 the `0x0800` step). The two are independent, so a screen can share pattern thirds while keeping three separate colour thirds, or the reverse.

Common setups:

| R04 | R03 | Result |
|---|---|---|
| `0x03` | `0xFF` | Standard Graphics II. Patterns at `0x0000`-`0x17FF`, colours at `0x2000`-`0x37FF`, 12KB in total |
| `0x00` | `0x9F` | One shared 2KB pattern table at `0x0000` and one shared 2KB colour table at `0x2000`, 4KB in total |
| `0x03` | `0x9F` | Three pattern thirds, one shared colour third |
| `0x00` | `0xFF` | One shared pattern third, three colour thirds - the same 256 shapes recoloured per third |

> **Keep R03 bits 4-0 set.** Those five bits mask the tile *name* for the pattern table as well as the colour table, so they are not part of the colour table's address at all. Clearing them silently truncates the pattern names too: `R03 = 0x80` leaves a name mask of `0x07`, and only patterns 0-7 can ever be drawn. Use `0x1F` in those bits unless you are deliberately folding the name space down.

In row 30 mode the six extra rows behave as a fourth third at `+0x1800`, so a full 30-row Graphics II screen would want 8KB of patterns and 8KB of colours: the entire 16KB, with nothing left for the name table. Row 30 and Graphics II therefore have to share thirds.

### Register 05 (0x05) - Sprite Attribute Table Base Address

The sprite attribute table is the sprite list: four bytes per sprite - Y, X, pattern name, and colour plus flags - for 32 sprites, so 128 bytes. Sprites are processed in table order, and that order is also their priority: sprite 0 is drawn in front of sprite 1.

![A sprite attribute table entry: four bytes per sprite, with sprite 1 expanded. Byte +0 is the Y position less one, where 0xD0 ends the list; byte +1 is the X position, which the early clock bit shifts left; byte +2 is the sprite pattern index, whose low two bits are ignored for 16x16 sprites; and byte +3 is expanded bit by bit into EC early clock at bit 7, flip X at bit 6, flip Y at bit 5, per-sprite size or opaque at bit 4, and the colour at bits 3 to 0, which becomes the palette select in ECM1-3. Bits 6 to 4 exist only in F18A mode](images/pico9918-sat-entry.svg)

Address = `(R05 & 0x7F) << 7`

The list can end early. A Y value of `0xD0` terminates it, so unused sprites cost nothing, and R51 caps how many entries are processed per frame regardless. In row 30 mode the `0xD0` terminator is disabled - see [Row 30 Mode Sprites](#row-30-mode-sprites). For the meaning of the fourth byte, see [Extended Sprite Attribute Byte 3](#extended-sprite-attribute-byte-3).

### Register 06 (0x06) - Sprite Pattern Table Base Address

The sprite shapes, laid out exactly like the tile pattern table: 8 bytes per 8x8 pattern, 256 patterns in 2KB. It is a separate table from the tile patterns, though nothing stops both registers pointing at the same place.

Address = `(R06 & 0x07) << 11`

Each pattern is eight bytes at `base + name * 8`, one byte per row, and bit 7 is the leftmost pixel of each row:

![An 8x8 sprite pattern is eight bytes, one per row, shown as a pixel grid holding a space invader shape. Bit 7 is the leftmost pixel of each row, and each row is listed beside the grid with its offset, binary value and hex value: +0 0x18, +1 0x3C, +2 0x7E, +3 0xDB, +4 0xFF, +5 0x24, +6 0x5A, +7 0xA5](images/pico9918-sprite-pattern-8x8.svg)

A 16x16 sprite (R01 bit 1, or the per-sprite size bit) is built from four consecutive patterns, 32 bytes, ordered as the left half top to bottom followed by the right half top to bottom. The low two bits of the sprite's name are ignored in that mode, so 16x16 sprite names effectively step by 4.

![A 16x16 sprite drawn as four separate 8x8 pattern blocks that assemble into a space invader, filled a column at a time: pattern n is the top-left block at bytes +0 to +7, pattern n+1 the bottom-left at +8 to +15, pattern n+2 the top-right at +16 to +23, and pattern n+3 the bottom-right at +24 to +31. The low two bits of the name are ignored, so names step by 4 and the address is base + (name & 0xFC) * 8](images/pico9918-sprite-pattern-16x16.svg)

### Register 07 (0x07) - Foreground / Background Color

![Register 7 Foreground and Background Color bit layout: bits 7 to 4 text mode foreground colour, bits 3 to 0 background and border colour](images/pico9918-bits-r07-foreground-background-color.svg)

| Bits | Description |
|------|-------------|
| 7-4 | Foreground color (text mode) |
| 3-0 | Background / border color |

The low nibble is the **backdrop**: it fills the border around the display and shows through wherever every layer has left a transparent pixel, in every mode. It is what gives colour index 0 its appearance, and it is the last layer in the [compositing](#compositing-and-layer-priority) order.

The high nibble is the text foreground colour and applies only to the two text modes, where it colours the set pixels of each character. It is unused in the graphics modes, which take their foreground from the colour table instead.

## F18A Enhanced Registers (R08-R63)

These registers are only accessible when F18A mode is [unlocked](#unlock-sequence).

### Register 10 (0x0A) - Name Table 2 Base Address

![Register 10 Name Table 2 Base Address bit layout: bits 7 to 4 unused, bits 3 to 0 hold tile layer 2 name table address bits 13 to 10](images/pico9918-bits-r10-name-table-2-base-address.svg)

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

![Register 15 Status Register Select bit layout: bit 7 reserved, bit 6 CNT_RST counter reset, bit 5 CNT_SNAP counter snapshot, bit 4 CNT_START counter start and stop, bits 3 to 0 SR_SEL status register index to read](images/pico9918-bits-r15-status-register-select.svg)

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

When non-zero, the HF flag in status register 1 (bit 0) is set as the VDP reaches the specified scanline. `/INT` is only asserted if IE1 (R00 bit 4) is also set; otherwise HF must be polled. Reading status register 1 clears HF and releases the interrupt.

The comparison is against the same counter reported in S3, which keeps counting through the bottom border, so a line number beyond the last displayed row still triggers.

### Register 24 (0x18) - Palette Select

![Register 24 Palette Select bit layout: bits 7 to 6 reserved, bits 5 to 4 sprite palette select 0 to 3, bits 3 to 2 tile layer 2 palette select 0 to 3, bits 1 to 0 tile layer 1 palette select 0 to 3](images/pico9918-bits-r24-palette-select.svg)

| Bits | Description |
|------|-------------|
| 7-6 | Reserved (0) |
| 5-4 | Sprite palette select (0-3) |
| 3-2 | Tile layer 2 palette select (0-3) |
| 1-0 | Tile layer 1 palette select (0-3) |

Selects which of the four 16-color palettes is used for each rendering layer. In ECM0 the selected value is shifted left by 4 and OR'd with the 4-bit color index to form the final 6-bit palette address.

> This register only has its full effect in ECM0. In ECM1 just the high bit of the layer's select survives, and in ECM2 and ECM3 it is ignored entirely, because the attribute byte supplies those address bits instead. See [Palette address composition](#palette-address-composition).

### Register 25 (0x19) - Tile 2 Horizontal Scroll

![Register 25 Tile 2 Horizontal Scroll bit layout: bits 7 to 3 horizontal tile offset of 0 to 31 tiles, bits 2 to 0 horizontal pixel offset of 0 to 7 pixels](images/pico9918-bits-r25-tile-2-horizontal-scroll.svg)

| Bits | Description |
|------|-------------|
| 7-3 | Horizontal tile offset (0-31 tiles) |
| 2-0 | Horizontal pixel offset (0-7 pixels) |

Horizontal scroll position for tile layer 2, as a single 0-255 pixel value split across the two fields. The value moves the *window* to the right over the name table, so the picture on screen moves **left** as the register increases. See [Scrolling](#scrolling).

### Register 26 (0x1A) - Tile 2 Vertical Scroll

| Bits | Description |
|------|-------------|
| 7-0 | Vertical scroll offset (0-255 pixels) |

Vertical scroll position for tile layer 2, in pixels. The value is added to the display row, so the picture moves **up** as the register increases. Crossing the bottom of the display wraps back to the top and can swap to the second vertical page (R29 bit 4). See [Scrolling](#scrolling).

### Register 27 (0x1B) - Tile 1 Horizontal Scroll

![Register 27 Tile 1 Horizontal Scroll bit layout: bits 7 to 3 horizontal tile offset of 0 to 31 tiles, bits 2 to 0 horizontal pixel offset of 0 to 7 pixels.](images/pico9918-bits-r27-tile-1-horizontal-scroll.svg)

| Bits | Description |
|------|-------------|
| 7-3 | Horizontal tile offset (0-31 tiles) |
| 2-0 | Horizontal pixel offset (0-7 pixels) |

Horizontal scroll position for tile layer 1. Same format and direction as R25.

### Register 28 (0x1C) - Tile 1 Vertical Scroll

| Bits | Description |
|------|-------------|
| 7-0 | Vertical scroll offset (0-255 pixels) |

Vertical scroll position for tile layer 1. Same behaviour as R26, with the page swap controlled by R29 bit 0.

### Register 29 (0x1D) - Page Size and Pattern Offset Control

![Register 29 Page Size and Pattern Offset Control bit layout: bits 7 and 6 SPGS sprite pattern generator offset size, bit 5 HPSIZE2 tile 2 horizontal page size, bit 4 VPSIZE2 tile 2 vertical page size, bits 3 and 2 TPGS tile pattern generator offset size, bit 1 HPSIZE1 tile 1 horizontal page size, bit 0 VPSIZE1 tile 1 vertical page size.](images/pico9918-bits-r29-page-size-pattern-offset.svg)

| Bit | Name | Description |
|-----|------|-------------|
| 7-6 | SPGS | Sprite pattern generator offset size (11=256, 10=512, 01=1K, 00=2K bytes) |
| 5 | HPSIZE2 | Tile 2 horizontal page size (0 = 1 page, 1 = 2 pages / 64 tiles wide) |
| 4 | VPSIZE2 | Tile 2 vertical page size (0 = 1 page, 1 = 2 pages / Y page swap) |
| 3-2 | TPGS | Tile pattern generator offset size (11=256, 10=512, 01=1K, 00=2K bytes) |
| 1 | HPSIZE1 | Tile 1 horizontal page size (0 = 1 page, 1 = 2 pages / 64 tiles wide) |
| 0 | VPSIZE1 | Tile 1 vertical page size (0 = 1 page, 1 = 2 pages / Y page swap) |

One register with two unrelated jobs. Bits 5-4 and 1-0 size the scrollable area of each tile layer; bits 7-6 and 3-2 set how far apart the ECM bitplanes sit in the sprite and tile pattern tables. Neither pair has anything to do with the other.

#### Page size - HPSIZE and VPSIZE

A page is one 1KB name table: 32 columns by 32 rows, of which 24 - or 30 in row 30 mode - are displayed. Each layer has its own pair of bits, so the two tile layers can be different sizes.

![The four page size combinations. HPSIZE 0 with VPSIZE 0 is a single 1KB page giving a 256 by 192 virtual screen that wraps in both directions; HPSIZE 1 adds a second page to the right for 512 by 192 in 2KB; VPSIZE 1 adds a second page below for 256 by 384 in 2KB; both set gives a 2 by 2 arrangement of 512 by 384 in 4KB, with the pages at base, base XOR 0x400, base XOR 0x800 and base XOR 0xC00. In each case the display window covers 32 by 24 tiles of the starting page](images/pico9918-page-size.svg)

| HPSIZE | VPSIZE | Virtual screen | Name table |
|---|---|---|---|
| 0 | 0 | 256 x 192, wrapping both ways | 1 KB |
| 1 | 0 | 512 x 192 | 2 KB |
| 0 | 1 | 256 x 384 | 2 KB |
| 1 | 1 | 512 x 384 | 4 KB |

A bit left clear does not shrink anything: it makes that axis wrap inside the one page, which is what turns a single-page layer into an endless cylinder. Setting the bit spends a second page instead of wrapping.

The extra pages are not appended to the name table - the page bits are two bits *of* the name table address, and they come from R02 (or R10) itself. R02 bits 1-0 pick the page the window starts in, and crossing an edge toggles the matching bit, so the four pages sit at `base`, `base ^ 0x400`, `base ^ 0x800` and `base ^ 0xC00`. Because the bits are XORed in rather than added, a 2 x 2 arrangement must be 4KB aligned and a two-page one 2KB aligned.

The scroll registers only reach across one page, so a full trip around a 512 or 384 pixel virtual screen means running a scroll register through its range and then flipping the page bit in R02 - see [Scrolling](#scrolling) for the mechanics and [Pages](#pages) for the address fields.

#### Pattern generator offset - TPGS and SPGS

In ECM1-3 a pattern is built from several bitplanes, and every plane holds a full copy of the pattern table layout. These bits set the distance between those copies:

```
ecmOffset = 0x800 >> TPGS    ; tiles
ecmOffset = 0x800 >> SPGS    ; sprites
```

![ECM bitplane spacing to scale, three planes for ECM3. TPGS 00 spaces the planes 2048 bytes apart for 256 patterns per plane and 6KB in total; 01 is 1024 bytes apart for 128 patterns and 3KB; 10 is 512 bytes for 64 patterns and 1.5KB; 11 is 256 bytes for 32 patterns and 768 bytes. The offset is both the distance between planes and the ceiling on how many patterns each plane can hold](images/pico9918-ecm-plane-spacing.svg)

| Value | Offset | Patterns per plane | ECM2, 2 planes | ECM3, 3 planes |
|---|---|---|---|---|
| 00 | 2048 B (`0x800`) | 256 | 4 KB | 6 KB |
| 01 | 1024 B (`0x400`) | 128 | 2 KB | 3 KB |
| 10 | 512 B (`0x200`) | 64 | 1 KB | 1.5 KB |
| 11 | 256 B (`0x100`) | 32 | 512 B | 768 B |

The offset does two things at once. It is the gap between planes, so it is also the ceiling on how many patterns a plane can hold: at 256 bytes apart, pattern 32 of plane 0 would land on pattern 0 of plane 1, leaving only 32 patterns addressable. The default 2KB keeps all 256 patterns but costs 6KB of the low 16KB at ECM3, and tightening the spacing trades patterns for space.

It only bites at ECM2 and ECM3, since ECM0 and ECM1 use a single plane. Tiles and sprites are set separately, the offset applies to the pattern table only, and every plane must still fall inside the low 16KB. The plane layout itself is shown under [ECM Pattern Table Layout](#ecm-pattern-table-layout).

### Register 30 (0x1E) - Maximum Scanline Sprites

Maximum number of sprites rendered per scanline. The power-on value comes from the [[Configurator]]'s sprites-per-scanline option (4, 8, 16 or 32), which defaults to **4**. This register controls what is *displayed*; what gets *reported* in S0 is selected separately by R50 bit 3.

> [!NOTE]
> Completing the unlock sequence overwrites R30 with 31, so set it **after** unlocking, not before. Writing 0 also sets it to 31 - where an F18A restores the value selected by its jumper.

On an F18A, 31 is an explicit "no limit" sentinel and all 32 sprites draw. The PICO9918 has no sentinel: at R30 = 31 the 32nd sprite is dropped. Values of 1 to 4 also do not reduce the count below 4.

### Register 31 (0x1F) - Bitmap Layer Control

![Register 31 Bitmap Layer Control bit layout: bit 7 BML_EN bitmap layer enable, bit 6 BML_PRI bitmap layer priority, bit 5 BML_TRANS transparency enable, bit 4 BML_FAT pixel format two bits per pixel or four bits per pixel fat pixels, bits 3 to 0 BML_PAL bitmap layer palette select.](images/pico9918-bits-r31-bitmap-layer-control.svg)

| Bit | Name | Description |
|-----|------|-------------|
| 7 | BML_EN | Bitmap layer enable (0 = disabled, 1 = enabled) |
| 6 | BML_PRI | Bitmap layer priority (0 = below tile layer 1, 1 = above tile layer 1) |
| 5 | BML_TRANS | Transparency enable (0 = opaque, 1 = palette index 0 is transparent) |
| 4 | BML_FAT | Pixel format (0 = 2bpp 1x1 pixels, 1 = 4bpp 2x1 fat pixels) |
| 3-0 | BML_PAL | Bitmap layer palette select |

One byte of bitmap data always covers four *screen* pixels: four 2-bit pixels with BML_FAT clear, or two 4-bit pixels at double width with it set. BML_PAL supplies the bits above the pixel value in the palette address either way, and BML_PRI decides where the finished pixels land in the frame. The layer as a whole is described under [Bitmap Layer](#bitmap-layer), and the two formats under [Pixel Formats](#pixel-formats).

### Register 32 (0x20) - Bitmap Layer Base Address (MSB)

The bitmap layer's base address in 64-byte units: `base = R32 << 6`, so the picture can start anywhere in base VRAM on a 64-byte boundary.

### Register 33 (0x21) - Bitmap Layer X Position

Screen column where the bitmap layer starts (0-255). It places the layer, it does not offset the data: bitmap column 0 is the first pixel drawn whatever R33 holds, and the row address never depends on it.

What becomes of the part that runs past the right edge of the screen differs between the two chips. See [Position and Cropping](#position-and-cropping).

### Register 34 (0x22) - Bitmap Layer Top Row

First scanline where the bitmap layer is rendered. Scanlines above this value show no bitmap content.

### Register 35 (0x23) - Bitmap Layer Width

Width of the bitmap layer in **pixels**, where 0 means 256.

Because a byte always covers four screen pixels, the VRAM stride from one row to the next is `(R35 + 3) >> 2` bytes, rounded up so that every row starts on a byte boundary. R35 = 4 gives a 1 byte stride, R35 = 100 gives 25 bytes, R35 = 0 gives 64 bytes.

### Register 36 (0x24) - Bitmap Layer Height

Height of the bitmap layer in rows. It occupies scanlines R34 to `R34 + R36 - 1`; the row address is `(R32 << 6) + row * stride`.

Unlike R35, **0 here means no rows at all**, not 256. A layer left at the power-on height never appears however the other five registers are set.

### Register 47 (0x2F) - Palette Data Port Control

![Register 47 Palette Data Port Control bit layout: bit 7 DPM data port mode selecting VRAM or palette, bit 6 AI auto-increment palette index after write, bits 5 to 0 PAL_IDX palette entry index 0 to 63.](images/pico9918-bits-r47-palette-data-port-control.svg)

| Bit | Name | Description |
|-----|------|-------------|
| 7 | DPM | Data port mode (0 = VRAM, 1 = palette) |
| 6 | AI | Auto-increment palette index after write |
| 5-0 | PAL_IDX | Palette entry index (0-63) |

When bit 7 is set, subsequent writes to the data port are directed to palette RAM instead of VRAM. Each palette entry requires two data port writes, high byte first. See [Palette RAM](#palette-ram) for the color format.

When auto-increment (bit 6) is set, the palette index in bits 5-0 advances after each complete 2-byte entry write, allowing sequential palette fills without re-writing R47. Writing past index 63 also clears DPM, so a runaway fill cannot get stuck writing the palette.

When auto-increment is not set, DPM (bit 7) is automatically cleared after each complete 2-byte entry write, returning the data port to VRAM mode.

Reading the status port also clears DPM, whichever status register is selected, and discards a half-written palette entry. See [Side effects of a status read](#side-effects-of-a-status-read).

### Register 48 (0x30) - VRAM Address Increment

Signed 8-bit value added to the VRAM address pointer after each read or write. Default is 1. This allows reverse scanning (negative values), skip patterns, or holding the address steady (0).

### Register 49 (0x31) - Enhanced Features 1

![Register 49 Enhanced Features 1 bit layout: bit 7 T2_EN tile layer 2 enable, bit 6 ROW30 row 30 mode, bits 5 and 4 ECMT tile 1 enhanced colour mode level, bit 3 Y_REAL sprite Y coordinate mode, bit 2 reserved, bits 1 and 0 ECMS sprite enhanced colour mode level.](images/pico9918-bits-r49-enhanced-features-1.svg)

| Bit | Name | Description |
|-----|------|-------------|
| 7 | T2_EN | Tile layer 2 enable |
| 6 | ROW30 | Row 30 mode (0 = 24 rows, 1 = 30 rows) |
| 5-4 | ECMT | Tile ECM level, shared by both tile layers (0 = none, 1 = 1-bit, 2 = 2-bit, 3 = 3-bit) - see [Enhanced Color Modes](#enhanced-color-modes-ecm) |
| 3 | Y_REAL | Sprite Y coordinate mode (0 = normal with -1 offset, 1 = real coordinates) |
| 2 | - | Reserved (0) |
| 1-0 | ECMS | Sprite ECM level (0 = none, 1 = 1-bit, 2 = 2-bit, 3 = 3-bit) - see [Enhanced Color Modes](#enhanced-color-modes-ecm) |

### Register 50 (0x32) - Enhanced Features 2

![Register 50 Enhanced Features 2 bit layout: bit 7 VR_RST reset and re-lock, bit 6 GPU_HTRIG trigger GPU on each horizontal sync, bit 5 GPU_VTRIG trigger GPU on each vertical sync, bit 4 TL1_OFF tile layer 1 disable, bit 3 RPT_MAX status register 0 sprite reporting mode, bit 2 SCANLINES CRT scanline effect, bit 1 POS_ATTR position-based tile attributes, bit 0 T2_PRI tile layer 2 priority.](images/pico9918-bits-r50-enhanced-features-2.svg)

| Bit | Name | Description |
|-----|------|-------------|
| 7 | VR_RST | Reset: re-locks F18A, restores register defaults (palette preserved) |
| 6 | GPU_HTRIG | Trigger GPU execution on each horizontal sync (scanline) |
| 5 | GPU_VTRIG | Trigger GPU execution on each vertical sync (frame) |
| 4 | TL1_OFF | Tile layer 1 disable (0 = enabled, 1 = disabled) |
| 3 | RPT_MAX | S0 sprite reporting (0 = report the 5th sprite on the line, 1 = report only when R30 is exceeded) |
| 2 | SCANLINES | CRT scanline effect (0 = off, 1 = simulated scanlines) |
| 1 | POS_ATTR | Position-based tile attributes (0 = per name, 1 = per position) |
| 0 | T2_PRI | Tile layer 2 priority (0 = always on top, 1 = vs sprite priority) |

**Sprite reporting (bit 3)** does not change how many sprites are displayed - that is always R30. It only selects what S0 reports once more than four sprites land on a scanline. With bit 3 clear (the default) the fifth sprite is reported, as a TMS9918A would, even though more than four are still drawn. With bit 3 set, S0 only flags a sprite once the R30 limit is passed.

**Scanline effect (bit 2)** mirrors the [[Configurator]]'s CRT scanlines setting. The video output currently follows the configuration option rather than a host write to this bit.

**Reset behavior:** Writing any value with bit 7 set re-locks the VDP and resets all registers to power-on defaults. VRAM and the palette are untouched. If bit 6 is also set (writing `0xC0`), palette 0 (entries 0-15) is additionally restored from the configured startup palette; palettes 1-3 are left as they are **(PICO9918)**.

### Register 51 (0x33) - Maximum Sprites Per Frame

Total number of sprites to process (0-32). Default is 32. Values above 32 are clamped.

### Register 54 (0x36) - GPU Program Counter (MSB)

High byte of the GPU program start address. Default is `0x40` (pointing to GRAM1 at `0x4000`).

### Register 55 (0x37) - GPU Program Counter (LSB)

Low byte of the GPU program start address. **Writing this register triggers GPU execution** at the address formed by `(R54 << 8) | R55`.

### Register 56 (0x38) - GPU Control / Status

![Register 56 GPU Control and Status bit layout: bits 7 to 1 reserved, bit 0 GPU trigger, where 0 loads the program counter from registers 54 and 55 without running and 1 triggers execution; the same bit reads back as the GPU run state.](images/pico9918-bits-r56-gpu-control-status.svg)

| Bit | Description |
|-----|-------------|
| 0 | 0 = load the PC from R54/R55 without running, 1 = trigger execution |

The register also carries the GPU's run state: it reads as 1 while the GPU is running and 0 when it stops. A GPU program sees that by reading its own memory-mapped copy at `0x6038`, and can stop itself by clearing bit 0 there. From the host side, use S2 bit 7, or set a read address of `0x3800` and read R56 back through [S15](#status-register-15---register-value).

### Register 57 (0x39) - F18A Unlock

Write `0x1C` twice consecutively to unlock F18A enhanced features. Any other register write between the two writes cancels the sequence. Once unlocked, writing `0x1C` again has no effect, but any other value re-locks immediately. See [Unlock Sequence](#unlock-sequence).

**(PICO9918)** With [F18A mode](PICO9918-Programmers-Reference#f18a-mode-pico9918) set to Block, only `0x99` followed by `0x1C` unlocks.

### Register 58 (0x3A) - Configuration Option Index (PICO9918)

Selects which configuration option to read/write via R59. Writing this register also updates status register 12 with the current value of the selected option.

### Register 59 (0x3B) - Configuration Option Value (PICO9918)

Writes the specified value to the configuration option selected by R58. Only writable for option indices >= 8 (read-only hardware info options cannot be changed). The written value is also mirrored in status register 12.

### Register 63 (0x3F) - Flash Operation Control (PICO9918)

![Register 63 flash operation control bit layout: bit 7 direction where 0 is read and 1 is write, bit 6 target where 0 is program data storage and 1 is firmware, bits 5 to 0 the VRAM page holding the block.](images/pico9918-bits-r63-firmware-update-control.svg)

| Bit | Description |
|-----|-------------|
| 7 | Direction (0 = read, 1 = write) |
| 6 | Target (0 = program data storage, 1 = firmware) |
| 5-0 | VRAM page holding the block, on 256-byte boundaries |

Writing this register is itself the trigger - there is no separate execute bit. Bit 6 selects which of two facilities you are driving: the [[Configurator]]'s firmware update path, or the 1024-block program data store (see [[PICO9918 Programmers Reference]]). The staged firmware block is a 292-byte structure - a 32-byte header, a 256-byte payload and an end marker - not a 512-byte UF2 frame.

It will not execute while the GPU is running; that sets error code 5 (Busy) in S2.

## Reading Status Registers

The TMS9918A has a single status port. On a standard TMS9918A, reading this port always returns status register 0 (S0). The F18A extends this to 16 status registers (S0-S15), selected via R15.

### How It Works

1. **S0 (default):** When R15 bits 3-0 are `0` (the power-on default), reading the status port returns S0: the standard TMS9918A status with interrupt, 5th-sprite, and collision flags. **Reading S0 clears the interrupt flag and the collision / 5th-sprite bits.**

2. **S1-S15:** To read an extended status register, first write the desired register number (1-15) to R15 bits 3-0. Then read the status port. It returns the selected status register. Only S1 has a flag side effect: **reading S1 clears the HF flag** and releases the horizontal interrupt. S2-S15 clear nothing.

### Side effects of a status read

Two side effects apply to *every* status read, whichever register is selected:

* **The data port palette mode is cleared** (R47 bit 7), returning the data port to VRAM.
* **The address / register write flip-flop is reset**, so a half-completed two-byte write to the address port is discarded.

The second one is worth designing around: if an interrupt handler reads the status port between the two bytes of a register or address write in your main code, the write is lost. Either disable interrupts around two-byte writes, or do them from one place only.

### Example: Reading Status Register 1 (F18A Detection)

```
; Requires F18A to be unlocked first (R15 is an extended register)

; Step 1: Select status register 1
write 0x01 to register 15     ; R15 bits 3-0 = 1 (select S1)

; Step 2: Read the status port
value = read status port       ; returns S1, not S0

; Step 3: Check the result - mask off the live status bits 1-0 first
if ((value & 0xF8) == 0xE8):
    ; PICO9918 detected
else if ((value & 0xE0) == 0xE0):
    ; Real F18A detected

; Step 4: Restore S0 selection (important!)
write 0x00 to register 15     ; R15 bits 3-0 = 0 (back to S0)
```

> **Important:** After reading an extended status register, you should restore R15 to `0x00` so that subsequent status port reads return S0 again. If you leave R15 pointing at a non-zero register, the host system's interrupt handler will read the wrong status register and interrupts will not be acknowledged, so the handler is re-entered as soon as it returns. Keep the window as short as you can, and where it cannot be short, clear R01 bit 5 for the duration: a machine that wires the VDP interrupt to `/NMI`, as the ColecoVision and SG-1000 do, cannot mask it on the host side at all.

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

| Reg | Contents | Flags cleared on read |
|-----|----------|----------------------|
| S0 | [Standard TMS9918A status](#status-register-0---standard-status) | INT, 5S, C |
| S1 | [Identification, blanking, horizontal interrupt flag](#status-register-1---f18a-identification) | HF |
| S2 | [GPU / firmware operation status](#status-register-2---gpu--flash-status) | - |
| S3 | [Current scanline](#status-register-3---current-scanline) | - |
| S4-S5 | [*unused* - always read 0](#status-registers-4-5---unused) | - |
| S6-S7 | [Microsecond counter](#status-registers-6-7---microsecond-counter) | - |
| S8-S9 | [Millisecond counter](#status-registers-8-9---millisecond-counter) | - |
| S10-S11 | [Second counter](#status-registers-10-11---second-counter) | - |
| S12 | [Configuration option value](#status-register-12---configuration-mirror-pico9918) **(PICO9918)** | - |
| S13 | [Temperature](#status-register-13---temperature-pico9918) **(PICO9918)** | - |
| S14 | [Version](#status-register-14---version) | - |
| S15 | [Register value](#status-register-15---register-value) | - |

Every status read also clears the data port palette mode and resets the write flip-flop, regardless of which register is selected. See [Side effects of a status read](#side-effects-of-a-status-read).

### Status Register 0 - Standard Status

![Status register 0 bit layout: bit 7 interrupt flag set on vertical blank, bit 6 fifth sprite on scanline detected, bit 5 sprite collision detected, bits 4 to 0 the fifth sprite number, meaningful only while bit 6 is set](images/pico9918-bits-s00-standard-status.svg)

| Bit | Name | Description |
|-----|------|-------------|
| 7 | INT | Interrupt flag (set on VBlank, cleared on read) |
| 6 | 5S | 5th sprite on scanline detected |
| 5 | C | Sprite collision detected |
| 4-0 | NUM | 5th sprite number - only meaningful while bit 6 is set |

Reading S0 (when R15 bits 3-0 = 0) clears the interrupt flag, the 5th sprite flag and the collision flag, and resets the data port palette mode.

**NUM is only a sprite number while 5S is set.** Setting 5S freezes the field on the fifth sprite until the read that clears the flag. With 5S clear the field is not a defined value at all: it exposes the sprite engine's own scan counter, so what it holds depends on where in the frame the read lands and on which chip is answering - real VDPs, an F18A and the various emulations all differ here, and none of them promise anything. Do not read NUM without 5S. On a PICO9918 it reads 0 whenever the sprite scan is not running, which is most of the frame.

### Status Register 1 - F18A Identification

See [Reading Status Registers](#reading-status-registers) for how to select and read this register.

![Status register 1 bit layout: bits 7 to 5 device identification, bit 4 reserved, bit 3 emulation marker, bit 2 reserved, bit 1 horizontal or vertical blanking active, bit 0 horizontal interrupt flag](images/pico9918-bits-s01-f18a-identification.svg)

| Bit | Name | Description |
|-----|------|-------------|
| 7-5 | ID | Device identification (111 = F18A/PICO9918) |
| 4 | - | Reserved (0) |
| 3 | ID3 | Emulation marker (1 = not real F18A hardware) **(PICO9918)** |
| 2 | - | Reserved (0) |
| 1 | BLANK | Horizontal or vertical blanking active |
| 0 | HF | Horizontal interrupt flag (set when scanline matches R19), cleared by this read |

| Value | Meaning |
|-------|---------|
| `0xE0` | Real F18A hardware |
| `0xE8` | F18A-compatible emulation (PICO9918) |

> **Mask bits 1-0 before comparing.** BLANK and HF are live status, not part of the identifier. BLANK is set for the whole of vertical blanking, which is exactly when detection code usually runs, so an unmasked read very often returns `0xEA` rather than `0xE8`. Test `(S1 & 0xF8) == 0xE8` for a PICO9918, or `(S1 & 0xF0) == 0xE0` for any F18A-compatible device.

### Status Register 2 - GPU / Flash Status

![Status register 2 bit layout during GPU operation: bit 7 indicates a GPU or flash operation is running, bits 6 to 0 hold seven bits of user programmable data written by a GPU program](images/pico9918-bits-s02-gpu-status.svg)

| Bit | Description |
|-----|-------------|
| 7 | GPU or flash operation running |
| 6-0 | GPU: 7 bits of user-programmable data |

A GPU program reports progress to the host by writing bits 6-0. The status registers are memory-mapped for the GPU at `0xB000`-`0xB00F`, so S2 is the byte at `0xB002`. Preserve bit 7 when writing it, since that is the run flag the host polls:

> [!WARNING]
> **Address `0xB000` is not interchangeable between the two devices.** An F18A decodes the whole `0xB000` page on its top nibble alone and treats any write there as "set the 7 user status bits in S2". The PICO9918 maps the sixteen status registers individually, so `0xB000` is S0 - and a write there clobbers the interrupt, collision and 5th-sprite flags the host is polling. Port F18A GPU code to the exact address `0xB002`, and read-modify-write it as shown rather than storing a whole byte.

```
       MOVB @>B002,R1        ; current S2
       ANDI R1,>8000         ; keep the running flag
       ORI  R1,>1200         ; add 7 bits of user status (>12)
       MOVB R1,@>B002
```

**During firmware operations (PICO9918):**

![Status register 2 bit layout during firmware operations: bit 7 operation running, bits 6 and 5 unused, bits 4 to 2 error code, bits 1 and 0 operation status](images/pico9918-bits-s02-flash-status.svg)

| Bit | Description |
|-----|-------------|
| 7 | Operation running |
| 6-5 | Unused - always reads 0 |
| 4-2 | Error code: 0=OK, 1=Header, 2=Sequence, 3=Size, 4=Verify, 5=Busy, 6=Full |
| 1-0 | Status: 0=Idle, 1=Validating, 2=Erasing, 3=Writing |

### Status Register 3 - Current Scanline

Current scanline, counting from 0 at the first active display line. It keeps counting through the bottom border. On the PICO9918 it is then **parked at 255** for the whole of vertical blanking and the top border, rather than continuing to count and wrap. It does not return to 0 until the next active line.

The same value is available to the GPU at `0x7000`, and it is what R19 compares against.

### Status Registers 4-5 - Unused

Always read 0. An F18A carries the nanosecond end of its counter chain here, in 10ns steps from 0 to 990. The PICO9918's counters have microsecond resolution, so there is no sub-microsecond pair to report. Code timing short intervals should work from the microsecond pair below and treat sub-microsecond resolution as unavailable, rather than reading these two as a real elapsed time of zero.

### Status Registers 6-7 - Microsecond Counter

Microsecond remainder of the elapsed time, 0-999. S6 is the low byte, S7 the high byte.

### Status Registers 8-9 - Millisecond Counter

Millisecond remainder of the elapsed time, 0-999. S8 is the low byte, S9 the high byte.

### Status Registers 10-11 - Second Counter

Elapsed whole seconds, 0-65535. S10 is the low byte, S11 the high byte.

**Using the counters:** the counter registers are recalculated at the moment R15 is written with one of them selected, so reading one is always select-then-read. R15 bits 6-4 control the timer at the same time:

| Bit | Name | Effect when set |
|-----|------|-----------------|
| 6 | CNT_RST | Restart the elapsed time from zero |
| 5 | CNT_SNAP | Capture the current time without stopping the timer |
| 4 | CNT_START | Start the timer (F18A). See the caution below |

> [!CAUTION]
> **The start/stop control does not behave as documented on either device, and the two differ.**
> On an F18A the counter is frozen until CNT_START is set, and it resets to stopped - so a bare `0x40` (CNT_RST alone) never starts counting and every reading comes back zero. The natural fix, `0x50` (CNT_RST + CNT_START), is the write the PICO9918 mishandles: it resets the origin and then immediately discards it, and clearing bit 4 does not stop the timer either. Until this is resolved, treat the elapsed time as usable only on the PICO9918, and only via CNT_RST followed by CNT_SNAP as shown below.

```
; Reset the elapsed time (PICO9918)
write 0x40 to register 15      ; CNT_RST

; ... work to be measured ...

; Snapshot and read the elapsed milliseconds
write 0x28 to register 15      ; CNT_SNAP + select S8
ms_lo = read status port
write 0x29 to register 15      ; CNT_SNAP + select S9
ms_hi = read status port
write 0x00 to register 15      ; restore S0 selection
```

Each R15 write takes its own sample of the elapsed time, so the two halves of a 16-bit pair come from moments a few microseconds apart and can straddle a carry. For millisecond timing that is harmless; if you need an exact pair, read it twice and retry when the low byte has wrapped.

### Status Register 12 - Configuration Mirror (PICO9918)

Mirrors the current configuration option value. Updated when R58 (option index) or R59 (option value) is written.

### Status Register 13 - Temperature (PICO9918)

Contains the RP2040/RP2350 core temperature encoded as `(tempC * 4 + 0.5)` as a uint8_t. Updated every 64 frames. To decode: `tempC = value / 4.0`.

### Status Register 14 - Version

Returns `0x1A`: the F18A feature level the PICO9918 implements, expressed as major/minor nibbles (version 1.A). A real F18A returns its own firmware version here instead, so treat this as a version number to compare against, not a constant to match: the final F18A release, v1.9, returns `0x19`.

### Status Register 15 - Register Value

Returns the VDP register named by the most recent *read* address setup: write a read address whose high byte is the register number (`0x00`-`0x3F`), select S15, then read the status port. This is the host's only way to read a VDP register back. The value is captured when the address is set, so a later write to that register is not seen until the address is set again. The stored byte is returned as it is; see [Differences from the F18A](#differences-from-the-f18a).

## Enhanced Color Modes (ECM)

**The ECM level is the number of bits per pixel.** Each of those bits comes from a separate bitplane in the pattern table, and together they select a colour from a group of palette entries. Everything else in this section follows from that one sentence:

* colours per tile or sprite = 2 to the power of the ECM level
* pattern planes needed = the ECM level
* the plane bits become the *low* bits of the palette address; the tile's attribute byte (or a sprite's colour nibble) supplies the bits above them

ECM levels are set independently for tiles (R49 bits 5-4) and sprites (R49 bits 1-0). Both tile layers share the tile ECM setting.

### ECM Levels

| R49 ECM | Bits per pixel | Pattern planes | Colours | Colour comes from |
|---------|---------------|----------------|---------|-------------------|
| 0 | - | 1 | 2 | Colour table byte: a foreground / background pair |
| 1 | 1 | 1 | 2 | Attribute palette select + 1 pattern bit |
| 2 | 2 | 2 | 4 | Attribute palette select + 2 pattern bits |
| 3 | 3 | 3 | 8 | Attribute palette select + 3 pattern bits |

ECM1 is worth a second look: it is still a two-colour tile, but unlike ECM0 those two colours can be any even-aligned pair in the palette (entries 2n and 2n+1), chosen per tile, and the tile gains the flip, priority and transparency attributes. There is no fourth plane and no 16-colour tile mode.

### ECM Pattern Table Layout

Every plane holds a full copy of the pattern table layout, so pattern *N* sits at the same offset in each one and the planes are a fixed distance apart:

![Three pattern planes, 2048 bytes apart, supply bit 0, bit 1 and bit 2 of every pixel in a row, and the stacked bits give each pixel a value from 0 to 7](images/pico9918-ecm-bitplanes.svg)

`ecmOffset = 0x800 >> control bits`, taken from R29 bits 3-2 (TPGS) for tiles and R29 bits 7-6 (SPGS) for sprites:

| TPGS/SPGS Value | Offset Between Planes | Plane addresses |
|-----------------|----------------------|-----------------|
| 00 | 2048 bytes (`0x800`) | base, +`0x800`, +`0x1000` |
| 01 | 1024 bytes (`0x400`) | base, +`0x400`, +`0x800` |
| 10 | 512 bytes (`0x200`) | base, +`0x200`, +`0x400` |
| 11 | 256 bytes (`0x100`) | base, +`0x100`, +`0x200` |

**Pixel value 0 in ECM1-3.** For sprites it is always transparent, whatever colour is stored at that palette entry. For tiles it is transparent only when the attribute byte's TRANS bit is set; otherwise the first colour of the group is drawn normally, and the tile is fully opaque.

### Palette address composition

The final 6-bit palette address is assembled differently at each ECM level. This is the part that catches people out: R24's palette select is progressively squeezed out as the ECM level rises, because the pattern bits take the low end and the attribute byte takes the middle.

![The 6-bit palette address at each ECM level: pattern plane bits fill the low end and grow from none in ECM0 to three in ECM3, while R24's palette select is squeezed out of the top and is gone entirely by ECM2](images/pico9918-ecm-palette-address.svg)

| Field | Tiles | Sprites |
|-------|-------|---------|
| R24 select | bits 1-0 (T1) or 3-2 (T2) | bits 5-4 |
| col | colour table byte, low nibble for background / high nibble for foreground | sprite attribute byte 3, bits 3-0 |
| PS | attribute byte bits 3-0 | sprite attribute byte 3, bits 3-0 |
| pixel | pattern plane bits | pattern plane bits |

What this means in practice:

* **ECM0** - R24 chooses one of four 16-colour palettes for the whole layer.
* **ECM1** - only the high bit of R24's select survives, so it chooses a 32-entry half of palette RAM. The attribute byte then picks any of the 16 pairs inside that half.
* **ECM2** - R24 is ignored. The attribute byte picks one of 16 four-colour groups spanning all 64 entries.
* **ECM3** - R24 is ignored and PS bit 0 is ignored too. The attribute byte picks one of 8 eight-colour groups.

### Attribute table addressing

In ECM1-3 the tile colour table becomes an attribute table, one byte per tile, holding the flags and palette select described under [Tile Attribute Byte](#tile-attribute-byte-ecm1-3). It is based at `R03 << 6` for tile layer 1 and `R11 << 6` for tile layer 2, using all eight bits of the register, and it is indexed one of two ways:

| R50 bit 1 | Indexed by | Size |
|-----------|-----------|------|
| 0 (default) | The tile's **pattern index**, exactly like the ECM0 colour table | 256 bytes |
| 1 (POS_ATTR) | The tile's **screen position**, laid out like the name table: `row * 32 + column`, plus the same page bits | As large as the name table |

Name-based attributes mean every instance of a tile shares one attribute byte, so a tile is a fixed little sprite. Position-based attributes let the same pattern appear in different colours across the screen, at the cost of a second name-table-sized table.

## Tile Layers

The F18A supports two independent tile layers when unlocked.

### Tile Layer 1 (T1)

The standard tile layer, using the normal name table (R02) and pattern table (R04). Enhanced features:

* **Scrolling:** R27 horizontal, R28 vertical, page sizes in R29 bits 1-0 - see [Scrolling](#scrolling)
* **ECM:** R49 bits 5-4, shared with tile layer 2
* **Row 30 mode:** R49 bit 6 extends display to 30 rows (240 pixels)
* **Doubled rows:** R00 bit 3, see [Double-Row Mode](#double-row-mode) **(PICO9918)**
* **Disable:** R50 bit 4

### Tile Layer 2 (T2)

An independent second tile layer, enabled by R49 bit 7:

* **Name table:** R10 (same format as R02)
* **Color table:** R11 (same format as R03)
* **Scrolling:** R25 horizontal, R26 vertical, page sizes in R29 bits 5-4 - see [Scrolling](#scrolling)
* **Priority:** R50 bit 0 (0 = T2 always on top of sprites, 1 = T2 respects sprite priority)
* **Position-based attributes:** R50 bit 1
* **Shares the same pattern generator table as T1**
* **Shares the T1 ECM level** (R49 bits 5-4), but has its own palette select in R24 bits 3-2

## Scrolling

Each tile layer has its own pair of scroll registers and its own pair of page size bits, so the two layers scroll independently at different rates - the usual way to get a parallax effect. Sprites and the bitmap layer are positioned by their own registers and are not affected by tile scrolling.

| Layer | Horizontal | Vertical | Page sizes |
|---|---|---|---|
| Tile layer 1 | R27 | R28 | R29 bit 1 (H), R29 bit 0 (V) |
| Tile layer 2 | R25 | R26 | R29 bit 5 (H), R29 bit 4 (V) |

### Direction

The scroll registers move the **window** over the name table, not the picture over the screen, so the picture appears to move the opposite way:

| Register value | Window moves | Picture on screen moves |
|---|---|---|
| Horizontal, increasing | right | **left** |
| Vertical, increasing | down | **up** |

To make a scene appear to travel right or down, count the register down rather than up. Both registers are 8-bit and unsigned; there is no sign bit and no negative scroll.

### Horizontal scroll

The horizontal register is a single 0-255 pixel offset, but it is split into two fields because the hardware uses them separately:

![Horizontal scroll register bit layout: bits 7 to 3 the tile offset selecting the name table column shown at the left edge, bits 2 to 0 the pixel offset within that first tile](images/pico9918-bits-hscroll-register.svg)

| Bits | Field | Effect |
|------|-------|--------|
| 7-3 | Tile offset (0-31) | The name table column that appears at the left edge |
| 2-0 | Pixel offset (0-7) | How much of that first tile is cut off on the left |

The pixel offset is what makes the scroll smooth: with a non-zero value the leftmost tile is drawn partially clipped and the layer needs a 33rd tile at the right-hand edge, which the hardware fetches automatically. Nothing else changes, so a full-speed smooth scroll is just an increment of the register once per frame.

The register spans exactly one page (32 tiles), which is why the second horizontal page is reached by the page mechanism below rather than by a larger scroll value.

### Vertical scroll

The vertical register is a plain 0-255 pixel offset that is added to the display row before the name table row is worked out:

```
row = (display_row + Rvert) >> 3
if row >= display_rows:
    row = row - display_rows
    flip the vertical page bit, if VPSIZE is set
```

`display_rows` is 24, or 30 in row 30 mode. The wrap therefore happens at the bottom of the *display*, not at the bottom of the 32-row page, and it subtracts once rather than taking a modulus. That has one useful consequence: a vertical scroll of 192 or more (240 in row 30 mode) behaves like the value minus 192, except that the window slides on into the page's eight normally hidden rows instead of wrapping back to the top - and, with VPSIZE set, it shows the whole of the second page.

### Pages

A page is one 1KB name table: 32 columns by 32 rows, of which 24 (or 30) rows are displayed. The page size bits in R29 decide whether the layer is one page or two in each direction, giving a virtual screen of:

| HPSIZE | VPSIZE | Virtual screen | Name table used |
|---|---|---|---|
| 0 | 0 | 256 x 192, wrapping in both directions | 1KB |
| 1 | 0 | 512 x 192 | 2KB |
| 0 | 1 | 256 x 384 | 2KB |
| 1 | 1 | 512 x 384 | 4KB |

(384 becomes 480 in row 30 mode.) With a page size bit clear, the address simply wraps within the one page, which is what makes a single-page layer an endless cylinder in that direction.

The pages are not appended to the name table address, they *are* two bits of it, and those two bits come from R02 (or R10) itself:

![The name table address is five concatenated fields: the 4KB region from R02 bits 3-2, the vertical and horizontal page bits that toggle as the window scrolls, and the tile row and column](images/pico9918-name-table-address.svg)

So R02 bits 1-0 select which page the window **starts** in, and crossing an edge toggles the matching bit to reach the other page. The four pages of a 2 x 2 arrangement live in the 4KB region chosen by R02 bits 3-2:

| Page | Address |
|------|---------|
| Top left | `base` |
| Top right | `base ^ 0x400` |
| Bottom left | `base ^ 0x800` |
| Bottom right | `base ^ 0xC00` |

Because the page bits are XORed in rather than added, a 2 x 2 arrangement needs its 4KB aligned on a 4KB boundary, and a 2-page arrangement needs 2KB aligned on 2KB.

The scroll registers only cover one page, so on their own they can position the window anywhere in the starting page. Flipping R02 bit 0 or bit 1 moves the window's origin into the next page, and that is how a scroll continues all the way around a 512 or 384 pixel virtual screen: advance the scroll register through its range, then flip the page bit in R02 and carry on from zero.

### Colour and attribute tables

With the default name-based attributes there is nothing to do: the attribute (or colour) table is indexed by the tile's pattern index, so it has no page component at all and every page shares one table. Set R03 / R11 and forget it.

With position-based attributes (R50 bit 1) the attribute table mirrors the name table's layout, so it picks up the same row offset and page bits automatically - again without changing R03 / R11, but it does mean the table has to be as large as the name table.

The pattern table (R04) is always shared across all pages and both layers.

### Example: T1 two-page horizontal scroll

```
R02 = 0x06        ; Bits 3-2 = 01: the 4KB region 0x1000-0x1FFF
                   ; Bits 1-0 = 10: start in the page at 0x1800
                   ; The other horizontal page is 0x1800 ^ 0x400 = 0x1C00
R03 = 0x00        ; Color table at 0x0000 (page bits come from the name table)
R29 bit 1 = 1      ; HPSIZE1: enable 2-page horizontal mode
R27 = 0x00 .. 0xFF  ; Scroll the first 256 pixels of the 512-pixel screen,
                   ; then flip R02 bit 0 and repeat for the second 256
```

### Mode coverage

Scrolling belongs to the enhanced tile path, so it applies wherever that path draws the screen: Graphics I, Graphics II, Multicolor and both text modes, at every ECM level, on both tile layers and along both axes. While the VDP is locked none of it applies, the scroll registers being among the enhanced registers that cannot be written.

The two families differ only in cell width:

| | Graphics I, Graphics II, Multicolor | 40-column text | 80-column text |
|---|---|---|---|
| Horizontal | R27 / R25, in 8-pixel tiles | R27 / R25, in 6-pixel cells | R27 / R25, in 6-pixel cells, doubled |
| Vertical | R28 / R26 | R28 / R26 | R28 / R26 |
| Page swap (R29) | one or two pages each way | not applicable | not applicable |

In the graphics modes the horizontal register splits into the tile offset and pixel offset described above. In the text modes the cells are six pixels wide, so the register is divided by six to give the character shown at the left edge and the remainder becomes a 0-5 pixel offset inside it. 80-column mode doubles the register before that division, so one step of the register moves the picture the same distance across the screen as it does in 40-column mode, its pixels being half as wide.

Text rows carry no page bit, a text name table being addressed as base + row * columns, so the R29 page size bits do nothing in either text mode and a vertical scroll simply wraps at the bottom of the display.

## Text Modes

Two text modes are available. Both draw 6-pixel-wide characters from the pattern table and take their colours from R07 unless per-position attributes are enabled.

| | 40-column (T40) | 80-column (T80) |
|---|---|---|
| Selected by | R01 bit 4 (M1) | R01 bit 4 (M1) + R00 bit 2 (M4) |
| Characters | 40 x 24 | 80 x 24 |
| Name table row stride | 40 bytes | 80 bytes |
| Name table base | R02, all four bits | R02, bits 1-0 ignored while locked |
| Sprites | When unlocked | When unlocked |
| Enhanced features | Everything the tile path offers | Depends on the board - see below |

With ROW30 (R49 bit 6) set, both modes gain six more rows for 30 in total, and the name table grows to match.

**40-column text** is drawn by the shared enhanced tile path, so it has everything that path offers: sprites, tile layer 2, ECM 1-3, the bitmap layer, both scroll axes, per-position attributes and tile layer 1 disable.

**80-column text depends on the board.** An 80-column line is twice as wide, and carrying the tile palette select, ECM and the bitmap layer through it needs eight bits a pixel, which only the PICO9918 PRO has the budget for. On a PRO, T80 joins the shared tile path and behaves like the other modes. On an RP2040 board it is drawn by a narrower 4-bit path:

| | PICO9918 PRO (RP2350) | RP2040 boards |
|---|---|---|
| Sprites | yes | yes |
| Horizontal and vertical scroll | yes | yes |
| Per-position attributes | yes | yes |
| Tile layer 2 | yes, with R49 bit 7 | yes, but only with R50 bit 1 also set |
| Tile layer 1 disable | yes, with R50 bit 4 | yes, but only with R50 bit 1 also set |
| ECM 1-3 | yes | no |
| Bitmap layer | yes | no |
| Palette select (R24) | yes | no, palette 0 only |

**Per-position attributes in T80.** With R50 bit 1 set, each character cell takes its colours from an attribute table rather than from R07: one byte per cell, foreground in bits 7-4 and background in bits 3-0, based at `R03 << 6` and using the same 80-byte row stride as the name table. Tile layer 1 can be switched off with R50 bit 4, and tile layer 2 reads its own name and attribute tables from R10 and R11. On an RP2040 board those last two work only while R50 bit 1 is set; on a PRO they are independent of it, as on an F18A.

**Scrolling in T80.** Both axes apply: R27 and R25 horizontally, R28 and R26 vertically, wrapping at the bottom of the display. The page bits play no part, since a text name table is addressed as base + row * columns and there is only ever one page. The horizontal register is doubled before being divided into a character and a pixel offset, so a step moves the picture as far as it would in 40-column mode. See [Scrolling](#scrolling).

## Double-Row Mode

**(PICO9918)** R00 bit 3 doubles the number of tile rows on the display. Character cells stay 8 pixels tall, so the screen gains rows rather than stretching what is already there:

| ROW30 (R49 bit 6) | R00 bit 3 clear | R00 bit 3 set |
|-------------------|-----------------|---------------|
| 0 | 24 rows, 192 lines | 48 rows, 384 lines |
| 1 | 30 rows, 240 lines | 60 rows, 480 lines |

The name table grows with the row count: 48 rows needs 1536 bytes and 60 rows needs 1920. Pattern and colour tables are unaffected.

Sprites are not doubled. They keep the original 192 or 240 line coordinate space, and each sprite line is drawn twice, so sprites appear at double height and a sprite's Y position still refers to the undoubled grid.

Double-row mode needs vertical scale to spend, so it depends on the active output mode: the doubled modes render each line once instead of twice, and in interlaced output modes the extra rows come from the two interlaced fields. See [Extended Row Modes](PICO9918-Programmers-Reference#extended-row-modes-pico9918) for the row count and scaling table.

## Bitmap Layer

The bitmap layer is a rectangle of directly addressed pixels, drawn from its own area of VRAM alongside everything else on the screen. Each pixel carries its own colour and nothing forces neighbouring pixels to share one, which is the limit Graphics II runs into whenever it is used to draw a picture. It is not a display mode either: the tile layers, the sprites and the text modes all carry on around it, so the layer is a rectangle placed into the existing display rather than a replacement for it.

Six registers describe it. R31 is the control byte, and reading its bits in order answers most of the questions about the layer: is it on, where does it sit in the layer stack, does pixel value 0 drop out, how wide is a pixel, and which palette does it draw from.

![Register 31 Bitmap Layer Control bit layout: bit 7 BML_EN bitmap layer enable, bit 6 BML_PRI bitmap layer priority, bit 5 BML_TRANS transparency enable, bit 4 BML_FAT pixel format two bits per pixel or four bits per pixel fat pixels, bits 3 to 0 BML_PAL bitmap layer palette select.](images/pico9918-bits-r31-bitmap-layer-control.svg)

The other five are geometry. Between them they say where the rectangle sits, how big it is, and where its picture lives:

| Register | Holds | Notes |
|----------|-------|-------|
| [R31](#register-31-0x1f---bitmap-layer-control) | Control | Enable, priority, transparency, pixel format, palette select |
| [R32](#register-32-0x20---bitmap-layer-base-address-msb) | Base address | `base = R32 << 6`, so the picture starts on a 64-byte boundary |
| [R33](#register-33-0x21---bitmap-layer-x-position) | X position | Screen column of the layer's left edge |
| [R34](#register-34-0x22---bitmap-layer-top-row) | Top row | Scanline of the layer's top edge |
| [R35](#register-35-0x23---bitmap-layer-width) | Width | In screen pixels, where **0 means 256** |
| [R36](#register-36-0x24---bitmap-layer-height) | Height | In scanlines, where **0 means the layer does not appear** |

The two zeros do not mean the same thing, which is the first thing to get wrong: R35 = 0 is the full 256 pixels, R36 = 0 is no rows at all.

The layer is available in every mode the enhanced tile path draws, 40-column text included. The one exception is 80-column text on an RP2040 board, which has no bandwidth left for it (see [Text Modes](#text-modes)).

### Setting Up a Layer

A full-screen 256x192 four-colour bitmap, its data at `0x1000`:

```
R32 = 0x40      ; base = 0x40 << 6 = 0x1000
R33 = 0x00      ; left edge at screen column 0
R34 = 0x00      ; top edge at scanline 0
R35 = 0x00      ; 256 pixels wide, so rows are 64 bytes apart
R36 = 0xC0      ; 192 rows
R31 = 0x80      ; BML_EN, 2bpp, opaque, below the tiles, palette entries 0-3
```

That layer runs from `0x1000` to `0x3FFF`, three quarters of base VRAM, and the name, colour, pattern and sprite tables have to fit in the 4KB below it. A full-screen bitmap is an expensive thing to ask for.

### Where the Data Lives

The picture is a plain row-major array of bytes in base VRAM, with no padding beyond the end of a row. **One byte always covers four screen pixels**, in both formats, so the row stride follows from the width alone:

```
stride = (R35 + 3) >> 2         ; bytes per row, and 64 when R35 = 0
row    = (R32 << 6) + y * stride
byte   = row + (x >> 2)         ; the byte holding layer pixel x, y
```

| Layer | Stride | VRAM |
|-------|--------|------|
| 256 x 192, the whole screen | 64 | 12,288 bytes |
| 256 x 48, a band across the display | 64 | 3,072 bytes |
| 128 x 96 | 32 | 3,072 bytes |
| 64 x 64 | 16 | 1,024 bytes |

Since the byte count depends only on the rectangle, the two pixel formats cost exactly the same. 4bpp buys colours by spending horizontal resolution, not VRAM: the same rectangle holds half as many distinct columns, each drawn two screen pixels wide.

**Keep R35 a multiple of four**, so that a row is a whole number of bytes. A width that is not a multiple of four lands in the rounding: an F18A rounds the stride up and still draws the leftover pixels, while the PICO9918 rounds the width down to whole bytes and draws fewer of them **(PICO9918)**. On every multiple of four the two agree exactly.

**The whole rectangle has to fit below `0x4000`.** The last byte the layer reads is `(R32 << 6) + R36 * stride - 1`, and neither chip clamps it: an F18A wraps its 14-bit address back to `0x0000` and starts drawing its own tables as picture data, while the PICO9918 carries on into the GPU address space above base VRAM **(PICO9918)**.

### Pixel Formats

R31 bit 4 (BML_FAT) chooses how the four screen pixels in a byte are divided up:

![How one bitmap byte becomes four screen pixels in each format. With BML_FAT clear the byte is four 2-bit pixels drawn one screen pixel wide, and the 6-bit palette address is BML_PAL bits 3-0 above the 2-bit pixel value. With BML_FAT set the byte is two 4-bit pixels drawn two screen pixels wide, and the palette address is BML_PAL bits 3-2 above the 4-bit pixel value, so BML_PAL bits 1-0 are ignored](images/pico9918-bitmap-pixel-formats.svg)

| BML_FAT | Format | Data pixels per byte | Pixel size | Palette address |
|---------|--------|---------------------|-----------|-----------------|
| 0 | 2bpp, 4 colours | 4 | 1x1 | `((R31 & 0x0F) << 2) \| pixel` |
| 1 | 4bpp, 16 colours | 2 | 2x1 | `((R31 & 0x0C) << 2) \| pixel` |

The leftmost pixel of a byte is at the top end in both formats, so inside the byte at `row + (x >> 2)`:

* **2bpp:** the pixel is `x & 3`, shifted down by `6 - 2 * (x & 3)`. Pixel 0 is bits 7-6, pixel 3 is bits 1-0.
* **4bpp:** the high nibble is the left fat pixel and the low nibble the right one, each covering two screen columns, so the nibble is `(x >> 1) & 1`.

A pixel value never picks a colour on its own. It is the low end of a six-bit [Palette RAM](#palette-ram) address and BML_PAL supplies the bits above it, so the layer draws from one 4-colour group of a palette in 2bpp, or from a whole 16-colour palette in 4bpp. In 4bpp the 4-bit pixel fills the low four bits, so bits 1-0 of BML_PAL are ignored and only the four 16-colour palettes can be selected.

### Position and Cropping

R33 and R34 place the layer on the screen, they do not scroll it. Drawing always begins at bitmap row 0, column 0, and the row address `(R32 << 6) + row * stride` never depends on R33, so moving the layer moves the whole rectangle rather than sliding the picture inside it. The tile scroll registers do not reach it either (see [Scrolling](#scrolling)).

Where the rectangle runs off the display it is **cropped, not wrapped**. A 256-pixel-wide layer (R35 = 0) at R33 = 16 puts bitmap columns 0 to 239 across screen columns 16 to 255, and columns 240 to 255 are never fetched: they do not reappear at the left edge. The bottom edge behaves the same way once `R34 + R36` reaches past the last displayed scanline. R33 starts a one-shot 256-pixel enable window on each scanline rather than indexing into the bitmap, and that window cannot come round a second time within a line, so scrolling a bitmap layer means rewriting its VRAM rows.

**The PICO9918 wraps the horizontal overhang rather than dropping it (PICO9918).** It holds the screen column in a byte, so the same 256-wide layer at R33 = 16 draws bitmap columns 240 to 255 across screen columns 0 to 15 of the same scanline. Keep `R33 + R35` inside 256 and the two chips agree.

### Priority and Transparency

**R31 bit 6 (BML_PRI)** chooses which side of **tile layer 1** the layer sits on, and nothing else. Clear, the bitmap is behind T1 and shows through wherever a T1 pixel is transparent; set, it covers T1. Tile layer 2 covers the bitmap whichever way the bit is set, and so does a sprite: the layer is composited during the tile layer 1 pass and carries no priority flag of its own, so it can never be promoted above the sprites the way a priority tile can. [The Bitmap Layer Priority Flag](#the-bitmap-layer-priority-flag) draws the two cases side by side.

**R31 bit 5 (BML_TRANS)** decides whether pixel value 0 is a colour or a hole. Set, a 0 pixel is transparent and whatever is behind the layer shows through it, which is what makes a bitmap usable as an overlay on a tiled screen. Clear, the layer is a solid rectangle: value 0 is drawn as its palette colour like any other value, and the rectangle's edges show against the rest of the display.

A full-width opaque layer with priority (`R31 = 0xC0` with `R35 = 0`) therefore hides tile layer 1 completely. On the PICO9918 it hides tile layer 2 as well (see [Differences from the F18A](#differences-from-the-f18a)).

### Drawing Into the Layer

From the host there is nothing special about it: work the byte out as above, set the VRAM address and write through the data port, with [auto-increment](#auto-increment) carrying you along a row. Two GPU facilities exist for the job, and both save the arithmetic:

* **[GPU DMA](#gpu-dma)** copies and fills with a stride, so setting `Stride` to the layer's row pitch and `Width` to the rectangle fills or blits any sub-rectangle of the picture in one command.
* **`PIX`** takes a pixel's x and y and forms the address in hardware, reading R32 and R35 for itself as it executes.

`PIX` occupies the `XOP` encoding. The source operand holds the coordinates, **x in bits 15-8 and y in bits 7-0**, and the destination register number selects a workspace register holding the options:

| Bit | Name | Meaning |
|-----|------|---------|
| 15 | M | 1 = address a Graphics II bitmap instead of the bitmap layer |
| 14 | A | 1 = write the byte address into the register and stop, plotting nothing |
| 11 | R | 1 = read the pixel that was there back into PP, after any write |
| 10 | W | 1 = do not write |
| 9 | C | 1 = write only if the test in E passes |
| 8 | E | 1 = write where the existing pixel equals OO, 0 = write where it differs |
| 5-4 | OO | the pixel value to test against |
| 1-0 | PP | the pixel value to write, and where a read leaves what it found |

Between them those bits cover plotting, reading, read-modify-write, a masked plot that paints over one existing colour only, and address generation on its own. **`PIX` is 2bpp only**: it always replaces a two-bit pixel, so on a 4bpp layer it rewrites half of one. The address it forms comes from R32, so it only ever reaches the bitmap layer's own data in base VRAM.

## Sprite Enhancements

### Extended Sprite Attribute Byte 3

In F18A mode, sprite attribute byte 3 (color) gains additional functionality:

![Sprite attribute byte 3 bit layout in F18A enhanced mode: bit 7 early clock shifting the sprite 32 pixels left, bit 6 horizontal flip, bit 5 vertical flip, bit 4 per sprite size override or opaque flag, bits 3 to 0 colour or enhanced colour mode palette select](images/pico9918-bits-sprite-attr-byte3.svg)

| Bit | Standard | F18A Enhanced |
|-----|----------|---------------|
| 7 | Early clock (EC) | Early clock (EC) - shift 32px left |
| 6 | - | Flip X (horizontal flip) |
| 5 | - | Flip Y (vertical flip) |
| 4 | - | Size, or opaque - see below |
| 3-0 | Color | Color / ECM palette select |

**Bits 6 and 5** flip the sprite horizontally and vertically. A 16x16 sprite flips **as one 16x16 image**, not as four independent 8x8 quadrants: the four patterns swap places as well as having their bits mirrored, so a flipped sprite is the mirror image of the one you drew and the pattern data needs no rearranging. Setting both bits gives a 180 degree rotation. The flip is applied to the pattern before magnification, and it moves nothing, the sprite still occupies the same box on screen. In ECM1-3 every bitplane flips together, so the colours travel with the shape.

**Bit 4** is a per-sprite size override: set, it makes this one sprite 16x16 whatever R01's SI bit says. When R01 already selects 16x16 sprites globally the bit has no size work left to do, and the PICO9918 reuses it to mark the sprite **opaque**, so that colour index 0 is drawn rather than treated as transparent **(PICO9918)**.

While locked, only bits 7 and 3-0 are used, as on a TMS9918A.

### Sprite Limits

| Register | Default | Description |
|----------|---------|-------------|
| R30 | 4 | Max sprites displayed per scanline (31 or more means no limit) |
| R51 | 32 | Max sprites processed per frame |
| R50 bit 3 | 0 | S0 reporting: 0 = report the 5th sprite on the line, 1 = report when R30 is exceeded |

R30 governs what is drawn and R50 bit 3 only governs what S0 reports, so with the legacy default a 5th sprite is still reported on lines where the limit is set high enough to display all of them. That is deliberate: software that uses the 5th sprite flag for raster timing keeps working.

> [!NOTE]
> **R30's power-on value is not fixed.** On real F18A hardware a board jumper selects between 31 (no limit) and 4. On the PICO9918 it comes from the [[Configurator]] sprites-per-scanline setting - 4, 8, 16 or 32, and **4 by default**, matching a stock TMS9918A. Software that needs more than four sprites on a line must write R30 itself rather than assume the power-on value.

### Sprite Collisions

The collision flag (S0 bit 5) is set when two sprites have a pixel at the same position, and the rule for what counts as a pixel depends on the ECM level:

* **ECM0** - collisions come from the *pattern* bits alone. A sprite whose colour is 0 is invisible but still collides.
* **ECM1-3** - the pattern bits *are* the colour, so only pixels with a non-zero value collide.

Only pixels inside the visible display area are considered.

### Row 30 Mode Sprites

When R49 bit 6 is set (30-row mode), the `0xD0` Y-position terminator is **disabled** rather than moved. There is no alternative terminator value: use R51 to limit how many sprites are processed. Any 30-row code that relied on `0xD0` to end the sprite list must set R51 instead.

## Compositing and Layer Priority

When unlocked, up to five sources contribute to each pixel: sprites, tile layer 2, tile layer 1, the bitmap layer and the backdrop colour. They are resolved per pixel rather than per layer, so the same tile layer can appear both above and below sprites on one scanline depending on the attributes of the tiles involved.

![PICO9918 and F18A compositing drawn as an aligned stack of five source planes with the rendered output above them, showing the same six pixels of one scanline on every plane. From the top down: the rendered output, then the sprites, tile layer 2, the bitmap layer, tile layer 1, and the backdrop, which is never transparent. Each plane has its own colour, a transparent pixel is drawn as an empty cell, and because the planes are aligned rather than offset, pixel N of every plane sits on one vertical line. An arrow runs from the winning pixel of each column straight up to the rendered output, and each output pixel is filled in the colour of the plane its arrow came from, so how far back a pixel came from is the length of its arrow. Pixel one comes from the sprites, one plane back. Pixel two comes from tile layer 2, which is in front of the bitmap layer that also has a pixel there. Pixel three comes from the bitmap layer, the only plane with a pixel in that column. Pixel four also comes from the bitmap layer, and it is the contested one: tile layer 1 has a pixel there too, and which of the two wins is set by R31 bit 6, drawn here in its bit-set arrangement and compared properly in the bitmap priority figure. Pixel five has the longest arrow, four planes up from the backdrop, threading through the empty cell of every plane in front of it. Pixel six comes from tile layer 1, three planes back, and its arrow passes straight through an opaque sprite pixel because that tile pixel has its PRI attribute bit set, which promotes the tile in front of the sprites.](images/pico9918-compositing-planes-3d.svg)

The planes are drawn aligned rather than stepped back, so pixel N of every plane sits on one vertical line and each arrow can run straight from the winning pixel to the output it supplied. The length of an arrow is how far back the pixel came from. Pixel 6 is the one worth internalising: there is no separate priority *layer*, only a surviving T1 or T2 pixel promoted above the sprites by its PRI attribute bit - which is why its arrow is the only one that crosses a filled cell on the way up. A bitmap pixel can never do that, because its priority bit is hardwired to 0 in the hardware (`f18a_tiles.vhd:387`).

### The Bitmap Layer Priority Flag

Pixel 4 above is contested: the bitmap layer and tile layer 1 both have a pixel there, and **R31 bit 6** (`BML_PRI`) decides which one the reader sees. It moves the bitmap layer against **tile layer 1 only** - an opaque tile 2 pixel covers the bitmap layer whichever slot it is in, and so does a sprite. The mechanism behind that, and why it is the rule most often stated backwards, is under [Resolution Order](#resolution-order) below.

![R31 bit 6, the bitmap layer priority flag, drawn as two aligned plane stacks side by side that are identical except for one thing. In the left stack, with the bit set, the planes run tile layer 2, then the bitmap layer, then tile layer 1. In the right stack, with the bit clear, they run tile layer 2, then tile layer 1, then the bitmap layer: the bitmap has dropped one slot, behind tile layer 1. Both stacks show the same four pixels, and above each stack is its rendered output, with an arrow from the winning pixel of each column up to the output pixel it supplied. Three of the four outputs are identical in both stacks. Pixel one comes from tile layer 2 on both sides, even though the bitmap layer also has a pixel there, because the bitmap is composited during the tile layer 1 pass only and the tile layer 2 pass overwrites it - so tile layer 2 covers the bitmap whichever slot the bitmap is in, and the flag does not change that. Pixel two comes from the bitmap layer on both sides, since no other plane has a pixel there. Pixel four comes from tile layer 1 on both sides, since no other plane has a pixel there. Pixel three is the only one the flag changes, and it is marked in both stacks: the bitmap layer and tile layer 1 both have a pixel there, so with the bit set the bitmap supplies it and with the bit clear tile layer 1 supplies it. The whole rule is one line of the F18A VHDL: the bitmap pixel is selected if it has a pixel and either its priority bit is set or the tile pixel is transparent.](images/pico9918-bml-priority.svg)

### Transparency

A layer only shows through the one in front of it where that pixel is transparent, and what counts as transparent differs by source:

| Source | Transparent when |
|--------|------------------|
| Tile, ECM0 | The colour index from the colour table nibble is 0 |
| Tile, ECM1-3 | The pixel value is 0 **and** the attribute byte's TRANS bit is set |
| Sprite | The pixel value is 0. **(PICO9918)** unless the sprite is marked opaque |
| Bitmap layer | The pixel value is 0 and R31 bit 5 is set |
| Backdrop | Never - it is the bottom of the stack |

### Tile Attribute Byte (ECM1-3)

In ECM1-3 the color table entry for a tile becomes an attribute byte:

![Tile attribute byte bit layout in enhanced colour modes 1 to 3: bit 7 tile priority over sprites, bit 6 horizontal flip, bit 5 vertical flip, bit 4 treat colour index 0 as transparent, bits 3 to 0 palette select](images/pico9918-bits-tile-attr-byte.svg)

| Bit | Name | Description |
|-----|------|-------------|
| 7 | PRI | Tile has priority over sprites |
| 6 | FLIP-X | Flip the tile horizontally |
| 5 | FLIP-Y | Flip the tile vertically |
| 4 | TRANS | Treat color index 0 as transparent |
| 3-0 | PS | Palette select (see Enhanced Color Modes) |

In ECM0 this byte keeps its standard meaning of a foreground / background color pair, so none of these flags are available.

> [!CAUTION]
> **On the PICO9918, T2_PRI has no effect in ECM0.** An F18A gives the whole T2 layer priority over sprites when R50 bit 0 is clear, in ECM0 as in any other mode. The PICO9918 only applies it in ECM1-3, so in ECM0 - including the text modes - T2 always loses to sprites. This triggers on the power-on value of R50 with no bitmap layer involved, so it is easy to hit by accident.

### Resolution Order

Each pixel is resolved in two stages.

**Stage 1 - tiles and the bitmap layer:**

Stage 1 produces a single pixel - which may be transparent - carrying a priority flag. It is built in layer order, and each step overwrites what the previous one left:

1. **T1** supplies the initial pixel, with its priority flag set if the tile's PRI attribute bit is set.
2. **The bitmap layer** replaces that pixel where the layer is enabled, the pixel lies inside its area and is not transparent, and either BML_PRI (R31 bit 6) is set or the T1 pixel is transparent. A bitmap pixel carries no priority flag, so it discards the flag of any priority tile it covers.
3. **T2** replaces whatever is there, wherever T2 has a non-transparent pixel. This step is unconditional: it covers T1 pixels and bitmap pixels alike, whatever their attributes and whatever BML_PRI says. The flag is then T2's - set if the tile's PRI bit is set, or if T2_PRI (R50 bit 0) is clear.

Only the surviving pixel's flag reaches stage 2; the flag of a pixel that was replaced is gone with it. See [The two tile layers never compete](#the-two-tile-layers-never-compete) below.

**Stage 2 - sprites:**

| Condition | Result |
|-----------|--------|
| Stage 1 pixel exists and has priority | Stage 1 pixel |
| Sprite pixel present | Sprite pixel |
| Stage 1 pixel exists | Stage 1 pixel |
| Otherwise | Backdrop color (R07) |

#### The two tile layers never compete

**T2 always wins.** Where T2 has a non-transparent pixel it replaces the T1 pixel outright, whatever either tile's attributes say. Neither PRI nor T2_PRI enters into it:

| T1 pixel | T2 pixel | Result |
|----------|----------|--------|
| Any, PRI set or clear | Non-transparent | The T2 pixel, carrying T2's priority flag |
| Non-transparent | Transparent | The T1 pixel, carrying T1's priority flag |
| Transparent | Transparent | No tile pixel - the bitmap layer, a sprite or the backdrop shows |

The confusion is worth naming: **PRI and T2_PRI both describe a tile's standing against *sprites*, never against the other tile layer.** A T1 tile with PRI set is not promoted above T2 - it is promoted above the sprites, and only if it survives the T2 step to become the pixel that reaches stage 2 at all.

That has a consequence that is easy to miss. Because the priority flag travels with the surviving pixel, an opaque T2 pixel drawn over a T1 priority tile discards that tile's priority along with its colour. If the covering T2 pixel is not itself a priority pixel, a sprite will then draw over the spot where the T1 priority tile was.

The only way to show T1 in front is to leave a hole: T1 is visible exactly where T2's pixel is transparent. To put a foreground on top of a background, put the foreground in T2.

### Notes

* **The bitmap layer is never drawn above sprites.** BML_PRI positions the bitmap layer against tile layer 1 only. Because a bitmap pixel carries no priority flag, a sprite wins over the bitmap layer even where BML_PRI is set and the tile beneath it had priority.
* **Tile layer 2 covers the bitmap layer, priority or not.** The bitmap layer is resolved against T1, and T2 is applied afterwards, so an opaque T2 pixel hides a bitmap pixel even with BML_PRI set. BML_PRI is not a way to put the bitmap layer on top of everything - it only chooses which side of T1 it sits on.
* **Transparent pixels forfeit priority.** A transparent tile pixel has nothing to prioritize, so sprites, the bitmap layer and the backdrop show through it regardless of the PRI bit.
* **T2_PRI is active low.** Clearing R50 bit 0 places T2 above sprites unconditionally; setting it makes T2 obey the per-tile PRI bit in the same way as T1. On the PICO9918 this only works in ECM1-3 - see the caution under [Tile Attribute Byte](#tile-attribute-byte-ecm1-3).
* **A non-priority bitmap layer still shows through transparent tiles.** With BML_PRI clear the bitmap layer sits below tile layer 1, but it remains visible wherever the tile pixels above it are transparent.
* **Sprite to sprite priority** is unchanged from the TMS9918A: the lowest numbered sprite in the attribute table wins.
* **The backdrop is not a layer you can hide.** It sits behind everything else and also fills the border outside the active display. Its colour is a 6-bit palette address, not just R07's low nibble: the top two bits come from **tile layer 1's** palette select (R24 bits 1-0), so changing T1's palette also changes the border.

## Palette RAM

The F18A provides 64 palette entries organized as 4 palettes of 16 colors each.

### Color Format

Each palette entry is a 12-bit RGB value held as two bytes, four bits per channel:

| Byte | Bits 7-4 | Bits 3-0 |
|------|----------|----------|
| First (high) | unused | Red |
| Second (low) | Green | Blue |

There is **no alpha channel**. The high nibble is unused and has no effect on the displayed colour: it is discarded on a host write, and the reset defaults happen to leave `0xF` there, which is why the default table below reads `0xF2C3` rather than `0x02C3` for the same green.

Transparency is by index, not by channel:

* In ECM0, colour index 0 is transparent in whichever palette is selected, and shows the backdrop colour from R07.
* In ECM1-3, a pixel value of 0 is transparent for sprites always, and for tiles when the attribute byte's TRANS bit is set. See [Pixel value 0 in ECM1-3](#ecm-pattern-table-layout).

The GPU sees each entry as a big-endian word at `0x5000 + index * 2`, so a word read returns `0x0RGB` directly.

### Writing Palette Entries

1. Write to R47 with bit 7 set, palette index in bits 5-0, and optionally bit 6 for auto-increment:
   ```
   R47 = 0x80 | (auto_increment ? 0x40 : 0x00) | palette_index
   ```
2. Write the **high** byte to the data port: red in bits 3-0 (bits 7-4 are discarded)
3. Write the **low** byte to the data port: green in bits 7-4, blue in bits 3-0

Red comes first. Getting the two bytes the wrong way round swaps red for green and blue, which is the most common palette bug.

**Example**: set entry 5 to a mid orange, R=`F` G=`8` B=`2`:

```
write 0x85 to register 47      ; palette mode, index 5, no auto-increment
write 0x0F to data port        ; high byte: red
write 0x82 to data port        ; low byte: green, blue
                               ; DPM self-clears, data port is back to VRAM
```

**Example**: fill palette 1 (entries 16-31) from a table of 32 bytes, high byte first:

```
write 0xD0 to register 47      ; palette mode + auto-increment, index 16
for each of the 32 bytes:
    write byte to data port
                               ; index advanced to 32, still in palette mode
write 0x00 to register 47      ; leave palette mode
```

If auto-increment (bit 6) is enabled, the palette index advances after each complete entry. If it is not set, DPM (bit 7) is cleared after each complete entry, returning the data port to VRAM mode.

### Default Palettes

**Palette 0 - TMS9918A Standard Colors:**

| Index | Swatch | Color | Value (high nibble unused) |
|-------|--------|-------|---------------|
| 0 |  | Transparent | `0x0000` |
| 1 | ![Black](images/pico9918-pal0-01.svg) | Black | `0xF000` |
| 2 | ![Medium Green](images/pico9918-pal0-02.svg) | Medium Green | `0xF2C3` |
| 3 | ![Light Green](images/pico9918-pal0-03.svg) | Light Green | `0xF5D6` |
| 4 | ![Dark Blue](images/pico9918-pal0-04.svg) | Dark Blue | `0xF54F` |
| 5 | ![Light Blue](images/pico9918-pal0-05.svg) | Light Blue | `0xF76F` |
| 6 | ![Dark Red](images/pico9918-pal0-06.svg) | Dark Red | `0xFD54` |
| 7 | ![Cyan](images/pico9918-pal0-07.svg) | Cyan | `0xF4EF` |
| 8 | ![Medium Red](images/pico9918-pal0-08.svg) | Medium Red | `0xFF54` |
| 9 | ![Light Red](images/pico9918-pal0-09.svg) | Light Red | `0xFF76` |
| 10 | ![Dark Yellow](images/pico9918-pal0-10.svg) | Dark Yellow | `0xFDC3` |
| 11 | ![Light Yellow](images/pico9918-pal0-11.svg) | Light Yellow | `0xFED6` |
| 12 | ![Dark Green](images/pico9918-pal0-12.svg) | Dark Green | `0xF2B2` |
| 13 | ![Magenta](images/pico9918-pal0-13.svg) | Magenta | `0xFC5C` |
| 14 | ![Grey](images/pico9918-pal0-14.svg) | Grey | `0xFCCC` |
| 15 | ![White](images/pico9918-pal0-15.svg) | White | `0xFFFF` |

**Palette 1** - ECM1 version of palette 0 (index 0 always transparent)

**Palette 2** - IBM CGA colors

**Palette 3** - ECM1 version of palette 2

## GPU (TMS9900 Processor)

The F18A includes a programmable TMS9900 processor ("GPU") that can execute code from VRAM. On the PICO9918, this is implemented in ARM Thumb assembly (Cortex-M0+ for RP2040 in `thumb9900_m0.S`, Cortex-M33 for RP2350 in `thumb9900_m33.S`).

### Why Run Code on the VDP

A host reaches VRAM one byte at a time through the two-stage port, and the TMS9918A datasheet asks for 8 us between accesses. A 4 MHz Z80 running `OTIR` manages about 5.25 us (see [[Host Bus Timing]]), so filling a 768-byte name table costs the host roughly 4 ms: a quarter of an NTSC frame spent doing nothing else.

The GPU pays none of that. Its accesses are ordinary memory reads and writes into the [64KB address space](#memory-map-f18a-mode), and that space holds things the host cannot reach through the port at all: palette RAM, the VDP registers, the current scanline and the [DMA engine](#gpu-dma).

Three kinds of work follow from that:

* **Anything that moves a lot of bytes.** Unpacking compressed data, expanding a compact map format into display tables, blitting, scrolling, clearing, palette fades.
* **Anything that has to land at a particular point in the frame.** The GPU can spin on the scanline counter at `0x7000` and change a register part-way down the picture, which no host interrupt handler can place accurately enough.
* **Anything that just wants a fast processor.** The GPU is far quicker than any host it goes into: in the region of a TMS9900 clocked at 80-100 MHz, against a host CPU running at 1 to 4 MHz. Work the host would have to spread across several frames often fits inside one.

On the PICO9918 the GPU runs on core 0 while the display renderer and the host bus interface both run on core 1 (`src/main.c`). A GPU program therefore overlaps display generation and host port accesses rather than displacing them: it does not come out of the renderer's [per-scanline budget](Performance-and-Timing#the-per-scanline-budget), and the host can keep using the data port while it runs.

### Programming Model

The GPU is a TMS9900 core, with these differences from a full 9900:

* **Registers:** on an F18A, R0-R15 are internal to the GPU and no VRAM address reaches them. On the PICO9918 the workspace pointer is `>FFFE`, so R0 lives at `>FFFE`-`>FFFF` and R1-R15 sit in memory above the visible 64KB. Treat the top two bytes of GRAM4 as reserved **(PICO9918)**.
* **No interrupts and no vectors.** Nothing preempts a GPU program; it runs until it stops itself.
* **Stopping:** `IDLE` halts the GPU. Clearing bit 0 of the memory-mapped R56 at `>6038` also stops it **(PICO9918)**. Either way S2 bit 7 clears and the GPU waits for the next trigger.
* **Extra instructions:** `PIX` (in the `XOP` encoding) for bitmap and Graphics II pixel addressing, plus `SLC` (circular left shift), and `CALL`, `RET`, `PUSH` and `POP`, which use R15 as a stack pointer.
* **The stack pointer is not set up for you.** `CALL`, `PUSH`, `POP` and `RET` all work through R15 and nothing initialises it, so point it at the top word of a scratch area before the first call (`LI R15, >9FFE`). `CALL` and `PUSH` store at R15 and then subtract 2, so the stack grows downwards and R15 always points at the next free word.
* **CRU instructions do nothing.** `LDCR`, `STCR`, `CKON` and `CKOF` are accepted and ignored.

Everything else is the ordinary 9900 instruction set, `MPY` and `DIV` included. A 16x16 multiply and a 32/16 divide are worth remembering on a Z80 or 6502 host that has neither.

The GPU runs concurrently with the host interface rather than pausing it, so a host access and a GPU access can interleave between one byte and the next. Where the host and a GPU program share a multi-byte structure, use a flag byte to hand ownership over rather than assuming a whole structure can be read or written atomically.

### GPU Memory Access

The GPU has full access to the 64KB address space described in the [Memory Map](#memory-map-f18a-mode), including the memory-mapped VDP registers at `0x6000` and the status registers at `0xB000`. Registers written there take effect on the display, but they do not trigger the side effects a host register write would: writing R55 from a GPU program does not restart the GPU, and writing R50 bit 7 does not reset the VDP.

> [!IMPORTANT]
> **Nearly all of that 64KB is free RAM on the PICO9918 only.** Every address here is backed by real RAM, leaving close to 48KB outside the defined structures for a GPU program to use. **An F18A has 2KB**, at `0x4000`-`0x47FF`, mirrored through `0x4FFF`. The rest of its space is defined structures and mirrors of them, with a version byte through `0xA000`-`0xAFFF`, no readable status registers, and nothing at all above `0xC000`. GPU code that keeps its program, its variables or its working data anywhere but base VRAM and that 2KB will not run on an F18A without being laid out again. See the [Memory Map](#memory-map-f18a-mode) for what sits where on each.

### Getting a Program In

The [host's address port carries 14 bits](#address-register-two-stage-write), and the address is masked to 14 bits besides, so every write from the host lands somewhere in `0x0000`-`0x3FFF`. GRAM, palette RAM, the registers and the DMA command block are all out of reach. **Only the GPU can write above `0x3FFF`**, which is the one structural fact to plan around: a program starts life in base VRAM, and to live anywhere else it has to be carried there by something already running.

Most programs never need that. Base VRAM is where the display tables live anyway, and a routine in a spare corner of it runs exactly as well as one in GRAM.

![The two ways a program gets into the GPU, either side of the line at 0x4000 that no host write can be addressed past. In the usual way the host writes the program into base VRAM and the GPU runs it there, sharing the low 16KB with the picture data. In the other, the host writes a staged copy and a small relay stub into base VRAM, and the stub drives a DMA transfer that carries the program across the line into the GPU address space, leaving the low 16KB free. The program is the same either way](images/pico9918-gpu-upload.svg)

#### The usual way

Find a hole in the low 16KB that the display is not fetching from, and write the program there like any other data: the tail of the last name table page, unused pattern entries, or the top of VRAM when the tables are packed low. Then point R54 and R55 at it.

```c
vdp_vwrite(0x3F00, program, sizeof(program));  // program bytes, like any other VRAM data
vdp_wreg(54, 0x3F);                            // GPU PC MSB
vdp_wreg(55, 0x00);                            // GPU PC LSB, and go
```

That is the whole of it. The program stays put until something overwrites it, so a resident routine the host calls again and again costs one upload and then a register write per call.

#### Lifting it out of base VRAM

Everything below is worth the trouble only when the low 16KB is worth more as picture data than as program space, or when the program and its working data are larger than the holes left in it. **On the PICO9918 that is worth a great deal**: close to 48KB above `0x4000` is real RAM the display never fetches from and the host cannot disturb. An F18A has 2KB there, so the same move buys much less.

The mechanism is a relay. Load a small stub into base VRAM once, then for each block of the real program: write the block into a staging buffer in base VRAM, and trigger the stub to copy it up.

The stub is the whole mechanism. It reads a parameter block the host has filled in, copies it into the [DMA command block](#gpu-dma) at `0x8000`, and lets the DMA engine move the bytes:

```
; Relay stub. No absolute branches, so it runs wherever it is loaded.
; The host fills the 8 byte parameter block before triggering it.
PARAMS  EQU  >2F00                  ; any spare bytes below >4000
DMA     EQU  >8000                  ; DMA command block

relay:
        LI    R0, PARAMS
        LI    R1, DMA
        MOV   *R0+, *R1+            ; source address
        MOV   *R0+, *R1+            ; destination address
        MOV   *R0+, *R1+            ; width, height
        MOV   *R0+, *R1+            ; stride, params
        SETO  *R1                   ; R1 now addresses the trigger: go
        IDLE
```

Host side, once:

```c
vdp_vwrite(0x3F80, relay, sizeof(relay));      // relay stub, loaded once
vdp_wreg(54, 0x3F);                            // GPU PC MSB, and it stays there
```

and then per block:

```c
void relay_block(const uint8_t *block, uint16_t dest)   // 2KB per call
{
    vdp_vwrite(0x1800, block, 2048);           // stage it in base VRAM

    uint8_t p[8] = {
        0x18, 0x00,                            // source: the staging buffer
        dest >> 8, dest & 0xFF,                // destination: anywhere in the 64KB space
        128, 16,                               // 128 bytes x 16 rows = 2048
        128,                                   // stride equals width: one contiguous block
        0x00                                   // copy, forwards
    };
    vdp_vwrite(0x2F00, p, 8);                  // parameter block
    vdp_wreg(55, 0x80);                        // trigger the relay at >3F80
}
```

Neither side waits. A [DMA transfer is synchronous](#triggering-and-completion), so by the time the host has finished the trigger write the bytes have already moved; the `IDLE` only stops the GPU running off the end of the stub.

Three details make this work:

* **The stub is position independent.** It contains no branches to absolute addresses, so the same bytes run correctly wherever they land, and the stub can move whenever the memory map does.
* **The parameter block lives in base VRAM.** The host cannot write `0x8000` at all, and the stub is the right place for it anyway: it fills the command block in one pass and [writes the trigger last](#triggering-and-completion), which is what the write trap on that page requires.
* **Only R55 is written per block.** R54 was set once and holds, so re-triggering the stub costs a single register write. That applies to every call below as well.

Once the relay is up, the rest of the program follows a block at a time: stage, trigger, advance the destination, repeat. [RetroPLEX](https://github.com/visrealm/retroplex) loads its GPU engine to `0xB400` in 2KB chunks exactly this way, decompressing each chunk into the staging buffer before the copy.

#### Assembling

Any TMS9900 assembler will do; [xdt99](https://github.com/endlos99/xdt99)'s `xas99` is the usual choice. It needs **`-18`** (`--f18a`) to accept the GPU's added instructions, which is what puts `CALL`, `RET`, `PUSH`, `POP` and `SLC` in its opcode table. `PIX` is not among them, because it is encoded as `XOP` and every 9900 assembler already has that; write it as `XOP`.

```
xas99.py -18 -b -R -o gpu.bin gpu.a99
```

`-b` gives a raw binary and `-R` lets you write `R0`-`R15` for the workspace registers. Embed the result in the host program as a byte array. Very short routines are more often hand-assembled: the [detection program](#vdp-detection-code) is six bytes and is normally written out as opcodes.

### Running a Program

| Write | Effect |
|-------|--------|
| R54 | Sets the PC MSB. Nothing runs yet |
| R55 | Sets the PC LSB **and starts the GPU** at `(R54 << 8) \| R55` |
| R56 = `0x00` | Loads the PC from R54/R55 **without** starting |
| R56 = `0x01` | Starts the GPU at whatever the PC currently holds |

The program counter is always forced even, so an odd start address is rounded down. R54 resets to `>40`, so a bare `R56 = 0x01` with nothing else written starts the GPU at `>4000`. On an F18A that is where its own resident program sits; **GRAM is not initialised here (PICO9918)**, so the same write runs whatever the RAM powered up with. Load a program and set an address rather than relying on either.

#### IDLE is a yield, not just an exit

The two ways of stopping leave the program counter in different places, and the difference is the useful part:

* **`IDLE` saves the resume point.** The PC left behind is the instruction *after* the `IDLE`, so a later `R56 = 0x01` picks up exactly where the program stopped. That makes `IDLE` a yield: a long job can run in steps, handing the host a turn between them, and the host never has to know how far through it is.
* **Clearing R56 bit 0 does not (PICO9918).** The PC is left as R54/R55 last set it, so the next trigger re-runs from the entry point.

Writing R55, or `R56 = 0x00`, at any point discards a saved resume point, since both reload the PC.

#### Waiting for it

Polling S2 means holding R15 off S0 for as long as the wait lasts, and that has to be kept away from the host's interrupt handler. While R15 is non-zero the status port stops returning S0, and **a read of any register other than S0 clears nothing**: the interrupt flag stays set, `/INT` stays asserted, and a handler that reads the port to acknowledge the interrupt is re-entered immediately. That is a hang, not a glitch. See [Reading Status Registers](#reading-status-registers).

So switch the VDP's own interrupt off for the window, not just R15 back afterwards:

```c
void gpu_wait(void)
{
    vdp_wreg(1, r01 & ~0x20);                // R01 bit 5: frame interrupt off
    vdp_wreg(15, 2);                         // select S2
    while (vdp_status_read() & 0x80) { }     // bit 7 is set while the GPU runs
    vdp_wreg(15, 0);                         // back to S0
    vdp_wreg(1, r01);                        // and the interrupt back on
}
```

Do it at the VDP rather than on the host CPU. A `DI` is no help on a machine that wires the VDP interrupt to `/NMI`, as the ColecoVision and SG-1000 do, and going through R01 costs nothing anyway: the interrupt flag still sets in S0 while the wait runs, so the handler fires as soon as bit 5 goes back rather than being lost. A wait spanning several frames still leaves only the one flag, so the ticks are coalesced, not queued.

`r01` is your own copy of R01. Host-side VDP registers are write-only, so keep a shadow of anything you have to modify and restore.

Not every trigger needs a wait. A short routine is often finished before the host could ask, and work whose result nothing is about to read (a relay copy, a palette write) can be left running while the host gets on with something else. Wait immediately before reading what the GPU produced, not immediately after starting it.

### Calling Into a Resident Program

A program loaded into GRAM stays there, so the useful arrangement is not one program per job but one resident program with several entry points the host calls into.

Put a branch table at the program's base, four bytes per entry:

```
        AORG  >B400
Entry:
        B     @LoadLevel            ; >B400
        B     @GameFrame            ; >B404
        B     @RenderText           ; >B408
```

Each routine ends in `IDLE` rather than `RET`, and the host picks one by triggering its address. Keep the whole table inside one 256-byte page and R54 never changes, so a call is a single register write:

```c
vdp_wreg(54, 0xB4);                            // once, at start-up
...
vdp_wreg(55, 0x08);                            // call RenderText
gpu_wait();
```

#### Passing arguments

The GPU can read every byte the host can write, so arguments go in a mailbox: a few bytes both sides agree on. Any spare address below `0x4000` will do, since the only requirement is that the host can reach it. Give it one symbol and address the fields as offsets, and moving it later costs one line:

```
MAILBOX   EQU  >2F00              ; any spare bytes below >4000
TEXT_X    EQU  MAILBOX + 0
TEXT_Y    EQU  MAILBOX + 1
TEXT_PTR  EQU  MAILBOX + 2        ; where the string is, also below >4000
TEXT_LEN  EQU  MAILBOX + 4
TEXT_COL  EQU  MAILBOX + 5
```

```c
#define MAILBOX 0x2F00

vdp_vwrite(0x1F00, "SCORE", 5);         // the string itself
vpoke(MAILBOX + 0, x);
vpoke(MAILBOX + 1, y);
vpoke(MAILBOX + 2, 0x1F);               // TEXT_PTR: where the string is
vpoke(MAILBOX + 3, 0x00);
vpoke(MAILBOX + 4, 5);
vpoke(MAILBOX + 5, color);
vdp_wreg(55, 0x08);                     // call RenderText
```

Results come back the same way, plus the seven user bits of [S2](#status-register-2---gpu--flash-status) for a small return value the host can read without a VRAM access at all.

Two cautions:

* **Nothing is atomic.** Host and GPU accesses interleave freely, so a mailbox wider than a byte can be read half-updated. Where that matters, add a flag byte written last and cleared by the reader, and hand ownership over with it.
* **Everything the host has to touch goes below `0x4000`**, mailbox and string alike, because the host cannot write anywhere else. Only data the GPU alone reads can live in GRAM.

### GPU Auto-Trigger

The GPU can be set to automatically trigger on each scanline or frame:
* **R50 bit 6 (GPU_HTRIG):** Triggers GPU on every horizontal sync (each scanline)
* **R50 bit 5 (GPU_VTRIG):** Triggers GPU on every vertical sync (each frame)

Both are triggers, not loads, so they behave exactly like `R56 = 0x01`: a program that ends each pass with `IDLE` **resumes after that `IDLE`** on the next sync rather than restarting at R54/R55. A per-frame routine is therefore written as a loop with the `IDLE` inside it:

```
frame:
        CALL  @UpdateScroll
        CALL  @UpdateSprites
        IDLE                        ; give the frame back; VTRIG resumes here
        JMP   frame
```

A trigger that arrives while the GPU is still running is lost, so a pass that overruns its frame simply waits for the next one.

The alternative is not to use auto-trigger at all and let the program run continuously, polling `0x7000` for the scanline it wants. RetroPLEX does that: the host triggers the game loop once, and the loop only stops when the game does.

### GPU Status

* **From the host:** S2 bit 7 is set while the GPU is executing. Reading it means selecting S2, so the caution under [Waiting for it](#waiting-for-it) applies to every such read.
* **From a GPU program:** bit 0 of the memory-mapped R56 at `>6038`, which is also how a program stops itself.

The GPU reports arbitrary progress to the host through the low 7 bits of S2. See [Status Register 2](#status-register-2---gpu--flash-status).

Because bit 7 clears whenever the GPU stops, a continuously running program can use it as a liveness signal in its own right: the host polls S2, and an `IDLE` deep inside the program is how the program says it has finished. RetroPLEX ends its game that way, its host frame loop exiting when S2 bit 7 goes low.

### What to Use It For

The patterns below are all things the GPU does far better than a host loop, and most of them cannot be done from the host at all.

* **Palette fades and colour cycling.** Palette RAM at `0x5000` is GPU-only. A fade is a table of source colours in VRAM, a scale factor in a mailbox byte, and a routine that multiplies each of the three nibbles by the scale and writes 64 entries to `0x5000`. The host triggers it once per step and the whole screen fades without a pixel being rewritten.
* **Raster splits.** Poll the scanline at `0x7000` until it reaches the line you want, then write a register at `0x6000 + n`. Changing the sprite attribute table address (R5) part-way down the picture gives the top and bottom halves of the screen a sprite table each, doubling the sprites available; changing a scroll register gives a fixed status panel under a scrolling playfield.
* **Bulk moves and fills.** [GPU DMA](#gpu-dma) copies and fills rectangles with a stride, so scrolling a name table, clearing a region, or blitting into the [bitmap layer](#bitmap-layer) is one command block and a trigger.
* **Data expansion.** Keep the compact form in base VRAM and expand it into GRAM, where the display never looks and the host cannot interfere. A one byte per cell map becoming a two byte per cell working structure with room for per-cell state is the typical shape.
* **Pixel work.** `PIX` computes bitmap and Graphics II pixel addresses in one instruction, which makes plotting, line drawing and proportional text into the bitmap layer practical. Unpacking a 1bpp font into ECM3 nibbles is a few instructions per row on the GPU and hundreds of port writes from the host.
* **Whole game logic.** Nothing stops the resident program owning the frame: input arrives through the mailbox, the GPU moves objects, rebuilds the sprite tables and streams tiles, and the host does little more than feed it input and swap in animation patterns.

### GPU DMA

The GPU has a block move engine driven by a command block at `0x8000`. It is available to the GPU only - there is no host-side equivalent - and it moves bytes anywhere within the GPU's 64KB address space, not just within base VRAM.

| Offset | Size | Field | Description |
|--------|------|-------|-------------|
| `+0x00` | 2 bytes | Source | Source address, big-endian |
| `+0x02` | 2 bytes | Dest | Destination address, big-endian |
| `+0x04` | 1 byte | Width | Bytes to copy per row (1-255, 0 = 256) |
| `+0x05` | 1 byte | Height | Number of rows (1-255, 0 = 256) |
| `+0x06` | 1 byte | Stride | Row pitch, applied to source and destination alike |
| `+0x07` | 1 byte | Params | Bit 0: FILL, bit 1: DEC (see below) |
| `+0x08` | 1 byte | Trigger | Write non-zero to start; reads back 0 once the transfer is done |

#### Geometry

A transfer copies `Height` rows of `Width` bytes each. After each row both addresses move on so that the next row begins `Stride` bytes after the current one, at **both** ends - there is no separate source and destination pitch, so a blit between two bitmaps needs matching row pitches.

![How the GPU DMA command block's Width, Height and Stride describe a transfer. Above, the source and destination regions are drawn as grids one Stride wide per row, a Stride of 32 bytes being one name table row: the same 8 byte by 4 row window is copied from one to the other, starting at a different address in each, and both ends use the same Stride because the engine has only one row pitch. Below, the same transfer laid out as addresses, showing the first two rows: separate 8 byte runs, each starting one Stride after the last, with the 24 bytes of Stride minus Width between them skipped](images/pico9918-dma-geometry.svg)

* `Stride` equal to `Width` gives one contiguous block of `Width * Height` bytes.
* `Stride` greater than `Width` gives a rectangular blit inside a larger bitmap: `Width` is the rectangle, `Stride` is the bitmap's row pitch.
* `Stride` smaller than `Width` is defined but rarely useful - successive rows overlap.

Both counts are loop counters the engine decrements and tests against one, so a count of 0 walks the whole byte before it gets there and means **256**, not nothing. The largest transfer is therefore 256 x 256, the whole 64KB map. A 256-wide row is contiguous when `Stride` is 0, which is the same rule as `Stride` equal to `Width` read in eight bits.

**(F18A)** The stride an F18A can reach is bounded, because it does not add `Stride` at the end of a row. It has already stepped forward `Width - 1` times getting there, so it adds `Stride - (Width - 1)` instead, as an 8 bit **signed** value. The two sum to `Stride` only while that difference fits in a signed byte, which makes the row pitch exact for `Width - 129` <= `Stride` <= `Width + 126` and out by 256 either side of that. An 8 byte wide window strided 200 walks *back* 56 bytes per row on an F18A rather than forward 200. The bound covers every ordinary name table and bitmap pitch (0 to 134 at `Width` 8, 0 to 158 at 32, 0 to 254 at 128), so it only bites on a deliberately wide stride over a narrow window.

#### Params

| Bit | Name | Effect |
|-----|------|--------|
| 0 | FILL | The source address is held still. One byte is read from `Source` and written across every byte of the destination, on all rows |
| 1 | DEC | Addresses step backwards instead of forwards |

The two combine, and FILL takes precedence over DEC at the source end - a held source has no direction to step in:

| Params | Source steps | Destination steps |
|--------|--------------|-------------------|
| `0x00` | forwards | forwards |
| `0x01` (FILL) | held | forwards |
| `0x02` (DEC) | backwards | backwards |
| `0x03` (FILL+DEC) | held | backwards |

With DEC set, `Dest` is the **highest** address of the destination region and the first byte written; the region runs downwards from it, and rows likewise step back by `Stride`. That is what makes DEC useful for overlapping moves, such as scrolling a buffer: pick the direction that reads each byte before the copy overwrites it. Under FILL, `Stride` still applies at the destination, so a fill can paint a rectangle inside a larger bitmap just as a copy can.

#### Triggering and completion

Writing a non-zero byte to the trigger at `+0x08` starts the transfer. The whole `0x8000`-`0x801F` page is write-protected so that the write can be detected, which is why that page cannot double as general RAM.

The transfer is synchronous: it runs to completion before the GPU executes its next instruction, and the trigger byte is cleared as part of it (along with the byte at `+0x09`). There is nothing to poll and no completion interrupt - by the time a program could look, the data has moved.

Two consequences of how the trigger is detected are worth knowing:

* **Write the trigger last.** Every write inside the guarded page is trapped, not just the one to `+0x08`, and each trap checks the trigger byte. Filling the block in an order that touches `+0x08` before the other fields would start a transfer with a half-written command.
* **Repeating a transfer costs one write.** The command block is read fresh each time and nothing but the trigger is modified, so re-running an identical transfer - a repeated fill, say - only needs the trigger byte set again.

#### Addressing

Source and destination are full 16-bit addresses in the [64KB GPU address space](#memory-map-f18a-mode) **(PICO9918)** - an F18A masks both to 14 bits, so a transfer there can never leave base VRAM. Here every structure mapped into the space is valid at either end: base VRAM, any GRAM region, palette RAM at `0x5000`, the VDP registers at `0x6000` and the status registers at `0xB000`. A whole palette can be loaded from a table in GRAM in a single transfer, for instance. The same caveats as ordinary [GPU memory access](#gpu-memory-access) apply - registers written this way take effect on the display but do not run the side effects a host register write would - and the workspace at `0xFFFE` is no safer a destination here than anywhere else.

Addresses are used exactly as given. There is no clipping, no wrapping and no check that a transfer stays inside a region, so it is the program's job to keep both ends within the map.

#### Cost

This is a block move performed while the GPU is paused, not a background engine running alongside it. It is far quicker than the equivalent TMS9900 copy loop, but the time still scales with `Width * Height` and the GPU does not resume until the last byte has moved. A full-size transfer is roughly 64KB of copying.

## VRAM Access Protocol

### Address Register (Two-Stage Write)

VRAM access requires writing two bytes to the address/register port (MODE=1):

**Stage 1:** Address low byte (bits 7-0)

**Stage 2:** Control byte:

![VRAM address control byte bit layout: bit 7 must be 0 to mark an address operation, bit 6 selects read with prefetch or write, bits 5 to 0 carry address bits 13 to 8](images/pico9918-bits-vram-control-byte.svg)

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

![VDP register write control byte bit layout: bit 7 must be 1 to mark a register operation, bit 6 must be 0, bits 5 to 0 give the register number, 0 to 7 when locked and 0 to 63 when unlocked](images/pico9918-bits-register-write-byte.svg)

| Bit | Description |
|-----|-------------|
| 7 | Must be 1 for register operations |
| 6 | Must be 0 |
| 5-0 | Register number (0-7 when locked, 0-63 when unlocked) |

Both two-stage sequences share one flip-flop, and **reading the status port resets it**, so a status read between the two bytes discards the first one. See [Side effects of a status read](#side-effects-of-a-status-read).

## VDP Detection Code

The widely accepted method for detecting an F18A or PICO9918 is to use a self-modifying GPU program. A tiny 6-byte TMS9900 program is written to VRAM and triggered via the GPU. If the F18A/PICO9918 is present, the GPU executes the program which clears its own first instruction: proving the GPU exists. On a stock TMS9918A, the GPU registers (54 and 55) map to registers 6 and 7, so no GPU executes and the program bytes remain unchanged.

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

    // Mask off S1 bits 1-0: BLANK and HF are live status, not identity
    return ((sr1 & 0xF8) == 0xE8) ? 2 : 1;    // PICO9918 or real F18A
}
```

> **Note:** Writing to registers 54 and 55 on a stock TMS9918A maps to registers 6 and 7 (only the low 3 bits of the register number are used). After a failed detection, restore these to appropriate values for your application.

## Differences from the F18A

Everything marked **(PICO9918)** above is an addition on top of F18A behaviour. The items below are the places where the PICO9918 deliberately does something *differently* rather than simply adding to it, collected here for anyone porting F18A software.

**Identification**

* S1 bit 3 is set, so S1 reads `0xE8` instead of `0xE0`. Software that insists on exactly `0xE0` will not recognise the device.
* S14 reports `0x1A`, one feature level above the final F18A release (`0x19` for v1.9).

**Memory**

* The GPU's whole 64KB address space is backed by RAM, so nothing is mirrored. On the F18A, GRAM repeats every 2KB through `0x4FFF` and the palette repeats every 128 bytes through `0x5FFF`; here those addresses are ordinary RAM you can use for anything. Code that relies on reading a mirror will read whatever it last wrote there instead.
* An F18A's GPU registers are internal to the FPGA and never appear in VRAM. Here they are held in memory through a workspace pointer of `0xFFFE`, so R0 occupies VRAM `0xFFFE`-`0xFFFF` and writing there corrupts it.

**Sprites and display**

* Sprite attribute bit 4 keeps its F18A meaning (force 16x16) unless R01 already selects 16x16 sprites, in which case it marks the sprite opaque.
* R00 bit 3 selects [double-row mode](#double-row-mode), which has no F18A equivalent.
* R30's power-on value comes from a [[Configurator]] option rather than a hardware jumper. The other jumper-selected F18A options are likewise configuration options.
* While unlocked, a sprite whose four attribute bytes are all zero is skipped. An F18A processes it normally: at ECM0 it is invisible because its colour is 0, but it still occupies a slot against R30 and still takes part in fifth-sprite reporting, and at ECM1-3 its pattern bits carry colour, so it can be visible. A sprite deliberately parked at 0,0 with pattern 0 and colour 0 therefore behaves differently here.

**Registers and control**

* A second control byte with bits 7 and 6 both set is discarded. An F18A treats any second byte with bit 7 set as a register write, bit 6 included, so `0xC5` writes R05 there. Code that keeps bit 6 clear, as the [register write](#register-write-two-stage-write) table requires, sees no difference.
* The first byte of a control pair waits for the second. An F18A loads each control byte into the address register as it arrives, so a data access slipped between the two bytes already uses the new low address byte; here it still uses the previous address.
* R50 bit 6 combined with the reset bit (`0xC0`) also restores palette 0 from the configured startup palette.
* R58, R59 and R63 expose configuration and firmware update, which do not exist on an F18A.

**GPU**

* The GPU runs alongside the host interface instead of being paused for each host access, so host accesses do not stall it and GPU accesses are not serialised against host accesses.
* The 9900 core implements some instructions an F18A leaves out, including `LWPI`, `STWP`, `LIMI` and `BLWP`. An F18A's `RTWP` restores PC from R14 and status from R15 but has no workspace pointer to restore; here it also loads the workspace pointer from R13. Code written for the PICO9918 GPU using those will not run on an F18A.
* CRU instructions (`LDCR`, `STCR`, `CKON`, `CKOF`) are accepted and ignored; there is no SPI port for a GPU program to drive.
* `0xA000` is ordinary RAM. An F18A decodes the whole `0xA000`-`0xAFFF` page as its version number, major in bits 7-4 and minor in bits 3-0, so a GPU program that identifies its host by reading `0xA000` gets back whatever it last wrote there. Read [S14](#status-register-14---version) from the host side instead, or [S1](#status-register-1---f18a-identification) to detect the device at all.
* The DMA command block is not mirrored. An F18A decodes the DMA registers as `8xx0` to `8xx8` throughout `0x8000`-`0x8FFF`, so `0x8F00` and `0x8010` serve as well as `0x8000`. Here only `0x8000`-`0x8008` is the command block; the rest of the write-protected `0x8000`-`0x801F` page traps but does nothing, and `0x8020` upward is ordinary RAM where a DMA write never starts a transfer.
* **DMA reaches the whole 64KB address space.** Source and destination are used as full 16-bit addresses, so a transfer can move data into and out of GRAM, palette RAM, the VDP registers and the status page, not just VRAM. An F18A truncates both addresses to 14 bits and wires the engine to the 16KB of VRAM alone, so the same command there stays inside `0x0000`-`0x3FFF`. A GPU program that relies on this will not run on an F18A, and a transfer written for an F18A, whose high address bits the mask discarded, lands wherever the unmasked address points here instead.
* A DMA transfer runs when the GPU core is re-entered after the trigger write, not as part of that instruction. The normal write-then-poll sequence behaves identically, but the trigger is cleared with a 16-bit store, so `0x8009` is zeroed along with `0x8008`. Do not keep anything at `0x8009`; an F18A holds nothing there either.

**Status and timing**

* **The GPU's `0xB000` page is decoded differently.** An F18A treats a write anywhere in `0xB000`-`0xBFFF` as setting the 7 user status bits of S2. Here the sixteen status registers are mapped individually, so `0xB000` is S0 and writing it destroys the host's interrupt and collision flags.
* **The elapsed-time counter cannot be started or stopped.** R15 bit 4 (CNT_START) does not work - see the caution under [Status Registers 8-9](#status-registers-8-9---millisecond-counter). The counter also samples only on an R15 write, so a 16-bit pair can straddle a carry.
* **The horizontal interrupt only fires inside the active display.** An F18A compares R19 against a scanline counter that keeps running through the borders, so a line number past the last displayed row still triggers. Here the comparison is made only while rendering active lines.
* **S3 is parked at 255 through vertical blanking** rather than continuing to count and wrap.
* **The fifth-sprite number is not a transparent latch.** An F18A lets the number follow the sprite being scanned while the 5S flag is clear, so a program polling S0 across a scanline can watch the scan progress. Here the number is merged once per line, so it reads 0 - the value an F18A returns whenever its sprite scan is not running, which is most of the frame - and only a fifth-sprite condition ever puts a sprite number there. No program should be able to tell: the field carries no defined value while 5S is clear, and it differs across real VDPs too. See [Status Register 0](#status-register-0---standard-status).
* **R01 and R07 power up as `0x00`.** A register reset sets them to `0x40` and `0xF2`. An F18A powers up with R01 = `0x40` and R07 = `0x1F`, and a register reset restores R07 to `0x1F` as well.
* **R30 handling differs at the edges.** Completing the unlock overwrites it with 31; writing 0 restores 31 rather than the configured default; 31 is not a no-limit sentinel, so the 32nd sprite is dropped; and values 1-4 do not reduce the count below 4.
* **R50 bit 2 (simulated scanlines) is effectively read-only** - the video output follows the configuration option, so a host write changes the register byte and nothing else.
* **Palette RAM reads back 12 bits, not 16, once written by the host.** A host palette write masks the high nibble, so an entry reads back `0x0RGB` - but the power-on defaults are stored raw and read back `0xFRGB`. An F18A is always `0x0RGB`.
* **T2_PRI is ignored in ECM0** (including the text modes), so T2 always loses to sprites there. An F18A applies it at every ECM level.
* **The bitmap layer wraps at the right edge of the screen** rather than being cropped. The screen column is held in a byte, so a layer whose width carries it past column 255 continues at column 0 of the same scanline. An F18A drops those pixels. See [Position and Cropping](#position-and-cropping).
* **A bitmap layer width that is not a multiple of four draws up to three pixels too many.** The row stride matches an F18A at `(R35 + 3) >> 2` whole bytes, but every byte of a row is emitted as four pixels, where an F18A stops at column `R35` and leaves the rest of the last byte to the layers below. Widths that are a multiple of four behave identically.
* **A full-width opaque priority bitmap suppresses both tile layers.** With BML_EN and BML_PRI set, BML_TRANS clear and R35 = 0, neither T1 nor T2 renders.
* **A colour-0 ECM0 sprite blanks a later sprite's overlapping pixels** instead of letting the later sprite draw through.
* **Register read-back is raw.** An F18A forces unimplemented bits to 0 when a register is read back, through S15 or by a GPU program; here the stored byte is returned verbatim, so R01 written as `0xE0` reads `0xE0` where an F18A returns `0x60`.
