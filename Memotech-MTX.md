The [Memotech MTX500](https://en.wikipedia.org/wiki/Memotech_MTX) uses a [TMS9929A](TMS9918-Family#tms9929a) VDP (the PAL variant of the TMS9918A) and is compatible with the PICO9918.

## About the MTX

The Memotech MTX series was a line of home computers produced by Memotech Ltd in the UK from 1983. They were designed around a Z80 CPU and TMS9929A VDP, offering a relatively powerful specification for the era.

## Installation

1. Power off and open the Memotech MTX
2. Locate the TMS9929A VDP in its 40-pin DIP socket
3. Carefully remove the existing VDP
4. Insert the PICO9918 in the same orientation (pin 1 aligned)
5. Connect video output (VGA dongle, [Digital AV Dongle](Digital-AV-(HDMI)-Dongle), or SCART)
6. Reassemble and power on

![PICO9918 installed in a Memotech MTX500](images/mtx500_1_roy_antaw.jpg)
*Image credit: Roy Antaw*

## Configurator

There is no native configurator ROM for the Memotech MTX. Use the [web-based configurator](https://visrealm.github.io/pico9918/config/index.html) to generate configuration and firmware update UF2 files.

## Technical Notes

* The Memotech MTX uses a TMS9929A (PAL variant) rather than the NTSC TMS9918A
* The PICO9918 replaces any TMS9918A family variant - the VGA/HDMI output is independent of the original video standard
* The Z80 CPU has its own clock source; CPUCLK and GROMCLK from the PICO9918 are not used

## Related

* [TMS9929A](TMS9918-Family#tms9929a): the PAL variant this machine uses
* [SCART AV Dongle](SCART-RGB-AV-Dongle): RGB output for a PAL television
* [[Hardware Setup]]: FFC cable, CPU and GRM jumpers
* [[Configurator]]: configuring over USB with the web configurator
