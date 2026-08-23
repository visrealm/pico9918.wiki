# Digital A/V (HDMI) Dongle

The Digital A/V dongle provides video and audio output directly to any HDMI-compatible display. It connects to the PICO9918 via the FFC connector available on v1.2+ boards.

![Digital A/V dongle](images/digital_av_m.jpg)

## Compatibility

The Digital A/V dongle is fully compatible with all FFC-equipped PICO9918 boards:

* **PICO9918 PRO v2.0**
* **PICO9918 v1.3**
* **PICO9918 v1.2**

The dongle is available to purchase either with a new PICO9918 PRO or separately from [Tindie](https://www.tindie.com/search/?q=PICO9918) or [ArcadeShopper](https://www.arcadeshopper.com/wp/store/#!/~/search/keyword=*PICO9918*).

## Connection

The dongle connects via a 12-pin 0.5mm pitch FFC cable. See [Hardware Setup](Hardware-Setup#ffc-connector) for detailed cable connection instructions.

## Audio Wiring

The dongle has two audio wires that need to be connected to the host system's mainboard to pass audio through to the HDMI output.

Audio never travels over the FFC cable. The 12-way FFC carries video only (R, G, B, HSYNC, VSYNC, a ground comb and +5V), so the audio lead is a second, separate connection: it runs from a point on the host mainboard straight to the dongle's 2-pin `AUDIO` header, bypassing the PICO9918 altogether. On the dongle, the MS9288C encoder embeds it into the HDMI stream.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/pico9918-hdmi-dongle-audio-wiring-dark.png">
  <img alt="The 12-way FFC carries video only, so audio reaches the dongle on a separate 2-wire lead soldered to the host mainboard, bypassing the PICO9918; the MS9288C encoder then embeds it into the HDMI stream" src="images/pico9918-hdmi-dongle-audio-wiring.png">
</picture>

Without it, video still works normally and the HDMI output is simply silent.

| System | Wiring Guide |
|--------|-------------|
| **TI-99/4A** | [HDMI Dongle Audio Wiring](Texas-Instruments-TI-99#hdmi-dongle-audio-wiring) |

## PCB Design

The HDMI dongle PCB design files are available in the [`pcb/hdmi/`](https://github.com/visrealm/pico9918/tree/main/pcb/hdmi) directory of the repository.

A VGA dongle PCB is also available in [`pcb/vga/`](https://github.com/visrealm/pico9918/tree/main/pcb/vga) for users who prefer analog VGA output via the FFC connector.

## Related

* [[Dongles]]: all three dongles compared, and the FFC pinout they share
* [[VGA Dongle]]: the passive alternative on the same FFC interface
* [[SCART AV Dongle]]: RGBs alternative on the same FFC interface
* [Hardware Setup](Hardware-Setup#ffc-connector): fitting the FFC cable, and which way up
* [[Display Output]]: how the output driver is chosen at boot
* [[F18A to PICO9918 Dongle Adapter]]: driving this dongle from an F18A MkI
