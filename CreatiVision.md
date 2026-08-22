# CreatiVision

The VTech CreatiVision uses a [TMS9918-family](TMS9918-Family) VDP and is compatible with the PICO9918.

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

![PICO9918 installed in a CreatiVision](images/creativision_troy.jpg)
*Image credit: Troy Schrapel*

## No-Cut Mod

A 3D-printable no-cut mod is available for the CreatiVision, allowing you to route the PICO9918's video output through the rear panel without modifying the case.

* **VGA only** — rear panel cover with VGA and RCA cutouts

![CreatiVision no-cut mod](images/creativision_nocut.jpg)

STL files are available in [`nocut/creativision/stl/`](https://github.com/visrealm/pico9918/tree/main/nocut/creativision/stl).

## Configurator

The CreatiVision has a **lite configurator** (`.bin`, settings only, no firmware updates). The sprite test feature is disabled on this platform. For firmware updates, use the [web-based configurator](https://visrealm.github.io/pico9918/config/index.html). See [[Configurator]] for details.

## Technical Notes

* The CreatiVision addresses the VDP at `$3000` (write data), `$3001` (write register), `$2000` (read data), `$2001` (read status)
* The 6502 CPU runs at 2 MHz with VDP access delay calculations tuned accordingly
* The CVBasic compiler targets the CreatiVision using a 6502 prologue (`cvbasic_6502_prologue.asm`) rather than the Z80 prologue used by most other platforms
* GROMCLK and CPUCLK outputs from the PICO9918 are not used

## Related

* [[TMS9918 Family]] — the original parts and their variants
* [[Hardware Setup]] — FFC cable, CPU and GRM jumpers
* [[Configurator]] — configurator ROMs and the web configurator
* [[Firmware]] — installing and updating firmware
