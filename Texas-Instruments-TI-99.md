# Texas Instruments TI-99

The PICO9918 is fully compatible with the Texas Instruments TI-99 family. The TI-99 was the original home of the TMS9918A VDP, and the PICO9918 provides the most complete compatibility with this platform, including F18A enhanced features and the TMS9900 GPU.

## Compatible Models

* [Texas Instruments TI-99/4](https://en.wikipedia.org/wiki/TI-99/4) - Original model (TMS9918 VDP)
* [Texas Instruments TI-99/4A](https://en.wikipedia.org/wiki/TI-99/4A) - Most common model (TMS9918A VDP)
* [Texas Instruments TI-99/4QI](http://www.mainbyte.com/ti99/computers/ti99qi.html) - Quiet version
* [Dan Werner TI-99/22](https://github.com/danwerner21/TI99_22) - Modern homebrew TI-99

## Installation

The PICO9918 replaces the TMS9918A (or TMS9918 in the TI-99/4) in its 40-pin DIP socket. On the TI-99/4A, the VDP is located on the main board.

1. Power off and open the TI-99
2. Carefully remove the existing TMS9918A from its socket
3. Insert the PICO9918 in the same orientation (pin 1 aligned)
4. Connect the VGA dongle, [[Digital AV Dongle]], or SCART cable
5. Close the console and power on

### GROMCLK and CPUCLK

The TI-99/4A relies on the VDP to provide clock signals used by other components on the mainboard:

| Signal | Frequency | Purpose |
|--------|-----------|---------|
| **GROMCLK** | ~447 kHz (crystal / 24) | Clocks the GROM chips (graphics ROM) |
| **CPUCLK** | ~3.58 MHz (crystal / 3) | Clocks the TMS9919 sound chip (and optionally GROMs) |

The TMS9900 CPU itself is **not** clocked by the VDP — it receives its clock from the TIM9904 clock generator, which has its own crystal oscillator. The name "CPUCLK" is a misnomer inherited from the TMS9918A datasheet.

The PICO9918 generates both GROMCLK and CPUCLK using dedicated PIO state machines, derived from the standard TMS9918A crystal frequency of **10,738,635 Hz**. GROMCLK is essential — without it, the GROMs cannot be read and the TI-99 will not boot.

### No-Cut Mod

For a non-destructive installation that preserves the original A/V connector while adding PICO9918 output, see [[TI-99 4A No-Cut Mod]].

## F18A Compatibility

The TI-99 is the primary platform for F18A compatibility. The PICO9918 includes F18A-compatible features in firmware v1.0.0+, including:

* **F18A unlock/lock mechanism** - Accessing enhanced registers via the standard unlock sequence (writing to register 57)
* **Extended registers** - Registers 0-7 (standard) plus F18A registers 10, 11, 15, 19, 24-35, 48-51, 54-59, 63
* **TMS9900 GPU emulation** - The on-board "GPU" executes TMS9900 machine code stored in VRAM, hand-crafted in ARM assembly by JasonACT
* **80-column text mode** - F18A enhanced text mode (register 0x31 bit 6)
* **Extended palette** - 64 palette RAM entries
* **16 status registers** - Standard S0 plus F18A extended S1-S15

The GPU supports DMA operations through a command structure at VRAM offset `0x8000`:

| Offset | Size | Field |
|--------|------|-------|
| +0x00 | 2 bytes | Source VRAM address (big-endian) |
| +0x02 | 2 bytes | Destination VRAM address (big-endian) |
| +0x04 | 1 byte | Width |
| +0x05 | 1 byte | Height |
| +0x06 | 1 byte | Stride |
| +0x07 | 1 byte | Parameters (bit 0: source increment, bit 1: dest direction) |

[![PICO9918 F18A mode demo](https://img.visualrealmsoftware.com/youtube/thumb/TabTIPL1xQY)](https://youtu.be/TabTIPL1xQY)

## Configurator

The TI-99/4A has **full configurator** support, including firmware updates.

| Property | Value |
|----------|-------|
| CPU | TMS9900 @ 3.0 MHz |
| Configurator tier | Full (configuration + firmware updates) |
| ROM format | `.bin` (8KB-banked cartridge) |
| Banking | 8KB banks (up to 32 banks) |
| Assembler | XAS99 + linkticart |
| Requirement | 32KB Memory Expansion |

The configurator ROM requires a **32KB Memory Expansion** to be present. It can be loaded via flash cartridge, FinalGROM, or any other cartridge loading method.

### TI-99 Input Mapping

The configurator uses the following TI-99 keyboard mappings:

| Action | Keys |
|--------|------|
| Navigate up | E or joystick up |
| Navigate down | X or joystick down |
| Navigate left | S or joystick left |
| Navigate right | D or joystick right |
| OK/Select | Space, Enter, or Fire |
| Cancel | Q |

> **Note:** On the TI-99/4A, CTRL is mapped to controller button 2, and FCTN is mapped to a secondary controller input.

## Technical Notes

* The TI-99 uses memory-mapped VDP access at addresses `>8800` (read data), `>8802` (read status), `>8C00` (write data), `>8C02` (write register/address)
* The TMS9900 CPU is a 16-bit processor with word-aligned memory - the TI-99/4A configurator uses a custom workspace at `>8300` rather than the standard GPL workspace
* Memory constraints: TI-99/4A non-banked binaries are limited to 24KB; the configurator uses 8KB bank switching to fit firmware update data
* The PICO9918 provides GROMCLK (essential for GROM access) and CPUCLK (used by the TMS9919 sound chip). The TMS9900 CPU clock comes from the TIM9904, not the VDP
