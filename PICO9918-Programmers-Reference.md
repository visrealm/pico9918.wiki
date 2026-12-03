This page documents programming features that are specific to the PICO9918 and are not present on the original F18A hardware. All features on this page require the F18A [unlock sequence](F18A-Programmers-Reference#unlock-sequence) to be active.

For the full F18A-compatible register set, see [[F18A Programmers Reference]].

## Contents

* [Extended Row Modes (PICO9918)](#extended-row-modes-pico9918)
* [Opaque Sprites (PICO9918)](#opaque-sprites-pico9918)
* [Reset (PICO9918)](#reset-pico9918)
* [F18A Mode (PICO9918)](#f18a-mode-pico9918)
* [Configuration Registers (PICO9918)](#configuration-registers-pico9918)
* [Register 63 (0x3F) - Flash Control (PICO9918)](#register-63-0x3f---flash-control-pico9918)
* [Program Data Storage (PICO9918)](#program-data-storage-pico9918)
* [Firmware Update via VDP (PICO9918)](#firmware-update-via-vdp-pico9918)
* [Status Register 13 - Temperature (PICO9918)](#status-register-13---temperature-pico9918)
* [Extended GPU RAM (PICO9918)](#extended-gpu-ram-pico9918)

## Extended Row Modes (PICO9918)

The PICO9918 extends the F18A's row-30 mode with additional row counts, allowing 48-row and 60-row displays.

### Row 30 (F18A Standard)

Set R49 bit 6 (ROW30) to enable 30-row mode (240 active lines). The `0xD0` sprite Y terminator is disabled in this mode rather than moved to another value. Use R51 to limit sprite processing. See [Row 30 Mode Sprites](F18A-Programmers-Reference#row-30-mode-sprites).

### Row 48 and Row 60 (PICO9918)

These extended modes use R0 bit 3 (M5) together with R49 bit 6 (ROW30) to select the row count:

| R0 bit 3 (M5) | R49 bit 6 (ROW30) | Rows | Active Lines | Vertical Scaling |
|----------------|--------------------|------|-------------|-----------------|
| 0 | 0 | 24 | 192 | 2x |
| 0 | 1 | 30 | 240 | 2x |
| 1 | 0 | 48 | 384 | 1x (no doubling) |
| 1 | 1 | 60 | 480 | 1x (no doubling) |

In 48-row and 60-row modes, vertical scaling is disabled: each scanline is rendered once, not doubled. This gives access to the full 480 lines of the VGA output.

> **Note:** R0 bit 3 is unused on the F18A, so using it for row selection costs nothing. The horizontal interrupt enable is R0 bit 4 and is unaffected.

## Opaque Sprites (PICO9918)

In standard TMS9918A and F18A sprite rendering, color 0 pixels within a sprite pattern are transparent. The PICO9918 adds an opaque sprite flag that causes color 0 pixels to be rendered using palette entry 0 instead.

The opaque flag is bit 4 of sprite attribute byte 3 (the color byte), and only applies in 16x16 sprite mode:

| Bit | Description |
|-----|-------------|
| 7 | Early clock (EC) |
| 6 | Flip X |
| 5 | Flip Y |
| **4** | **Opaque (PICO9918, 16x16 mode only)** |
| 3-0 | Color / ECM palette select |

When set, every pixel of the sprite's 16-wide row is written, so the pattern's zero bits are filled instead of left transparent. In ECM0 the fill is the sprite's own colour from attribute byte 3; in ECM1-3 it is colour index 0 of the sprite's selected sub-palette. It is not palette entry 0.

> [!NOTE]
> Because the whole row is written, an opaque sprite also reports collisions across its full bounding box, not just its visible pixels. And in ECM0 a sprite whose attribute colour is 0 is still discarded entirely, opaque flag or not.

## Reset (PICO9918)

Writing any value with bit 7 set to register 50 (R50, VR_RST) performs a soft reset: re-locking the F18A and restoring all registers to their power-on defaults. On the original F18A, the palette is always preserved across this reset.

The PICO9918 extends this behavior using bit 6 of the written value:

| R50 write | Behavior |
|-----------|----------|
| `0x80` (bit 7 only) | Reset registers, palette preserved (F18A-compatible) |
| `0xC0` (bits 7 and 6) | Reset registers **and** reset palette to defaults **(PICO9918)** |

Bit 6 of R50 is the GPU horizontal trigger enable on an F18A, not an unused bit. Writing `0xC0` is still safe on both devices, because the reset in bit 7 clears the trigger enable on the next clock - so F18A hardware resets registers only, while the PICO9918 additionally restores the default palette.

After a reset, the F18A is locked again. The [unlock sequence](F18A-Programmers-Reference#unlock-sequence) must be repeated to access enhanced features.

## F18A Mode (PICO9918)

From firmware v2.0.0, the F18A unlock can be blocked: config byte 22, **F18A mode** in the [[Configurator]]. Much F18A-aware software switches to its F18A version whenever it detects one, leaving no way to see the standard version on a PICO9918. With F18A mode set to Block, the board answers that software as a plain TMS9918A, because the `0x1C` unlock writes do nothing.

Software that should still reach the F18A with the unlock blocked writes `0x99` to register 57 immediately before the unlock:

```
Write 0x99 to register 57    ; PICO9918 key
Write 0x1C to register 57    ; unlock
Write 0x1C to register 57    ; unlock again
```

On a PICO9918, the key and the first `0x1C` unlock it whatever the setting, and the second `0x1C` is the usual redundant write. On a real F18A, `0x99` is just another value that is not the unlock, and the two `0x1C` writes unlock as normal, so this form works on both. As with the standard sequence, the writes land in register 1 on a stock VDP, so restore it afterwards. The configurator unlocks this way, which is how it still reaches a board set to Block.

> [!IMPORTANT]
> Configurators older than v2.0.0 do not send the key, so they cannot reach a board set to Block. Set it back to Allow with a v2.0.0 or later configurator, or with the [web-based configurator](https://visrealm.github.io/pico9918/config/index.html) over USB, which always writes Allow.

## Configuration Registers (PICO9918)

The PICO9918 exposes its configuration settings through two F18A extended registers (R58 and R59) and a status register (SR12), allowing software to read and modify configuration at runtime.

### Register 58 (0x3A) - Configuration Option Index

Writing to R58 selects which configuration option to access. The current value of the selected option is immediately available in status register 12.

### Register 59 (0x3B) - Configuration Option Value

Writing to R59 sets the value of the configuration option currently selected by R58. Only writable for option indices >= 8 (hardware info options 0-7 are read-only).

### Status Register 12 - Configuration Mirror

Returns the current value of the configuration option selected by R58. Updated whenever R58 or R59 is written.

### Configuration Option Map

**Read-only hardware info (indices 0-7):**

| Index | Name | Values |
|-------|------|--------|
| 0 | Pico model | 1 = RP2040, 2 = RP2350 |
| 1 | Hardware version | 0x03 = V0.3, 0x10 = V1.0+, 0x20 = V2.0+ |
| 2 | Firmware version (major.minor) | Upper nibble = major, lower = minor |
| 3 | Firmware patch version | Patch number |
| 4 | Last tested clock preset | 0-2 |
| 5 | Display driver | 0 = VGA, 1 = NTSC SCART, 2 = PAL SCART |
| 6 | Flash status | Reserved |
| 7 | Pre-release stage | v1.3.0 on. 0 = final release; otherwise the stage in bits 5-6 (1 = alpha, 2 = beta, 3 = rc) and its number in bits 0-4 |

**User-configurable (indices 8+):**

| Index | Name | Range | Default |
|-------|------|-------|---------|
| 8 | CRT scanlines | 0-1 | 0 (off) |
| 9 | Scanline sprite limit | 0-3 | 0 (4 sprites; the limit is `1 << (value + 2)`) |
| 10 | Clock preset | 0-2 | 0 (252 MHz) |
| 11 | SCART display mode | 0-3 | 0 = PAL 576i, 1 = NTSC 480i, 2 = PAL 288p, 3 = NTSC 240p (2 and 3 from v1.2.1) |
| 12 | Device mode | 0-3 | 0 = TMS9918A, 1 = TMS992xA, 2 = TMS9118, 3 = TMS912x |
| 13 | Output driver preference | 0-2 | 0 = auto-detect dongle, 1 = force VGA, 2 = force SCART |
| 14 | VGA mode | 0 | 0 = 480p60 |
| 15 | Base VDP | 0-1 | 0 = TMS9918A, 1 = V9938. Acted on only by the v2.0.0 V9938 image; see [[V9938 Emulation]] |
| 16 | Diagnostic overlays master | 0-1 | 0 (off) |
| 17 | Diagnostic overlay: registers | 0-1 | 0 |
| 18 | Diagnostic overlay: performance | 0-1 | 0 |
| 19 | Diagnostic overlay: palette | 0-1 | 0 |
| 20 | Diagnostic overlay: address | 0-1 | 0 |
| 21 | MDE1 mode | 0-1 | 0 = limited (V9938 ports 0 and 1 only), 1 = full (MODE1 wired active high, so ports 2 and 3 work). Set by the configurator's MDE1 test, not offered as a choice. V9938 image only; see [Selecting the Base](V9938-Emulation#selecting-the-base) |
| 22 | F18A mode | 0-1 | 0 = Allow, 1 = Block: the F18A unlock is refused unless [`0x99` precedes it](#f18a-mode-pico9918). v2.0.0 on |
| 128-159 | Palette entries 0-15 | 16 x 2 bytes | Default TMS9918A palette |
| 205 | Capabilities (read-only) | Bit 0 | Bit 0 set: the firmware has the V9938. 0xFF: unknown, as older firmware reads. See [Detecting a PICO9918 with V9938 Support](V9938-Emulation#detecting-a-pico9918-with-v9938-support) |
| 206 | MDE1 test | Write 1-63 | Arms the MDE1 test for that many port writes, which the firmware swallows rather than acting on. Once they have arrived it reads `0x40` (active high), `0x80` (active low) or `0xC0` (neither). V9938 image only; see [Testing the MDE1 Pin](V9938-Emulation#testing-the-mde1-pin) |
| 255 | Save to flash | Write 1 to trigger | 0 |

### Save / Load Mechanism

Configuration changes made via R59 take effect immediately but are **not** automatically persisted to flash. To save the current configuration permanently:

1. Select option index 255 by writing `0xFF` to R58
2. Write `0x01` to R59 to trigger a flash save

The configuration is stored at the top of flash memory (address `0x1FF000`) and survives firmware updates.

To read a configuration value:
1. Write the option index to R58
2. Read status register 12 (select SR12 via R15, then read the status port)

### Example: Toggle CRT Scanlines

```
; Assumes F18A is unlocked

; Read current scanline setting
write 0x08 to R58          ; select option 8 (CRT scanlines)
write 0x0C to R15          ; select status register 12
value = read status port   ; current value (0 or 1)
write 0x00 to R15          ; restore S0 selection

; Toggle and write back
new_value = value XOR 1
write 0x08 to R58          ; select option 8
write new_value to R59     ; apply new value

; Save to flash
write 0xFF to R58          ; select option 255 (save trigger)
write 0x01 to R59          ; trigger flash save
```

## Register 63 (0x3F) - Flash Control (PICO9918)

R63 provides access to the PICO9918's onboard flash for both program data storage and firmware updates. Writing to R63 triggers a flash operation. The GPU must not be running (R56 must be 0) or the operation is rejected with error code 5 (Busy).

| Bit | Description |
|-----|-------------|
| 7 | Direction (0 = read, 1 = write) |
| 6 | Mode (0 = program data, 1 = firmware update) |
| 5-0 | VRAM address MSB: the 256-byte data block is at `(R63 & 0x3F) << 8` in VRAM |

### Status Register 2 - Flash Operation Status

All flash operations report progress via SR2. Poll until bit 7 clears, then check the error code.

| Bits | Field | Values |
|------|-------|--------|
| 7 | Running | Operation in progress |
| 6-5 | Retry count | 0-3 |
| 4-2 | Error code | 0=OK, 1=Header, 2=Sequence, 3=Size, 4=Verify, 5=Busy, 6=Full |
| 1-0 | Status | 0=Idle, 1=Validating, 2=Erasing, 3=Writing |

## Program Data Storage (PICO9918)

The PICO9918 provides persistent storage for game saves, high scores, and other program data. Each program identifies itself with a 128-bit GUID, so multiple programs can store data independently. Up to 1024 programs can store data simultaneously.

### VRAM Block Format (256 bytes)

Before triggering a read or write, prepare a 256-byte block in VRAM:

| Offset | Size | Contents |
|--------|------|----------|
| 0-3 | 4 bytes | Block ID hint (little-endian). Set to `0xFFFFFFFF` on first use. After a successful read, the firmware writes the actual block index here, cache it for future operations. |
| 4-19 | 16 bytes | 128-bit GUID, unique identifier for this program |
| 20-35 | 16 bytes | Program name (human-readable, padded to 16 bytes) |
| 36-255 | 220 bytes | Program data (arbitrary format) |

The GUID is the primary key. Generate a unique GUID for your program (any standard UUID generator will do) and embed it as constant data.

### Reading Program Data

1. Prepare the VRAM block with the GUID, program name, and block ID hint (`0xFFFFFFFF` if first time)
2. Disable VDP interrupts
3. Write to R63 with bit 7 = 0, bit 6 = 0, bits 5-0 = VRAM address MSB
4. Poll SR2 (select via R15) until bit 7 clears
5. Check SR2 error code (bits 4-2) for success
6. Read bytes 0-3 from VRAM to cache the block ID for future operations
7. Read your data from bytes 36-255
8. Re-enable VDP interrupts

If the GUID is not found in flash, a new block is allocated and the block ID is written back: the data area will be uninitialized.

### Writing Program Data

1. Prepare the VRAM block with the GUID, program name, block ID hint, and your data at bytes 36-255
2. Disable VDP interrupts
3. Write to R63 with bit 7 = 1, bit 6 = 0, bits 5-0 = VRAM address MSB
4. Poll SR2 until bit 7 clears
5. Check SR2 error code for success
6. Re-enable VDP interrupts

### Example

```
; Save 2 bytes of high score data to flash
; VRAM block prepared at address 0x1F00 with GUID, name, and data

; Write program data
write 0x00 to R56          ; ensure GPU is stopped
write 0x9F to R63          ; bit7=1 (write), bit6=0 (program data), 0x1F = VRAM 0x1F00

; Poll SR2
.poll:
write 0x02 to R15          ; select status register 2
value = read status port
write 0x00 to R15          ; restore S0 selection
if (value AND 0x80): goto .poll

; Check error code in bits 4-2
; 0 = success
```

### Storage Limits

| Property | Value |
|----------|-------|
| Data per program | 220 bytes |
| Maximum programs | 1024 |
| Flash region | 256 KB at flash offset 0x100000 |

### Example Game

[RetroPIPE](https://github.com/visrealm/retropipe) demonstrates program data storage for saving high scores.

## Firmware Update via VDP (PICO9918)

The PICO9918 supports firmware updates through the VDP register interface, used by the [[Configurator]] on platforms with ROM banking support.

To trigger a firmware update operation, write to R63 with bit 6 = 1. See [Firmware Update Protocol](Configurator-Technical-Reference#firmware-update-protocol) for the full protocol.

## Status Register 13 - Temperature (PICO9918)

Contains the RP2040/RP2350 core temperature encoded as `(tempC * 4 + 0.5)` as a uint8_t. Updated every 64 frames.

To decode: `tempC = value / 4.0`

## Extended GPU RAM (PICO9918)

On the original F18A, the GPU address space has defined regions with gaps between them. On the PICO9918, the full 64KB address space is backed by RAM, making the gaps usable as additional GPU RAM:

| Address Range | Size | Contents |
|---------------|------|----------|
| `0x5080`-`0x5FFF` | ~4 KB | GRAM1b |
| `0x6040`-`0x6FFF` | ~4 KB | GRAM2 |
| `0x7002`-`0xAFFF` | ~16 KB | GRAM3 |
| `0xB010`-`0xFFFD` | ~20 KB | GRAM4 |

Two areas inside those ranges are **not** free: `0x8000`-`0x801F` is the DMA command block and is write-protected to detect the trigger, and `0xFFFE`-`0xFFFF` holds the GPU's workspace register R0.

The [GPU DMA](F18A-Programmers-Reference#gpu-dma) engine reaches all of it. Its source and destination are full 16-bit addresses here, so it will blit into and out of this RAM, and equally into the palette, the VDP registers and the status page. An F18A truncates those addresses to 14 bits and can only touch VRAM, so anything built on this is PICO9918 only, and a wrong address that would have wrapped into VRAM on an F18A can land on a GPU program held in GRAM here.

See [Memory Map (F18A Mode)](F18A-Programmers-Reference#memory-map-f18a-mode) for the full address space layout.
