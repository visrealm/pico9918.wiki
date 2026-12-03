There are three main variants of the PICO9918 hardware. Schematics and Gerbers for all working revisions are available in the [pcb/](https://github.com/visrealm/pico9918/tree/main/pcb) directory of the repository. The PRO v2.0 schematic is also redrawn sheet by sheet in [[Schematics]].

## Hardware Variants

### PRO v2.x (RP2350)

The latest version, powered by the more powerful RP2350 (RP2354A with integrated flash). This hardware upgrade leaves room for additional VRAM and display modes: under the [[V9938 Emulation]] in firmware v2.0.0 (in development), the PRO also carries the V9938's 64 KB expansion RAM.

![PICO9918 PRO v2.0](images/pico9918pro_800_1.jpg)

This is the version currently available pre-assembled from [Lectronz](https://lectronz.com/stores/visrealm), [Tindie](https://www.tindie.com/search/?q=PICO9918) and [ArcadeShopper](https://www.arcadeshopper.com/wp/store/#!/~/search/keyword=*PICO9918*).

### v1.x (RP2040 Integrated)

From v0.4 onward, the RP2040 is integrated directly onto the PICO9918 PCB, making for a much smaller form factor. These revisions have many small (0402) components and can be challenging to build by hand.

![PICO9918 v1.2, component side](images/pico9918_v1_2_sm.jpg)

![PICO9918 v1.2, showing the 40-pin header side and the 12-pin FFC connector](images/pico9918_v1_2_top_sm.jpg)

### v0.3 (DIY Piggybacked Pi Pico)

v0.3 is relatively cheap and easy to build. This version uses an external Pi Pico USB-C module piggy-backed onto the PICO9918 PCB. Recommended for DIY projects.

![PICO9918 v0.3](images/pico9918_v0_3_sm.jpg)

The [v0.3 board is also available as a PCBWay Project](https://www.pcbway.com/project/shareproject/PICO9918_Drop_in_replacement_for_the_classic_TMS9918A_family_of_VDPs_fc11359a.html).

> [!NOTE]
> Because GROMCLK and CPUCLK use GPIO23 and GPIO29, a genuine Raspberry Pi Pico can't be used with v0.3. It is designed for the DWEII RP2040 USB-C module, which exposes those additional GPIOs.

---

## Block Diagrams

How the pieces fit together on the two current revisions. Signals are drawn as groups rather than individual lines, and the two diagrams share a layout so the differences line up.

Both are SVG - click either one to open it full size (ctrl-click or middle-click for a new tab). For the v2.0 circuit at component level rather than block level, see [[Schematics]].

### v1.3 (RP2040)

[![PICO9918 v1.3 block diagram](images/pico9918-block-v1-3.svg)](images/pico9918-block-v1-3.svg)

### PRO v2.0 (RP2350)

[![PICO9918 PRO v2.0 block diagram](images/pico9918-block-v2-0.svg)](images/pico9918-block-v2-0.svg)

### What changes between them

| | v1.3 | PRO v2.0 |
|---|---|---|
| MCU | RP2040, 2 PIO blocks | RP2354A, 3 PIO blocks |
| Flash | W25Q16, external QSPI | 2MB on-die |
| Data path | two hops: U5 then U4 | one hop: U5 |
| Buffer next to the MCU | U4, 74LVC245A on 3V3 | U5, 74HC245 on 5V0 |
| AV output | 12-pin FPC plus a 6-pin header | 12-pin FPC |

AV output on both is 4-bit RGB per channel from a resistor ladder, plus HSYNC and VSYNC.

Everything else is common. U6, U9 and the power chain are wired the same way on both boards, and the `/CSR` delay chain through U6 is identical - which is why MODE and strobe timing is bit-for-bit the same on the two revisions. See [[Host Bus Timing]] for what that means cycle by cycle.

The one asymmetry worth knowing about is the buffer adjacent to the MCU. On v1.3 that is U4, a 74LVC245A running on 3V3. On v2.0 that stage is gone and U5 - a 74HC245 running on 5V0 - lands directly on the RP2354A.

### `/BOE` and reset behaviour

`/BOE` is the output enable for the data buffers. It is generated on the board by U9 from the host's `RST` line rather than driven by the MCU, and it is active whenever the host is not in reset. During reset the data buffers and `/INT` stop driving, and R29 and R30 hold both lines high.

The two clock channels are not gated this way - `1OE` and `2OE` are tied to +5V0 - so GROMCLK and CPUCLK keep running even while the host is held in reset. This is what the 74AHC126 was chosen for; earlier boards used a 74HC08, which could not release the data and interrupt lines.

`/BOE` is a reset-time control only. The one per-cycle bus control is U5's `DIR`, which is wired to `/CSR_L`.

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
* Replaced 74HC08 with a 74AHC126 to make data and interrupt lines float on reset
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
