# Tomy Tutor

The Tomy Tutor family of computers uses a [**TMS9918A**](TMS9918-Family#TMS9918A) VDP and is compatible with the PICO9918.

## Compatible Models

* [Tomy Pyuuta / Tomy Tutor](https://en.wikipedia.org/wiki/Tomy_Tutor) - Main model (known as Pyuuta in Japan, Tutor internationally)
* [Tomy Pyuuta Jr](http://videogamekraken.com/pyuta-jr-by-tomy) - Junior/budget model

## About the Tomy Tutor

The Tomy Tutor (originally released as the Pyuuta in Japan in 1982) was a home computer designed by Matsushita for Tomy. It notably uses a TMS9995 CPU - a successor to the TMS9900 used in the TI-99 - making it one of the few non-TI computers to use a Texas Instruments processor alongside a TMS9918-family VDP.

## Installation

1. Power off and open the Tomy Tutor / Pyuuta
2. Locate the TMS9918A VDP in its 40-pin DIP socket
3. Carefully remove the existing VDP
4. Insert the PICO9918 in the same orientation (pin 1 aligned)
5. Connect video output (VGA dongle, [[Digital AV Dongle]], or SCART)
6. Reassemble and power on

## Configurator

There is no native configurator ROM for the Tomy Tutor. Use the [web-based configurator](https://visrealm.github.io/pico9918/config/index.html) to generate configuration and firmware update UF2 files.

## Technical Notes

* The Tomy Tutor uses a TMS9995 CPU, which is part of the TI TMS9900 family
* The TMS9995 and TMS9918A share the same 10.738 MHz master oscillator — the CPU divides it by 4 internally (~2.68 MHz), while the VDP divides it by 3 for color burst
* GROMCLK and CPUCLK output pins from the PICO9918 are not used by the Tomy Tutor

## Related

* [TMS9918A](TMS9918-Family#TMS9918A) — the variant this machine uses
* [[Hardware Setup]] — FFC cable, CPU and GRM jumpers
* [[Configurator]] — configuring over USB with the web configurator
* [[Firmware]] — installing and updating firmware
