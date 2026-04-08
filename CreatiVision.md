# CreatiVision

The VTech CreatiVision uses a TMS9918-family VDP and is compatible with the PICO9918.

## Compatible Models

* [VTech CreatiVision](https://en.wikipedia.org/wiki/VTech_CreatiVision) - Original model
* Dick Smith Wizzard - Australian rebrand of the CreatiVision

## About the CreatiVision

The VTech CreatiVision was a home video game console / computer hybrid released in 1981. It is notable for using a 6502 CPU (rather than the more common Z80 in TMS9918A systems) alongside a TMS9918 VDP.

## Installation

1. Power off and open the CreatiVision
2. Locate the TMS9918 VDP in its 40-pin DIP socket
3. Carefully remove the existing VDP
4. Insert the PICO9918 in the same orientation (pin 1 aligned)
5. Connect video output (VGA dongle, [[Digital AV Dongle]], or SCART)
6. Reassemble and power on

## Configurator

The CreatiVision has a **lite configurator** (settings only, no firmware updates).

| Property | Value |
|----------|-------|
| CPU | MOS 6502 @ 2 MHz |
| Configurator tier | Lite (settings only) |
| ROM format | `.bin` (binary) |
| Banking | None |
| Assembler | GASM80 (via CVBasic 6502 target) |

The lite configurator allows modification of clock rate, scanlines, sprite limits, palette, and [[diagnostic overlays|Diagnostic Overlays]]. The sprite test feature is disabled on this platform. For firmware updates, use the [web-based configurator](https://visrealm.github.io/pico9918/config/index.html).

## Technical Notes

* The CreatiVision addresses the VDP at `$3000` (write data), `$3001` (write register), `$2000` (read data), `$2001` (read status)
* The 6502 CPU runs at 2 MHz with VDP access delay calculations tuned accordingly
* The CVBasic compiler targets the CreatiVision using a 6502 prologue (`cvbasic_6502_prologue.asm`) rather than the Z80 prologue used by most other platforms
* GROMCLK and CPUCLK outputs from the PICO9918 are not used
