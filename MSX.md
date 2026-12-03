The PICO9918 is compatible with a wide range of MSX computers. The original MSX standard uses either a [TMS9918A](TMS9918-Family#tms9918a) (NTSC regions) or [TMS9928A](TMS9918-Family#tms9928a) (international/PAL regions) VDP.

## Compatible Models

The following MSX computers have been tested and confirmed working:

* [Casio MX-10](https://www.msx.org/wiki/Casio_MX-10) - see also [Casio MX-10](Casio-MX‐10)
* [Casio PV-7](https://www.msx.org/wiki/Casio_PV-7)
* [Casio PV-16](https://www.msx.org/wiki/Casio_PV-16)
* [Gradiente Expert XP-800](https://www.msx.org/wiki/Gradiente_Expert_XP-800)
* [JFF (by Skoti)](https://github.com/konkotgit/JFF)
* [National CF-2700](https://www.msx.org/wiki/National_CF-2700)
* [Sharp HB-8000](https://www.msx.org/wiki/Sharp_HB-8000)
* [Spectravideo SVI-728](https://www.msx.org/wiki/Spectravideo_SVI-728) - see also [Spectravideo SVI-728](Spectravideo-SVI‐728)
* [Sony HB-75](https://www.msx.org/wiki/Sony_HB-75)
* [Toshiba HX-10](https://www.msx.org/wiki/Toshiba_HX-10)
* [Toshiba HX-21](https://www.msx.org/wiki/Toshiba_HX-21)
* [Yamaha CX5M](https://www.msx.org/wiki/Yamaha_CX5M)
* [Yamaha YIS-503](https://www.msx.org/wiki/Yamaha_YIS-503)

Other MSX1 computers using a TMS9918A or TMS9928A in a standard 40-pin DIP socket should also be compatible.

## Installation

> [!IMPORTANT]
> Check which VDP your machine actually has before you start. MSX1 machines shipped with the TMS9918A, TMS9928A, TMS9118 and TMS9129, and the last two put their clock outputs on different pins, so they need a matching [device mode](TMS9918-Family#device-mode-configuration) applied over USB *before* the PICO9918 is fitted.

1. Power off and open the MSX computer
2. Locate the TMS9918A/TMS9928A VDP (40-pin DIP package)
3. Carefully remove the existing VDP from its socket
4. Insert the PICO9918 in the same orientation (pin 1 aligned)
5. Connect the VGA dongle, [Digital AV Dongle](Digital-AV-(HDMI)-Dongle), or SCART cable
6. Close the computer and power on

> [!WARNING]
> Some MSX computers have the VDP soldered directly to the board rather than socketed: the [Casio MX-10](Casio-MX‐10) is one. On those machines a 40-pin DIP has to be desoldered and a socket fitted first.

## Configurator

The MSX has **full configurator** support (`.rom`, 16KB banks), including firmware updates. Two mapper variants are available:

* **ASCII16**: The most widely compatible mapper. Use this if unsure.
* **Konami**: Some flash carts or cartridge solutions may prefer the Konami mapper format.

Both provide the same functionality. Pre-built ROMs for both mappers are available from the [Releases](https://github.com/visrealm/pico9918/releases) page. See [[Configurator]] for details.

## Technical Notes

* MSX addresses the VDP at I/O ports `$98` (data read/write) and `$99` (register/status)
* The MSX1 BIOS initializes and uses the VDP directly - the PICO9918 is transparent to the BIOS
* MSX computers use a Z80 CPU with its own clock source; the CPUCLK output from the PICO9918 is not used
* The GROMCLK output is not used by MSX systems (GROMs are TI-specific)

## MSX2 Note

The PICO9918 replaces the MSX1 VDP only. MSX2 and later systems use the V9938/V9958 which have a different (and incompatible) pinout. Firmware v2.0.0 (in development) adds [[V9938 Emulation]], but the board still fits the TMS9918A socket only: it brings V9938 features to TMS9918A-socket machines rather than replacing the VDP in an MSX2. Its ports 2 and 3 need the [MDE1 pin](Hardware-Setup#mde1-pin) driven by the host.

## Related

* [Casio MX-10](Casio-MX‐10): soldered TMS9118, needs TMS9118 device mode
* [Spectravideo SVI-728](Spectravideo-SVI‐728): TMS9129, needs TMS912x device mode
* [Device mode configuration](TMS9918-Family#device-mode-configuration): matching the clock pins of the VDP you are replacing
* [[Hardware Setup]]: FFC cable, CPU and GRM jumpers
* [[Configurator]]: the ASCII16 and Konami ROMs and the web configurator
