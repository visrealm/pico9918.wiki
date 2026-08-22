# Dongles

From **v1.2** onward the PICO9918 does not carry a video connector at all. It exposes its video output over a 12-pin FFC interface, and a small dongle on the other end of the cable decides what comes out: VGA, HDMI or SCART RGB. One cable, three choices, swappable without touching the board.

![PICO9918 PRO with the Digital A/V, VGA and SCART RGB A/V dongles](images/pro-with-dongles-2.jpg)

## Choosing one

| Dongle | Output | Signal | Audio | Powered |
|--------|--------|--------|-------|---------|
| [[VGA Dongle]] | DE-15 VGA | 640x480 @ 60 Hz progressive | No | No |
| [[Digital AV Dongle]] | HDMI | 640x480 @ 60 Hz progressive | Yes, from a separate lead | Yes, from FFC pin 12 |
| [[SCART AV Dongle]] | SCART RGBs, via a 10-pin Sega Saturn Mini-DIN | PAL 576i @ 50 Hz, or NTSC 480i @ 60 Hz | Yes, from a separate lead | No |

All three fit any FFC-equipped board: **PRO v2.0**, **v1.3** and **v1.2**.

The firmware picks its output driver at boot, and only the SCART dongle needs detecting: it bridges HSYNC and VSYNC through a single 1 kΩ resistor, and that bridge is the whole mechanism. VGA and HDMI both run from the same VGA driver and need nothing configured. [[Display Output]] covers how that decision is made and how to change it without ending up on a display that cannot show you the configurator.

> [!NOTE]
> The detect probe runs once, at boot, before video starts. Swapping dongles on a powered board will not change the output, so power the host off first.

## The FFC interface

Cables are **12-pin, 0.5 mm pitch**, and any dongle takes the same one, so a spare is a spare. PICO9918 FFC cables come in 120 mm, 200 mm and 300 mm lengths.

![The 12-pin FFC video interface: RED, GREEN, BLUE, HSYNC and VSYNC on the odd pins 3 to 11, ground on pins 1, 2, 4, 6, 8 and 10, and +5V on pin 12](images/pico9918-ffc-pinout.svg)

| Pin | Signal | Notes |
|-----|--------|-------|
| 3 | RED | |
| 5 | GREEN | |
| 7 | BLUE | |
| 9 | HSYNC | The SCART dongle bridges this to pin 11 through 1 kΩ |
| 11 | VSYNC | |
| 12 | +5V | Powers the [[Digital AV Dongle]]'s encoder. A passive dongle leaves it unconnected |
| 1, 2, 4, 6, 8, 10 | GND | Ground return, one beside every signal |

Two things follow from that layout and are worth knowing before you wire anything to it:

* **Every signal has a ground beside it.** Five video signals occupy eleven of the twelve pins for that reason. On a flat cable the interleave is what keeps the sync edges clean.
* **Audio is not on the interface.** Both the HDMI and the SCART dongles take audio from a separate two-pin lead soldered to the host mainboard, not from the PICO9918. Their own pages have the wiring.

For fitting the cable, including which way up the contacts go, see [Hardware Setup](Hardware-Setup#ffc-connector). Inserted the other way up a dongle simply does not work.

### PRO v2.0 changes

The PRO v2.0 board did not change the pinout, but it changed two things about the interface:

* **Additional power filtering**, specifically to improve power delivery to the HDMI dongle.
* **An optional BOOTSEL pin**, brought out on the FFC interface.

## Before the FFC: the JST header

The FFC interface arrived with **v1.2 (2024-11-26)**, along with the separate VGA dongle PCB. Earlier boards had their video connector on the board itself, so none of the dongles above fit them:

| Board | Video connector |
|-------|-----------------|
| PRO v2.0, v1.3, v1.2 | 12-pin 0.5 mm FFC, dongle on the far end |
| v1.1, v1.0, v0.4 | 6-pin 1.25 mm JST header, on the board |
| v0.3 | Its own separate VGA breakout board |

The JST header arrived with **v0.4 (2024-07-16)**, which was the first fully integrated single-board revision, and it carries the same five video signals plus ground in six pins. There is no ground interleave and no power pin, because nothing on the far end needed either: a VGA cable was the only thing it ever drove.

> [!NOTE]
> The two interfaces are not interchangeable, and the pin counts alone make that clear. An FFC dongle needs an FFC-equipped board, so HDMI or SCART out of a v1.1 or earlier board means changing the board.

## Related

* [[VGA Dongle]] - the default output, and a passive one
* [[Digital AV Dongle]] - HDMI, with audio and a 5V rail
* [[SCART AV Dongle]] - SCART RGBs, and the dongle that gets detected
* [[F18A to PICO9918 Dongle Adapter]] - drives these dongles from an F18A MkI instead
* [[TI-99 4A No-Cut Mod]] - routes a dongle out of a TI-99/4A without cutting the case
* [Hardware Setup](Hardware-Setup#ffc-connector) - fitting the cable, and which way up
* [[Display Output]] - how the driver is chosen, and changing it safely
* [[Hardware]] - board revisions and what each one changed
* [[Schematics]] - component-level schematics
