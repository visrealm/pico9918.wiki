The PICO9918 is compatible with modern homebrew computers that use the [TMS9918A](TMS9918-Family#tms9918a) VDP. These projects demonstrate that the TMS9918A (and by extension the PICO9918) remains a popular choice for new retro-style computer designs.

## Tested Homebrew Systems

### HBC-56

* **Designer**: Troy Schrapel
* **CPU**: W65C02S (6502)
* **Link**: [github.com/visrealm/hbc-56](https://github.com/visrealm/hbc-56)

The HBC-56 (Home Brew Computer - 56) is a 6502-based homebrew computer designed by the PICO9918 creator. It uses a TMS9918A for video output and was one of the primary development platforms for the PICO9918.

### MECB
* **Designer**: Digicool Things
* **CPU**: Various
* **Link**: [https://digicoolthings.com/minimalist-europe-card-bus-mecb](https://digicoolthings.com/minimalist-europe-card-bus-mecb)

Backplane system using the Europe Card Bus (ECB) is a Retro CPU Bus standard from the late 1970’s / early 1980’s. The “Minimalist Europe Card Bus” (as Greg has called it), is a Retro 8-bit CPU Bus and PCB design standard that he decided to define & document

### TM990

* **Designer**: Stuart Connor
* **CPU**: TMS9900
* **Link**: [stuartconner.me.uk/tm990/tm990.htm](http://www.stuartconner.me.uk/tm990/tm990.htm)

The TM990 is a recreation of the Texas Instruments TM990/189 University Board, using a TMS9900 CPU and TMS9918A VDP.

### Z80-Retro

* **Designer**: John Winans
* **CPU**: Z80
* **Link**: [github.com/Z80-Retro](https://github.com/Z80-Retro)

A modern Z80-based retro computer project using the TMS9918A for video output.

### Z80Ardu

* **Designer**: Martin
* **CPU**: Z80
* **Link**: [dev-tronic.de](https://www.dev-tronic.de/?p=74)

An Arduino-compatible Z80 computer with TMS9918A video output.

## Using the PICO9918 in Your Own Design

The PICO9918 can serve as a VDP in any new design that follows the standard TMS9918A bus interface. The key signals are:

| Pin | Signal | Direction | Description |
|-----|--------|-----------|-------------|
| 13 | MODE | Input | 0 = data, 1 = register/status |
| 14 | /CSW | Input | Chip select write (active low) |
| 15 | /CSR | Input | Chip select read (active low) |
| 16 | /INT | Output | Interrupt (active low, active on VSYNC) |
| 17-24 | CD0-CD7 | Bidirectional | 8-bit data bus |
| 34 | /RESET | Input | Reset (active low) |
| 37 | GROMCLK | Output | ~447 kHz clock (crystal / 24) |
| 38 | CPUCLK | Output | ~3.58 MHz clock (crystal / 3) |

The PICO9918 additionally provides the **MDE1** pin (MODE1, used by the [[V9938 Emulation]] in firmware v2.0.0 for ports 2 and 3) and has the VGA/FFC connector for video output.

## Configurator

There are no native configurator ROMs for homebrew projects. Use the [web-based configurator](https://visrealm.github.io/pico9918/config/index.html) to generate configuration and firmware update UF2 files.

## Related

* [[Host Bus Timing]]: read and write cycle timing for your own bus design
* [[TMS9918 Family]]: pinouts and the clock outputs per variant
* [[Hardware]]: board revisions, connectors and buffer topology
* [[PICO9918 Programmers Reference]]: register and VRAM behaviour
