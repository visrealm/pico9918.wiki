# Hardware

There are three main variants of the PICO9918 hardware. Schematics and Gerbers for all working revisions are available in the [pcb/](https://github.com/visrealm/pico9918/tree/main/pcb) directory of the repository.

## Hardware Variants

### PRO v2.x (RP2350)

The latest version, powered by the more powerful RP2350 (RP2354A with integrated flash). This hardware upgrade enables additional VRAM and display modes in the future, including V9938 support.

![PICO9918 PRO v2.0](images/pico9918pro_800_1.jpg)

This is the version currently available pre-assembled from [Tindie](https://www.tindie.com/search/?q=PICO9918) and [ArcadeShopper](https://www.arcadeshopper.com/wp/store/#!/~/search/keyword=*PICO9918*).

### v1.x (RP2040 Integrated)

From v0.4 onward, the RP2040 is integrated directly onto the PICO9918 PCB, making for a much smaller form factor. These revisions have many small (0402) components and can be challenging to build by hand.

![PICO9918 v1.2](images/pico9918_v1_2_sm.jpg)

### v0.3 (DIY Piggybacked Pi Pico)

v0.3 is relatively cheap and easy to build. This version uses an external Pi Pico USB-C module piggy-backed onto the PICO9918 PCB. Recommended for DIY projects.

![PICO9918 v0.3](images/pico9918_v0_3_sm.jpg)

The [v0.3 board is also available as a PCBWay Project](https://www.pcbway.com/project/shareproject/PICO9918_Drop_in_replacement_for_the_classic_TMS9918A_family_of_VDPs_fc11359a.html).

> **Note:** Due to GROMCLK and CPUCLK using GPIO23 and GPIO29, a genuine Raspberry Pi Pico can't be used with v0.3. It is designed for the DWEII? RP2040 USB-C module which exposes these additional GPIOs.

---

## Revision History

### PRO v2.0 (2026-03-09)

* Switched from RP2040 to RP2354A (RP2350 with integrated flash)
* Removed Winbond 16mbit flash
* Switched from dual transceiver data I/O to single transceiver
* Additional power filtering to FFC interface to improve HDMI dongle power delivery
* Added optional BOOTSEL pin on FFC interface
* Many routing improvements

### v1.3 (2025-07-02)

* Added LM66200 dual perfect diode to allow connecting USB while installed
* Replaced 74HC08 with a 74ACT126 to make data and interrupt lines float on reset
* Data lines remain active slightly longer after /CSR goes high

### v1.2 (2024-11-26)

* Added 12-pin FFC connector with separate VGA dongle PCB

### v1.1 (2024-09-12)

* Removed reset button
* Default CPUCLK and GROMCLK jumper pads to closed
* Minor positioning adjustments of bottom-side resistors to clear header pins

### v1.0 (2024-08-01)

First version available for sale on Tindie and ArcadeShopper.

* Added reset button
* Moved CPUCLK and GROMCLK jumper pads to the top of the board
* Added SWD and SWC jumper pads to allow SWD debugging
* Flipped top labels and graphics so it doesn't look upside-down

### v0.4 (2024-07-16)

First fully-integrated single-board version with RP2040 directly on board. This version was never officially released.

* Removed piggy-backed Pi Pico module
* Added RP2040 and all of its dependencies
* Switched out resistor networks for discrete resistors
* Shrinkified the package
* Updated VGA connector to 6p 1.25mm JST

### v0.3 (2024-06-07)

First "public" version, powered by a piggy-backed USB-C Pi Pico module.

* Switched to use USB-C Pi Pico module instead of genuine Pi Pico
* Added CPUCLK and GROMCLK

#### v0.3 Notes

There are a number of 0 Ohm resistors (jumpers). You may need to omit the RST resistor. On some machines, the extra time is required to bootstrap the Pico.

### What happened to v0.1 and v0.2?

v0.1 was the only version that wasn't usable - the TMS9918A socket interface was 0.1" too narrow.

v0.2 was very usable and is the version used in the initial "It freaking works!" video. It isn't published because it lacked the GROMCLK and CPUCLK signals required for many systems. In the video, the GROMCLK signal is being provided by a second Pi Pico.
