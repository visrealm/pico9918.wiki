The PICO9918 is fully compatible with the ColecoVision family of consoles. The original ColecoVision uses a [**TMS9928A**](TMS9918-Family#tms9928a) VDP (the Y/R-Y/B-Y variant of the TMS9918A).

## Compatible Models

* [ColecoVision](https://en.wikipedia.org/wiki/ColecoVision) - Original console
* [Coleco ADAM](https://en.wikipedia.org/wiki/Coleco_Adam) - Computer expansion
* [AtariBits CV-NUC+](https://ataribits.weebly.com/cv-nuc.html) - Modern clone
* [Bit Dina 2 in one](https://segaretro.org/Dina_2_in_one) - ColecoVision/SG-1000 compatible clone

## Installation

> [!WARNING]
> The ColecoVision's TMS9928A is soldered directly to the motherboard. It is **not** socketed. A 40-pin DIP socket has to be fitted in its place before a PICO9918 can be installed, so plan for desoldering a 40-pin DIP before opening the console.

1. Power off and open the ColecoVision console
2. Desolder the existing TMS9928A from the motherboard
3. Solder a 40-pin DIP socket in its place
4. Insert the PICO9918 into the socket (pin 1 aligned)
5. Connect the VGA dongle, [Digital AV Dongle](Digital-AV-(HDMI)-Dongle), or SCART cable
6. Close the console and power on

![PICO9918 seated in the ColecoVision VDP socket, between the TMM416P-3 VRAM row and the SN76489AN sound chip](images/colecovision-install.jpg)

## Expansion Module 1 Compatibility

> [!CAUTION]
> The ColecoVision Expansion Module 1 (Atari 2600 adapter) may require the **CPU jumper** to be cut on PICO9918 v1.x boards, so that the PICO9918 stops driving CPUCLK: a signal the TMS9928A never had. Cutting a jumper is destructive. From firmware v1.1.1 the same result is available in software by selecting **TMS992xA** [device mode](TMS9918-Family#device-mode-configuration); try that first and cut only if the signal has to be physically disconnected.

See [CPU and GRM Jumpers](Hardware-Setup#cpu-and-grm-jumpers) for instructions on cutting and restoring jumpers.

## Configurator

The ColecoVision has **full configurator** support (`.rom`, 16KB banks), including firmware updates. Pre-built ROMs are available from the [Releases](https://github.com/visrealm/pico9918/releases) page. See [[Configurator]] for details.

[![PICO9918 Configurator on ColecoVision](https://img.visualrealmsoftware.com/youtube/thumb/PBArYupT9qM)](https://youtu.be/PBArYupT9qM?t=9)

## Technical Notes

* The ColecoVision addresses the VDP at I/O ports `$BE` (data) and `$BF` (register/address)
* GROMCLK and CPUCLK outputs from the PICO9918 are active but not used by the ColecoVision (the Z80 has its own clock source)
* The PICO9918 directly replaces the TMS9928A without level-shifting concerns since both operate at 5V logic levels

## Related

* [[Supported Devices]]: every tested system and its configurator tier
* [Device mode configuration](TMS9918-Family#device-mode-configuration): the software alternative to cutting the CPU jumper
* [[Hardware Setup]]: FFC cable, CPU and GRM jumpers
* [[Configurator]]: the ColecoVision ROM and the web configurator
* [[Firmware]]: installing and updating firmware
