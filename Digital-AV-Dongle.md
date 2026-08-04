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

The dongle connects via a 12-pin 0.5mm pitch FFC cable. See [[Hardware Setup#ffc-connector|Hardware Setup]] for detailed cable connection instructions.

## Audio Wiring

The dongle has two audio wires that need to be connected to the host system's mainboard to pass audio through to the HDMI output.

| System | Wiring Guide |
|--------|-------------|
| **TI-99/4A** | [[Texas Instruments TI-99#hdmi-dongle-audio-wiring|HDMI Dongle Audio Wiring]] |

## PCB Design

The HDMI dongle PCB design files are available in the [`pcb/hdmi/`](https://github.com/visrealm/pico9918/tree/main/pcb/hdmi) directory of the repository.

A VGA dongle PCB is also available in [`pcb/vga/`](https://github.com/visrealm/pico9918/tree/main/pcb/vga) for users who prefer analog VGA output via the FFC connector.
