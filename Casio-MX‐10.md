The [Casio MX-10](https://www.msx.org/wiki/Casio_MX-10) is an MSX1 computer that uses a [TMS9118](TMS9918-Family#tms9118) VDP and is compatible with the PICO9918. For general MSX information, see the [[MSX]] page.

## About the Casio MX-10

The Casio MX-10 is an entry-level MSX1 computer released by Casio in 1984. It features a compact design with a Z80 CPU and TMS9118 VDP. It was one of the most affordable MSX computers, making it a popular choice for budget-conscious users.

## Installation

> [!WARNING]
> The Casio MX-10 has its TMS9118 **soldered directly to the board**, not socketed. Fitting a PICO9918 means desoldering a 40-pin DIP and soldering a socket in its place. Plan for that before opening the case.

> [!IMPORTANT]
> The MX-10's TMS9118 has no GROMCLK output and carries CPUCLK on pin 38, so set the PICO9918 to **TMS9118** [device mode](TMS9918-Family#device-mode-configuration) over USB before fitting it. That mode drives CPUCLK on pin 38 and holds pin 37 low.

1. Power off and open the Casio MX-10
2. Desolder the TMS9118 VDP from the board
3. Solder a 40-pin DIP socket in its place
4. Insert the PICO9918 in the correct orientation (pin 1 aligned)
5. Connect the VGA dongle, [Digital AV Dongle](Digital-AV-(HDMI)-Dongle), or SCART cable
6. Close the computer and power on

![Casio MX-10 board with the original TMS9118 removed](images/casio_mx10_1_guidry.jpg)

![PICO9918 installed in a Casio MX-10](images/casio_mx10_3_guidry.jpg)

*Image credits: Jon Guidry*

## Configurator

As an MSX computer, the Casio MX-10 has **full configurator** support using the MSX configurator ROMs. Both **ASCII16** and **Konami** mapper variants are available. See [MSX Configurator](MSX#configurator) and [[Configurator]] for details.

## Technical Notes

* The Casio MX-10 uses NTSC video timing with a TMS9118 VDP
* See [MSX Technical Notes](MSX#technical-notes) for general MSX VDP technical details

## Related

* [[MSX]]: shared MSX installation and configurator notes
* [TMS9118](TMS9918-Family#tms9118): the variant this machine uses
* [[Hardware Setup]]: FFC cable, CPU and GRM jumpers
* [[Configurator]]: the MSX ROMs and the web configurator
