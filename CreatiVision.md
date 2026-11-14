The VTech CreatiVision uses a [**TMS9929A**](TMS9918-Family#tms9929a) VDP and is compatible with the PICO9918.

## Compatible Models

* [VTech CreatiVision](https://en.wikipedia.org/wiki/VTech_CreatiVision) - Original model
* Dick Smith Wizzard - Australian rebrand of the CreatiVision

## About the CreatiVision

The VTech CreatiVision was a home video game console / computer hybrid released in 1981. It is notable for using a 6502 CPU (rather than the more common Z80 in TMS9918A systems) alongside a TMS9929A VDP.

VTech's own schematic (DWG 65-0159-01, *ROM TV GAME*, May 1981) draws U5's pins 38/36/35 as **R-Y / Y / B-Y** with pin 37 GROMCLK marked N.C. - the component-output pinout, which rules out any `x1x8` part. Sheet 2 feeds those three signals into a **TBA520 PAL encoder** (with its own 4.433619 MHz subcarrier crystal) and then an RF modulator, so a stock CreatiVision is RF-only.

> [!NOTE]
> All CreatiVision variants - CreatiVision, Dick Smith Wizzard, FunVision, Rameses, VZ 2000 - are PAL. The one exception is the Japanese unit distributed by Cheryco, which is NTSC and therefore uses the 60 Hz sibling of the same part. Its board (PCB 700322) has every chip under a soldered shield, so the exact part number is not documented anywhere public.

## Installation

1. Power off and open the CreatiVision
2. Locate the TMS9929A VDP in its 40-pin DIP socket
3. Carefully remove the existing VDP
4. Insert the PICO9918 in the same orientation (pin 1 aligned)
5. Connect video output (VGA dongle, [Digital AV Dongle](Digital-AV-(HDMI)-Dongle), or SCART)
6. Reassemble and power on

![PICO9918 installed in a CreatiVision](images/creativision_troy.jpg)
*Image credit: Troy Schrapel*

> [!IMPORTANT]
> The TMS9929A has no CPUCLK, so select **TMS992xA** [device mode](TMS9918-Family#device-mode-configuration) over USB before fitting the board. Left on the default, pin 38 is driven with a 3.58 MHz clock into what the CreatiVision wires to the TBA520's R-Y input.
>
> The console's RF output also goes dead - the encoder has no component signal to work from any more. All video comes from the PICO9918's own output.

## No-Cut Mod

A 3D-printable no-cut mod is available for the CreatiVision, allowing you to route the PICO9918's video output through the rear panel without modifying the case. There are two parts:

* **`pico9918-nocut-creativision-vga.stl`**: replacement rear panel cover with the VGA cutout
* **`pico9918-nocut-creativision-vga-rca-cover.stl`**: internal cover for the RCA connector

![CreatiVision no-cut mod](images/creativision_nocut.jpg)

Both STLs are in [`nocut/creativision/stl/`](https://github.com/visrealm/pico9918/tree/main/nocut/creativision/stl).

## Configurator

> [!NOTE]
> **No CreatiVision configurator ROM has shipped yet.** A lite version (`.bin`, settings only, no firmware updates, sprite test disabled) is planned, once it fits a 16 KB cartridge. Until then, use the web configurator over USB.

Until it ships, configure the board over USB with the [web-based configurator](https://visrealm.github.io/pico9918/config/index.html), which also handles firmware updates. See [[Configurator]] for details.

## Technical Notes

* The CreatiVision addresses the VDP at `$3000` (write data), `$3001` (write register), `$2000` (read data), `$2001` (read status)
* The 6502 CPU runs at 2 MHz with VDP access delay calculations tuned accordingly
* The CVBasic compiler targets the CreatiVision using a 6502 prologue (`cvbasic_6502_prologue.asm`) rather than the Z80 prologue used by most other platforms
* Pin 37 (GROMCLK) is not connected on the CreatiVision board; pin 38 goes to the TBA520 PAL encoder as R-Y, which is why TMS992xA device mode is the right setting

## Related

* [[TMS9918 Family]]: the original parts and their variants
* [[Hardware Setup]]: FFC cable, CPU and GRM jumpers
* [[Configurator]]: configurator ROMs and the web configurator
* [[Firmware]]: installing and updating firmware
