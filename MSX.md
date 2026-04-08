# MSX

The PICO9918 is compatible with a wide range of MSX computers. The original MSX standard uses either a TMS9918A (NTSC regions) or TMS9928A (international/PAL regions) VDP.

## Compatible Models

The following MSX computers have been tested and confirmed working:

* [Casio MX-10](https://www.msx.org/wiki/Casio_MX-10)
* [Casio PV-7](https://www.msx.org/wiki/Casio_PV-7)
* [Casio PV-16](https://www.msx.org/wiki/Casio_PV-16)
* [Gradiente Expert XP-800](https://www.msx.org/wiki/Gradiente_Expert_XP-800)
* [National CF-2700](https://www.msx.org/wiki/National_CF-2700)
* [Sharp HB-8000](https://www.msx.org/wiki/Sharp_HB-8000)
* [Sony HB-75](https://www.msx.org/wiki/Sony_HB-75)
* [Toshiba HX-10](https://www.msx.org/wiki/Toshiba_HX-10)
* [Toshiba HX-21](https://www.msx.org/wiki/Toshiba_HX-21)
* [Yamaha CX5M](https://www.msx.org/wiki/Yamaha_CX5M)
* [Yamaha YIS-503](https://www.msx.org/wiki/Yamaha_YIS-503)

Other MSX1 computers using a TMS9918A or TMS9928A in a standard 40-pin DIP socket should also be compatible.

## Installation

1. Power off and open the MSX computer
2. Locate the TMS9918A/TMS9928A VDP (40-pin DIP package)
3. Carefully remove the existing VDP from its socket
4. Insert the PICO9918 in the same orientation (pin 1 aligned)
5. Connect the VGA dongle, [[Digital AV Dongle]], or SCART cable
6. Close the computer and power on

> **Note:** Some MSX computers have the VDP soldered directly to the board rather than socketed. In these cases, a socket must be soldered in place first.

## Configurator

The MSX has **full configurator** support with two ROM mapper variants:

### ASCII16 Mapper

| Property | Value |
|----------|-------|
| ROM format | `.rom` |
| Banking | 16KB banks (ASCII16 mapper) |
| Mapper registers | Standard MSX ASCII16 bank selection |
| Features | Full (configuration + firmware updates) |

### Konami Mapper

| Property | Value |
|----------|-------|
| ROM format | `.rom` |
| Banking | 16KB banks (Konami mapper) |
| Mapper registers | Bank select at `$8000` and `$A000` (even/odd page pairs) |
| Features | Full (configuration + firmware updates) |

Both mapper variants provide the same functionality. Use whichever mapper your cartridge hardware or flash cart supports. The configurator ROMs can be loaded via any MSX cartridge loading method (flash cart, MegaFlashROM, SD-based solutions, etc.).

### Which Mapper to Choose

* **ASCII16** - The most widely compatible mapper. Use this if unsure.
* **Konami** - Some flash carts or cartridge solutions may prefer the Konami mapper format.

Pre-built configurator ROMs for both mappers are available from the [Releases](https://github.com/visrealm/pico9918/releases) page.

## Technical Notes

* MSX addresses the VDP at I/O ports `$98` (data read/write) and `$99` (register/status)
* The MSX1 BIOS initializes and uses the VDP directly - the PICO9918 is transparent to the BIOS
* MSX computers use a Z80 CPU with its own clock source; the CPUCLK output from the PICO9918 is not used
* The GROMCLK output is not used by MSX systems (GROMs are TI-specific)
* The configurator is compiled with CVBasic targeting the MSX platform, using GASM80 as the Z80 assembler

## MSX2 Note

The PICO9918 replaces the MSX1 VDP only. MSX2 and later systems use the V9938/V9958 which have a different (and incompatible) pinout. The **MDE1 pin** on the PICO9918 v1.x is reserved for future V9938 support - see [[Hardware Setup#MDE1 Pin]].
