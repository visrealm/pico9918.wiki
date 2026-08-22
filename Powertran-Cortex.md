# Powertran Cortex

The [Powertran Cortex](http://powertrancortex.com/) uses a [TMS9929A](TMS9918-Family#TMS9929A) VDP and is compatible with the PICO9918.

## About the Powertran Cortex

The Powertran Cortex was a single-board computer kit sold by Powertran Cybernetics in the UK during the early 1980s. It used a TMS9995 CPU and TMS9918A/TMS9929A VDP. It was designed by Dr. John Miller-Kirkpatrick and was typically sold as a kit for home assembly.

## Installation

1. Power off the Powertran Cortex
2. Locate the TMS9918A/TMS9929A VDP in its 40-pin DIP socket
3. Carefully remove the existing VDP
4. Insert the PICO9918 in the same orientation (pin 1 aligned)
5. Connect video output (VGA dongle, [[Digital AV Dongle]], or SCART)
6. Power on

## Configurator

There is no native configurator ROM for the Powertran Cortex. Use the [web-based configurator](https://visrealm.github.io/pico9918/config/index.html) to generate configuration and firmware update UF2 files.

## Technical Notes

* The Powertran Cortex uses a TMS9995 CPU (same family as the TI-99) with its own 12 MHz crystal oscillator
* CPUCLK and GROMCLK outputs from the PICO9918 are not used (no GROMs, and the TMS9995 has its own clock source)

## Related

* [[TMS9918 Family]] — the original parts and their variants
* [[Hardware Setup]] — FFC cable, CPU and GRM jumpers
* [[Configurator]] — configuring over USB with the web configurator
* [[Firmware]] — installing and updating firmware
