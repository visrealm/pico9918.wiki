# Powertran Cortex

The [Powertran Cortex](http://powertrancortex.com/) uses a [TMS9929A](TMS9918-Family#tms9929a) VDP and is compatible with the PICO9918.

## About the Powertran Cortex

The Powertran Cortex was a single-board computer kit sold by Powertran Cybernetics of Andover, Hampshire, in the UK during the early 1980s. It used a TMS9995 CPU and a TMS9929A VDP, and was typically sold as a kit for home assembly.

The design came from a group of Texas Instruments engineers - Tony Rowell and colleagues - rather than from Powertran, who manufactured and sold the kits; see [Stuart Conner's Powertran Cortex pages](http://www.stuartconner.me.uk/powertran_cortex/powertran_cortex.htm) for the designers' own account. It was serialised in *Electronics Today International* between November 1982 and January 1983, with a Cortex II revision following in 1984.

The Cortex II main-board parts list gives **IC48 = TMS9929**, and Cortex BASIC's `GRAPH` statement drives a 256x192 bitmap with per-8-pixel foreground and background colour, which is Graphics II - so the fitted part is the **A** revision. The board's own PAL encoding circuitry then feeds a UHF modulator.

## Installation

1. Power off the Powertran Cortex
2. Locate the TMS9929A VDP in its 40-pin DIP socket
3. Carefully remove the existing VDP
4. Insert the PICO9918 in the same orientation (pin 1 aligned)
5. Connect video output (VGA dongle, [[Digital AV Dongle]], or SCART)
6. Power on

> [!IMPORTANT]
> The TMS9929A has no CPUCLK, so select **TMS992xA** [device mode](TMS9918-Family#device-mode-configuration) over USB before fitting the board, otherwise pin 38 is driven with a 3.58 MHz clock the original part never produced.
>
> The Cortex's UHF output also goes dead once the PICO9918 is fitted, because the on-board PAL encoder has no Y/R-Y/B-Y to encode. All video comes from the PICO9918's own output.

## Configurator

There is no native configurator ROM for the Powertran Cortex. Use the [web-based configurator](https://visrealm.github.io/pico9918/config/index.html) to generate configuration and firmware update UF2 files.

## Technical Notes

* The Powertran Cortex uses a TMS9995 CPU (same family as the TI-99) with its own 12 MHz crystal oscillator
* CPUCLK and GROMCLK are not needed by the machine - there are no GROMs, and the TMS9995 has its own 12 MHz crystal - but the CPUCLK pin should still be disabled via TMS992xA device mode, because the TMS9929A used that pin for R-Y
* Stuart Conner has fitted a TMS9918 in place of the TMS9929A to get direct composite NTSC out and bypass the temperamental PAL modulation circuitry, which confirms the socket is a straight component-vs-composite swap

## Related

* [[TMS9918 Family]] — the original parts and their variants
* [[Hardware Setup]] — FFC cable, CPU and GRM jumpers
* [[Configurator]] — configuring over USB with the web configurator
* [[Firmware]] — installing and updating firmware
