# ColecoVision

The PICO9918 is fully compatible with the ColecoVision family of consoles. The original ColecoVision uses a **TMS9928A** VDP (the Y/Pb/Pr variant of the TMS9918A).

## Compatible Models

* [ColecoVision](https://en.wikipedia.org/wiki/ColecoVision) - Original console
* [Coleco ADAM](https://en.wikipedia.org/wiki/Coleco_Adam) - Computer expansion
* [AtariBits CV-NUC+](https://ataribits.weebly.com/cv-nuc.html) - Modern clone
* [Bit Dina 2 in one](https://segaretro.org/Dina_2_in_one) - ColecoVision/SG-1000 compatible clone

## Installation

The PICO9918 drops directly into the TMS9928A 40-pin DIP socket on the ColecoVision motherboard. No modifications to the console are required.

1. Power off and open the ColecoVision console
2. Carefully remove the existing TMS9928A from its socket
3. Insert the PICO9918 in the same orientation (pin 1 aligned)
4. Connect the VGA dongle, [[Digital AV Dongle]], or SCART cable
5. Close the console and power on

## Expansion Module 1 Compatibility

The ColecoVision Expansion Module 1 (Atari 2600 adapter) may require the **CPU jumper** to be cut on PICO9918 v1.x boards. This is needed to ensure compatibility with TMS992xA timing requirements when the expansion module is active.

See [[Hardware Setup#CPU and GRM Jumpers]] for instructions on cutting and restoring jumpers.

## Configurator

The ColecoVision has **full configurator** support, including firmware updates.

| Property | Value |
|----------|-------|
| CPU | Zilog Z80 @ 3.58 MHz |
| Configurator tier | Full (configuration + firmware updates) |
| ROM format | `.rom` (standard ColecoVision ROM) |
| Banking | 16KB banks |
| Assembler | GASM80 (Z80 assembler) |

The configurator ROM can be loaded using any cartridge loading method supported by your ColecoVision setup (flash cart, SD card adapter, etc.).

### Configurator Features

* Clock rate preset selection
* CRT scanline effect toggle
* Scanline sprite limit adjustment
* Palette customization (TMS9918A, V9938, Greyscale, Sepia)
* [[Diagnostic Overlays]] configuration
* Firmware update capability (combined RP2040/RP2350 firmware)

Pre-built configurator ROMs are available from the [Releases](https://github.com/visrealm/pico9918/releases) page.

[![PICO9918 Configurator on ColecoVision](https://img.visualrealmsoftware.com/youtube/thumb/PBArYupT9qM)](https://youtu.be/PBArYupT9qM?t=9)

## Technical Notes

* The ColecoVision addresses the VDP at I/O ports `$BE` (data) and `$BF` (register/address)
* GROMCLK and CPUCLK outputs from the PICO9918 are active but not used by the ColecoVision (the Z80 has its own clock source)
* The PICO9918 directly replaces the TMS9928A without level-shifting concerns since both operate at 5V logic levels
