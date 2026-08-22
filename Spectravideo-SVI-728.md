# Spectravideo SVI-728

The [Spectravideo SVI-728](https://en.wikipedia.org/wiki/SVI-728) is an MSX1 computer that uses a [TMS9129](TMS9918-Family#tms9129) VDP and is compatible with the PICO9918. For general MSX information, see the [[MSX]] page.

## About the Spectravideo SVI-728

The SVI-728 was released by Spectravideo in 1985 as their first MSX-compatible computer, following the earlier (pre-standard) SVI-318 and SVI-328. It features a Z80A CPU, 64KB RAM, 32KB ROM, and a TMS9129 VDP for PAL regions. The machine was sold primarily in European and Asian markets.

## Installation

> [!WARNING]
> The SVI-728 uses a **TMS9129** VDP, so the PICO9918 must be set to **TMS912x** device mode **before** it is fitted. The TMS9129 carries CPUCLK on pin 37 rather than pin 38; in the default mode that pin is driven as GROMCLK instead and the machine will not boot. Apply the [device mode setting](TMS9918-Family#device-mode-configuration) over USB with the [web configurator](https://visrealm.github.io/pico9918/config/index.html) first — it cannot be changed from a machine that will not start.

1. Configure the PICO9918 for **TMS9129** device mode using the web configurator
2. Power off and open the SVI-728
3. Locate the TMS9129 VDP (40-pin DIP package)
4. Carefully remove the existing VDP from its socket (if socketed) or desolder it and fit a 40-pin DIP socket
5. Insert the PICO9918 in the same orientation (pin 1 aligned)
6. Connect the VGA dongle, [[Digital AV Dongle]], or SCART cable
7. Close the computer and power on

## Configurator

As an MSX computer, the SVI-728 has **full configurator** support using the MSX configurator ROMs. Both **ASCII16** and **Konami** mapper variants are available. See [MSX Configurator](MSX#configurator) and [[Configurator]] for details.

## Technical Notes

* The SVI-728 uses PAL video timing with a TMS9129 VDP
* The TMS9129 provides CPUCLK on pin 37 (not pin 38 as on the TMS9918A) — this is why the device mode must be set correctly before installation
* See [MSX Technical Notes](MSX#technical-notes) for general MSX VDP technical details

## Related

* [[MSX]] — shared MSX installation and configurator notes
* [TMS9129](TMS9918-Family#tms9129) — the variant this machine uses
* [[Hardware Setup]] — FFC cable, CPU and GRM jumpers
* [[Configurator]] — the MSX ROMs and the web configurator
