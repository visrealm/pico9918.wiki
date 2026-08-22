# NABU Personal Computer

The [NABU Personal Computer](https://en.wikipedia.org/wiki/NABU_Network) uses a [TMS9918A](TMS9918-Family#TMS9918A) VDP and is fully compatible with the PICO9918.

## About the NABU

The NABU PC was a Canadian home computer from the early 1980s, originally designed as a network terminal for the NABU Network cable service. It has seen a resurgence of interest in the retro computing community thanks to the availability of new old stock units and community-developed software.

## Installation

1. Power off and open the NABU PC
2. Locate the TMS9918A VDP in its 40-pin DIP socket
3. Carefully remove the existing VDP
4. Insert the PICO9918 in the same orientation (pin 1 aligned)
5. Connect video output (VGA dongle, [[Digital AV Dongle]], or SCART)
6. Reassemble and power on

![NABU no-cut mod installed](images/nabu-install.jpg)

## No-Cut Mod

A 3D-printable no-cut mod is available for the NABU, allowing you to route the PICO9918's video output through the rear panel without modifying the case. Four variants are available to cover different output and connector configurations:

* **VGA** — rear panel cover with VGA cutout
* **VGA + USB boot** — VGA with USB boot button access
* **HDMI** — rear panel cover with HDMI cutout
* **HDMI + USB boot** — HDMI with USB boot button access

![NABU no-cut mod rear](images/nabu-nocut-back.jpg)

STL files are available in [`nocut/nabu/stl/`](https://github.com/visrealm/pico9918/tree/main/nocut/nabu/stl).

## Configurator

The NABU has a **lite configurator** (`.nabu`, settings only, no firmware updates). A NABU MAME variant (`.npz`) is also available for emulator testing. For firmware updates, use the [web-based configurator](https://visrealm.github.io/pico9918/config/index.html). See [[Configurator]] for details.

## Technical Notes

* The NABU addresses the VDP at I/O ports `$A0` (data) and `$A1` (register/status)
* The NABU uses a Z80 CPU with its own clock source
* GROMCLK and CPUCLK outputs from the PICO9918 are not used
* The NABU MAME build target includes a special testing flag for emulator validation

## Related

* [TMS9918A](TMS9918-Family#TMS9918A) — the variant this machine uses
* [[Hardware Setup]] — FFC cable, CPU and GRM jumpers
* [[Configurator]] — the NABU lite ROM and the web configurator
* [[Firmware]] — installing and updating firmware
