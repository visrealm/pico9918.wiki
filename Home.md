A drop-in replacement for the classic **TMS9918A Video Display Processor (VDP)** powered by the Raspberry Pi Pico (RP2040/RP2350) microcontroller.

![The PICO9918 PRO, with the Digital A/V dongle on its FFC cable](images/pico9918pro_800_1.jpg)

The PICO9918 replaces the [TMS9918A, TMS9918, TMS9928A, TMS9929A and compatible VDPs](TMS9918-Family) found in dozens of retro computers and game consoles from the late 1970s through the 1980s. The TMS9918A emulation is handled by the [vrEmuTms9918 library](https://github.com/visrealm/vrEmuTms9918), included as a submodule.

## Key Features

* Drop-in 40-pin DIP replacement - no host modifications required for most systems
* **VGA output** - 640x480 @ 60Hz, 12-bit RGB (4096 colors)
* **Digital A/V (HDMI) output** via optional [Digital AV Dongle](Digital-AV-(HDMI)-Dongle)
* **SCART RGBs output** - PAL 576i or NTSC 480i
* **F18A compatibility** - Enhanced VDP features including TMS9900 GPU emulation
* Configurable clock rate (252 / 302.4 / 352 MHz), scanlines, sprite limits, palettes and [[Diagnostic Overlays]]
* Native [[Configurator]] ROMs for TI-99/4A, ColecoVision and MSX
* [Web-based configurator](https://visrealm.github.io/pico9918/config/index.html) for all devices
* Dual-core architecture: Core 1 for the host bus interface and scanline rendering, Core 0 for the F18A GPU, flash and configuration
* PIO-driven hardware-timed bus interface and clock generation
* Flash-based persistent configuration (survives firmware updates)
* Tested and confirmed working on 40+ retro systems

## Wiki Contents

### Getting Started
* **[[Getting Started]]** - The order to do things in, and the one step that has to happen before the board goes in the socket
* **[[Troubleshooting]]** - Symptom-first index: no video, host won't boot, wrong colour, flicker, failed updates
* **[[Firmware]]** - Installation, updates, output modes and F18A compatibility
* **[[Firmware Version History]]** - Every firmware release, and which version each setting arrived in
* **[[V9938 Emulation]]** - The V9938 base coming in firmware v2.0.0: modes, MODE1 wiring and detection
* **[[Display Output]]** - How VGA vs SCART is chosen, and changing it without losing your picture
* **[[Configurator]]** - Native and web-based configuration tools
* **[[Configurator Technical Reference]]** - configuration byte layout and ROM internals
* **[[Diagnostic Overlays]]** - On-screen debugging and performance information

### Hardware
* **[[Hardware]]** - Hardware variants and PCB revision history
* **[[Hardware Setup]]** - FFC connector, jumpers and pin configuration
* **[[Schematics]]** - Component-level schematics for the PRO v2.0 board
* **[[Dongles]]** - Choosing an output dongle, the 12-pin FFC pinout, and the JST header that came before it
  * **[[VGA Dongle]]** - The default output: DE-15 VGA on the FFC interface
  * **[Digital AV (HDMI) Dongle](Digital-AV-(HDMI)-Dongle)** - HDMI dongle for video and audio output
  * **[SCART RGB AV Dongle](SCART-RGB-AV-Dongle)** - SCART RGB dongle with Sega 10-pin Mini-DIN output
  * **[[F18A to PICO9918 Dongle Adapter]]** - Drives these dongles from an F18A MkI instead of a PICO9918
  * **[TI-99/4A No-Cut Mod](TI‐99∕4A-No‐Cut-Mod)** - Routes a dongle out of a TI-99/4A without cutting the case

### Supported Devices
* **[[Supported Devices]]** - Overview of all compatible systems
* **[[ColecoVision]]** - ColecoVision, Coleco ADAM, CV-NUC+, Dina
* **[Texas Instruments TI-99](Texas-Instruments-TI‐99)** - TI-99/4, TI-99/4A, TI-99/4QI, TI-99/22
* **[[MSX]]** - Casio, Gradiente, National, Sharp, Sony, Toshiba, Yamaha MSX systems
  * **[Casio MX-10](Casio-MX‐10)** - soldered TMS9118, needs TMS9118 device mode
  * **[Spectravideo SVI-728](Spectravideo-SVI‐728)** - TMS9129, needs TMS912x device mode
* **[Sega SG-1000](Sega-SG‐1000)** - SG-1000, SG-1000 II, SC-3000
* **[[NABU Personal Computer]]**
* **[[Memotech MTX]]**
* **[[Sord M5]]**
* **[[Tomy Tutor]]** - Tomy Pyuuta, Tomy Tutor, Pyuuta Jr
* **[[CreatiVision]]** - VTech CreatiVision, Dick Smith Wizzard
* **[[Powertran Cortex]]**
* **[[Homebrew Projects]]** - HBC-56, TM990, Z80-Retro, Z80Ardu

### Development
* **[[Building from Source]]** - Build instructions for firmware and configurator
* **[[Firmware Architecture]]** - Technical internals, PIO, DMA, memory layout
* **[[Firmware Testing]]** - The `test/` tree: SWD harness, benchmark ROM, bus test-bed, board QC
* **[[F18A Programmers Reference]]** - F18A enhanced registers, ECM, GPU, palette RAM
* **[[PICO9918 Programmers Reference]]** - PICO9918-only registers and extensions

### Reference
* **[[TMS9918 Family]]** - TMS9918A, TMS9918, TMS9928A, TMS9929A and compatible VDPs
* **[[SCART Output Reference]]** - PAL/NTSC timing and voltage specifications
* **[[Host Bus Timing]]** - read and write cycle timing against the TMS9918A datasheet
* **[[Performance and Timing]]** - the per-scanline budget, clock presets, sprite limits and board tiers

## Purchasing

Fully assembled and tested PICO9918 PROs are available from:

* [Lectronz](https://lectronz.com/stores/visrealm) - all regions, best choice for the EU. Also stocks the [Digital AV Dongle](Digital-AV-(HDMI)-Dongle), VGA dongle and no-cut kits
* [Tindie](https://www.tindie.com/search/?q=PICO9918)
* [ArcadeShopper](https://www.arcadeshopper.com/wp/store/#!/~/search/keyword=*PICO9918*) (North America)

## Discussion

For the latest news and discussion, follow the [AtariAge thread](https://forums.atariage.com/topic/367656-introducing-the-pico9918-a-tms9918a-drop-in-replacement-powered-by-a-pi-pico/).

## Videos

| Video | Description |
|-------|-------------|
| [![It freaking works!](https://img.visualrealmsoftware.com/youtube/thumb/Ri09dCjWxGE)](https://youtu.be/Ri09dCjWxGE) | First successful boot on a TI-99/4A |
| [![Don't mess with Texas!](https://img.visualrealmsoftware.com/youtube/thumb/ljNRFKbOGJs)](https://youtu.be/ljNRFKbOGJs) | Early prototype demo |
| [![80 column mode](https://img.visualrealmsoftware.com/youtube/thumb/qdCapu0CVJ8)](https://youtu.be/qdCapu0CVJ8) | 80 column mode test |
| [![v0.4 prototype](https://img.visualrealmsoftware.com/youtube/thumb/KSbJnAwclQw)](https://youtu.be/KSbJnAwclQw) | v0.4 integrated RP2040 single board |
| [![F18A mode](https://img.visualrealmsoftware.com/youtube/thumb/TabTIPL1xQY)](https://youtu.be/TabTIPL1xQY) | F18A compatibility mode demo |
| [![Configurator](https://img.visualrealmsoftware.com/youtube/thumb/PBArYupT9qM)](https://youtu.be/PBArYupT9qM?t=9) | PICO9918 Configurator on ColecoVision |

## Licensing

* **Firmware**: [MIT License](https://github.com/visrealm/pico9918/blob/main/LICENSE_FIRMWARE.md)
* **Hardware**: [CERN-OHL-S v2](https://github.com/visrealm/pico9918/blob/main/LICENSE_HARDWARE.md) (Open Hardware Licence - Strongly Reciprocal)

## Thanks

Special thanks to [JasonACT (AtariAge)](https://forums.atariage.com/profile/82586-jasonact/) for hand-crafting the F18A mode's on-board TMS9900 "GPU" in ARM assembly and providing other valuable input to the project.
