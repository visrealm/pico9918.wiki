The [Sord M5](https://en.wikipedia.org/wiki/Sord_M5) uses a [TMS9918A](TMS9918-Family#tms9918a) VDP and is compatible with the PICO9918.

## About the Sord M5

The Sord M5 was a home computer manufactured by Sord Computer Corporation of Japan, released in 1982. It used a Z80A CPU and TMS9918A VDP, and was sold in various markets under different brand names including the Sord M5 in Japan and Europe.

## Installation

1. Power off and open the Sord M5
2. Locate the TMS9918A VDP in its 40-pin DIP socket
3. Carefully remove the existing VDP
4. Insert the PICO9918 in the same orientation (pin 1 aligned)
5. Connect video output (VGA dongle, [Digital AV Dongle](Digital-AV-(HDMI)-Dongle), or SCART)
6. Reassemble and power on

## Configurator

There is no native configurator ROM for the Sord M5. Use the [web-based configurator](https://visrealm.github.io/pico9918/config/index.html) to generate configuration and firmware update UF2 files.

## Technical Notes

* The Sord M5 uses a Z80A CPU with its own clock source
* CPUCLK and GROMCLK outputs from the PICO9918 are not used
* VDP is addressed via standard Z80 I/O ports

## Related

* [TMS9918A](TMS9918-Family#tms9918a): the variant this machine uses
* [[Hardware Setup]]: FFC cable, CPU and GRM jumpers
* [[Configurator]]: configuring over USB with the web configurator
* [[Firmware]]: installing and updating firmware
