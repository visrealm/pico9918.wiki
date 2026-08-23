# VGA Dongle

The VGA dongle is the PICO9918's default video output. It is a passive adapter that breaks the board's 12-pin FFC video interface out to a standard DE-15 VGA connector, so any VGA monitor, capture device or upscaler can be driven directly. Nothing needs configuring: with the VGA dongle fitted the firmware boots straight into VGA mode.

![The PICO9918 VGA dongle, front and back - a DE-15 VGA socket on one side, the 12-pin FFC connector and PICO9918 silkscreen on the other](images/vga_dongle.jpg)

## Compatibility

The VGA dongle is compatible with all FFC-equipped PICO9918 boards:

* **PICO9918 PRO v2.0**
* **PICO9918 v1.3**
* **PICO9918 v1.2**

v1.2 is the revision that introduced the 12-pin FFC connector along with the separate VGA dongle PCB. On earlier integrated boards (v0.4 to v1.1) VGA comes off a 6-pin 1.25 mm JST header on the board itself, and v0.3 has its own VGA breakout PCB, so the dongle does not apply to either.

This is the standard VGA output dongle for the PICO9918. Stock varies by seller. Check [Lectronz](https://lectronz.com/stores/visrealm), [Tindie](https://www.tindie.com/search/?q=PICO9918) and [ArcadeShopper](https://www.arcadeshopper.com/wp/store/#!/~/search/keyword=*PICO9918*), the same three outlets that carry the boards.

## Connection

The dongle connects to the PICO9918 via a **12-pin 0.5 mm pitch FFC cable**: the same cable used by the [[Digital AV Dongle]] and the [[SCART AV Dongle]], so one cable serves whichever dongle you have fitted.

See [Hardware Setup](Hardware-Setup#ffc-connector) for step-by-step cable connection instructions.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/pico9918-vga-dongle-wiring-dark.png">
  <img alt="The VGA dongle's entire connection: one 12-way FFC ribbon from the PICO9918's socket to the dongle's, with no audio lead and no power, because the dongle is passive" src="images/pico9918-vga-dongle-wiring.png">
</picture>

There are no active parts on the dongle. Its entire bill of materials is the FFC connector and the DE-15 socket, and its schematic runs `RED`, `GREEN`, `BLUE`, `HSYNC`, `VSYNC` and ground straight through between the two. The 12-bit RGB resistor DAC that produces the analog video levels lives on the PICO9918 mainboard, not on the dongle.

> [!IMPORTANT]
> Leave the configurator's **Output → Driver** setting on **Auto** when using the VGA dongle. Because the dongle keeps HSYNC and VSYNC as separate nets, boot-time dongle detection correctly reports "no SCART dongle" and selects the VGA driver. Forcing **SCART** instead produces interlaced RGBs timing that a VGA monitor will not display. See [[Display Output]] for how that is detected and how to recover a blank screen.

## Output Format

| Property | Value |
|----------|-------|
| Resolution | 640x480 @ 60 Hz progressive |
| Pixel clock | 25.175 MHz |
| Line total | 800 pixels (640 display + 16 front porch + 96 sync + 48 back porch) |
| Frame total | 525 lines (480 display + 10 front porch + 2 sync + 33 back porch) |
| Sync polarity | HSYNC and VSYNC both active low |
| Color depth | 12-bit RGB (4 bits per channel, 4096 colors) |
| Connector | DE-15 (HD-15) female |

640x480 @ 60 Hz is the only VGA timing the firmware offers today: the configurator's **VGA/HDMI mode** setting has a single option, `480p60`. The [[Digital AV Dongle]] runs from the same timing and the same setting.

## Related

* [[Dongles]]: all three dongles compared, and the FFC pinout they share
* [[Display Output]]: how the output driver is chosen at boot, and how to change it without losing your picture
* [[Hardware Setup]]: FFC connector and cable routing
* [[Digital AV Dongle]]: HDMI alternative on the same FFC interface
* [[SCART AV Dongle]]: RGBs alternative on the same FFC interface
* [Video Output Modes](Firmware#video-output-modes): all three output paths in the firmware
