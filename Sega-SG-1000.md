# Sega SG-1000

The PICO9918 is compatible with Sega's first generation of home consoles and computers, which use the TMS9918A VDP.

## Compatible Models

* [Sega SG-1000](https://en.wikipedia.org/wiki/SG-1000) - Sega's first home console
* [Sega SC-3000](https://en.wikipedia.org/wiki/SG-1000#SC-3000) - Home computer variant
* [Sega SG-1000 II](https://segaretro.org/SG-1000_II) - Redesigned console

## Installation

1. Power off and open the console/computer
2. Locate the TMS9918A VDP in its 40-pin DIP socket
3. Carefully remove the existing VDP
4. Insert the PICO9918 in the same orientation (pin 1 aligned)
5. Connect video output (VGA dongle, [[Digital AV Dongle]], or SCART)
6. Reassemble and power on

## Configurator

The SG-1000/SC-3000 has a **lite configurator** (settings only, no firmware updates).

| Property | Value |
|----------|-------|
| CPU | Zilog Z80 @ 3.58 MHz |
| Configurator tier | Lite (settings only) |
| ROM format | `.sg` |
| Banking | None |
| Assembler | GASM80 (Z80 assembler) |

The lite configurator allows you to modify clock rate, scanlines, sprite limits, palette, and [[diagnostic overlays|Diagnostic Overlays]], but does not support firmware updates. Use the [web-based configurator](https://visrealm.github.io/pico9918/config/index.html) to generate firmware update UF2 files instead.

## Technical Notes

* The SG-1000 addresses the VDP at I/O ports `$BE` (data) and `$BF` (register/status) - the same as ColecoVision
* The SG-1000 and SC-3000 use a Z80 CPU with its own clock source
* GROMCLK and CPUCLK outputs from the PICO9918 are not used by Sega systems
* The Sega Mark III / Master System uses a different VDP (Sega VDP / 315-5124) and is **not** compatible

## Sega Mark III / Master System

The Sega Mark III and Master System use Sega's own custom VDP (315-5124 / 315-5246), which is not a TMS9918A variant and has a different pinout. The PICO9918 is not compatible with these systems.

However, the SG-1000 compatibility mode present in the Mark III/Master System VDP demonstrates the TMS9918A heritage - the original SG-1000 truly used a standard TMS9918A, making it fully compatible with the PICO9918.
