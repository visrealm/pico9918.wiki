The Tomy Tutor family of computers uses a [**TMS9918A**](TMS9918-Family#tms9918a) VDP and is compatible with the PICO9918.

## Compatible Models

* [Tomy Pyuuta / Tomy Tutor](https://en.wikipedia.org/wiki/Tomy_Tutor) - Main model (known as Pyuuta in Japan, Tutor internationally)
* [Tomy Pyuuta Jr](http://videogamekraken.com/pyuta-jr-by-tomy) - Junior/budget model

## About the Tomy Tutor

The Tomy Tutor (originally released as the Pyuuta in Japan in 1982) was a home computer designed by Matsushita for Tomy. It notably uses a TMS9995 CPU - a successor to the TMS9900 used in the TI-99 - making it one of the few non-TI computers to use a Texas Instruments processor alongside a TMS9918-family VDP.

The VDP is marked **TMS9918ANL** on examined Japanese Pyuuta and US Tutor boards, and the machine takes composite NTSC straight off the chip with no colour encoder anywhere on the board - which is the `x1x8` signature. Unlike most other systems in this list, then, **fitting a PICO9918 does not kill a separate encoder stage**; it simply means the composite jack stops carrying picture and video comes from the PICO9918's own output instead.

> [!NOTE]
> A 50 Hz PAL variant (the UK Tutor and the original Grandstand Tutor) is documented as having existed, and it would necessarily use a TMS9929A rather than a TMS9918A - the UK machine's missing composite and audio jacks point the same way. Very few examples have surfaced and none has been examined, so treat this as unconfirmed. If you have one, set **TMS992xA** [device mode](TMS9918-Family#device-mode-configuration) rather than the default and let us know what the socket actually holds.

## Installation

1. Power off and open the Tomy Tutor / Pyuuta
2. Locate the TMS9918A VDP in its 40-pin DIP socket
3. Carefully remove the existing VDP
4. Insert the PICO9918 in the same orientation (pin 1 aligned)
5. Connect video output (VGA dongle, [Digital AV Dongle](Digital-AV-(HDMI)-Dongle), or SCART)
6. Reassemble and power on

![PICO9918 PRO fitted in the VDP socket of a Tomy Pyuuta, FFC cable attached](images/pyuuta-pro.jpg)

Audio does not travel over the FFC cable, so a [Digital AV dongle](Digital-AV-(HDMI)-Dongle) needs a separate two-wire lead soldered to the mainboard before the HDMI output carries sound. Below, that lead runs from the solder side of the Pyuuta board to the dongle's 2-pin `AUDIO` header. The [SCART RGB A/V dongle](SCART-RGB-AV-Dongle) takes its audio from the same points, into its own 2-pin `AUDIO` header.

![Digital AV (HDMI) dongle beside the Pyuuta mainboard, its two-wire audio lead soldered to the solder side of the board and plugged into the dongle's AUDIO header](images/pyuuta-audio-hdmi.jpg)

*Image credits: @gXPmzVsPFZI8sVm on X*

## Configurator

There is no native configurator ROM for the Tomy Tutor. Use the [web-based configurator](https://visrealm.github.io/pico9918/config/index.html) to generate configuration and firmware update UF2 files.

## Technical Notes

* The Tomy Tutor uses a TMS9995 CPU, which is part of the TI TMS9900 family
* The TMS9995 and TMS9918A share the same 10.738 MHz master oscillator: the CPU divides it by 4 internally (~2.68 MHz), while the VDP divides it by 3 for color burst
* GROMCLK and CPUCLK output pins from the PICO9918 are not used by the Tomy Tutor, so the default TMS9918A device mode is correct
* The VDP's `/INT` output is not connected to anything on the Pyuuta board, so the machine polls the status register rather than taking a frame interrupt

## Related

* [TMS9918A](TMS9918-Family#tms9918a): the variant this machine uses
* [[Hardware Setup]]: FFC cable, CPU and GRM jumpers
* [[Configurator]]: configuring over USB with the web configurator
* [[Firmware]]: installing and updating firmware
