# NABU Personal Computer

The [NABU Personal Computer](https://en.wikipedia.org/wiki/NABU_Network) uses a TMS9918A VDP and is fully compatible with the PICO9918.

## About the NABU

The NABU PC was a Canadian home computer from the early 1980s, originally designed as a network terminal for the NABU Network cable service. It has seen a resurgence of interest in the retro computing community thanks to the availability of new old stock units and community-developed software.

## Installation

1. Power off and open the NABU PC
2. Locate the TMS9918A VDP in its 40-pin DIP socket
3. Carefully remove the existing VDP
4. Insert the PICO9918 in the same orientation (pin 1 aligned)
5. Connect video output (VGA dongle, [[Digital AV Dongle]], or SCART)
6. Reassemble and power on

## Configurator

The NABU has a **lite configurator** (`.nabu`, settings only, no firmware updates). A NABU MAME variant (`.npz`) is also available for emulator testing. For firmware updates, use the [web-based configurator](https://visrealm.github.io/pico9918/config/index.html). See [[Configurator]] for details.

## Technical Notes

* The NABU addresses the VDP at I/O ports `$A0` (data) and `$A1` (register/status)
* The NABU uses a Z80 CPU with its own clock source
* GROMCLK and CPUCLK outputs from the PICO9918 are not used
* The NABU MAME build target includes a special testing flag for emulator validation
