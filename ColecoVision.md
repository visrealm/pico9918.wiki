# ColecoVision

The PICO9918 is fully compatible with the ColecoVision family of consoles. The original ColecoVision uses a [[TMS9918 Family|**TMS9928A**]] VDP (the Y/Pb/Pr variant of the TMS9918A).

## Compatible Models

* [ColecoVision](https://en.wikipedia.org/wiki/ColecoVision) - Original console
* [Coleco ADAM](https://en.wikipedia.org/wiki/Coleco_Adam) - Computer expansion
* [AtariBits CV-NUC+](https://ataribits.weebly.com/cv-nuc.html) - Modern clone
* [Bit Dina 2 in one](https://segaretro.org/Dina_2_in_one) - ColecoVision/SG-1000 compatible clone

## Installation

The ColecoVision's TMS9928A is soldered directly to the motherboard — it is **not** socketed by default. A 40-pin DIP socket must be installed before the PICO9918 can be used.

1. Power off and open the ColecoVision console
2. Desolder the existing TMS9928A from the motherboard
3. Solder a 40-pin DIP socket in its place
4. Insert the PICO9918 into the socket (pin 1 aligned)
5. Connect the VGA dongle, [[Digital AV Dongle]], or SCART cable
6. Close the console and power on

## Expansion Module 1 Compatibility

The ColecoVision Expansion Module 1 (Atari 2600 adapter) may require the **CPU jumper** to be cut on PICO9918 v1.x boards. This is needed to ensure compatibility with TMS992xA timing requirements when the expansion module is active.

See [[Hardware Setup#cpu-and-grm-jumpers|CPU and GRM Jumpers]] for instructions on cutting and restoring jumpers.

## Configurator

The ColecoVision has **full configurator** support (`.rom`, 16KB banks), including firmware updates. Pre-built ROMs are available from the [Releases](https://github.com/visrealm/pico9918/releases) page. See [[Configurator]] for details.

[![PICO9918 Configurator on ColecoVision](https://img.visualrealmsoftware.com/youtube/thumb/PBArYupT9qM)](https://youtu.be/PBArYupT9qM?t=9)

## Technical Notes

* The ColecoVision addresses the VDP at I/O ports `$BE` (data) and `$BF` (register/address)
* GROMCLK and CPUCLK outputs from the PICO9918 are active but not used by the ColecoVision (the Z80 has its own clock source)
* The PICO9918 directly replaces the TMS9928A without level-shifting concerns since both operate at 5V logic levels
