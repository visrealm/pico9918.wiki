The PICO9918 is fully compatible with the Texas Instruments TI-99 family. The TI-99 was the original home of the [TMS9918A](TMS9918-Family#tms9918a) VDP, and the PICO9918 provides the most complete compatibility with this platform, including F18A enhanced features and the TMS9900 GPU.

## Compatible Models

* [Texas Instruments TI-99/4](https://en.wikipedia.org/wiki/TI-99/4) - Original model (TMS9918 VDP)
* [Texas Instruments TI-99/4A](https://en.wikipedia.org/wiki/TI-99/4A) - Most common model (TMS9918A VDP)
* [Texas Instruments TI-99/4QI](http://www.mainbyte.com/ti99/computers/ti99qi.html) - Quiet version
* [Dan Werner TI-99/22](https://github.com/danwerner21/TI99_22) - Modern homebrew TI-99

## Installation

The PICO9918 replaces the TMS9918A (or TMS9918 in the TI-99/4) in its 40-pin DIP socket. On the TI-99/4A, the VDP is located on the main board.

1. Power off and open the TI-99
2. Carefully remove the existing TMS9918A from its socket
3. Insert the PICO9918 in the same orientation (pin 1 aligned)
4. Connect the VGA dongle, [Digital AV Dongle](Digital-AV-(HDMI)-Dongle), or SCART cable
5. Close the console and power on

### TI-99/4

![PICO9918 installed in a TI-99/4](images/ti99-4-1-guidry.jpg)
*Image credit: Jon Guidry*

### GROMCLK and CPUCLK

The TI-99/4A relies on the VDP to provide clock signals used by other components on the mainboard:

| Signal | Frequency | Purpose |
|--------|-----------|---------|
| **GROMCLK** | ~447 kHz (crystal / 24) | Clocks the GROM chips (graphics ROM) |
| **CPUCLK** | ~3.58 MHz (crystal / 3) | Clocks the TMS9919 sound chip (and optionally GROMs) |

The TMS9900 CPU itself is **not** clocked by the VDP. It receives its clock from the TIM9904 clock generator, which has its own crystal oscillator. The name "CPUCLK" is a misnomer inherited from the TMS9918A datasheet.

The PICO9918 generates both GROMCLK and CPUCLK using dedicated PIO state machines, derived from the standard TMS9918A crystal frequency of **10,738,635 Hz**. GROMCLK is essential: without it, the GROMs cannot be read and the TI-99 will not boot.

### No-Cut Mod

For a non-destructive installation that preserves the original A/V connector while adding PICO9918 output, see [TI-99/4A No-Cut Mod](TI‐99∕4A-No‐Cut-Mod).

![No-cut mod installed on TI-99/4A](images/nocut-ti99-installed-enclosure.jpg)

## HDMI Dongle Audio Wiring

The [Digital AV Dongle](Digital-AV-(HDMI)-Dongle) has two audio wires that need to be connected to the TI-99/4A mainboard to pass the computer's audio through to the HDMI output. Without this connection, the HDMI output will have video only.

The image below highlights several possible connection points on the TI-99/4A mainboard near the audio jack. You can choose either of the highlighted **AUDIO-IN** pads for the audio signal, and either of the highlighted **GROUND** pads for the ground connection.

![TI-99/4A mainboard audio connection points](images/ti99_audio.jpg)

## F18A Software on the TI-99

The F18A was built for the TI-99, so this is the platform with real software behind the PICO9918's [F18A compatibility](Firmware#f18a-compatibility), and the only one where the on-board TMS9900 GPU is running code written for the machine's own instruction set rather than as a curiosity.

[![PICO9918 F18A mode demo](https://img.visualrealmsoftware.com/youtube/thumb/TabTIPL1xQY)](https://youtu.be/TabTIPL1xQY)

## Configurator

The TI-99/4A has **full configurator** support (`.bin`, 8KB banks), including firmware updates. Pre-built ROMs are available from the [Releases](https://github.com/visrealm/pico9918/releases) page. See [[Configurator]] for details.

> [!IMPORTANT]
> The configurator ROM requires a **32KB Memory Expansion**. It can be loaded via flash cartridge, FinalGROM, or any other cartridge loading method.

## Technical Notes

* The TI-99 uses memory-mapped VDP access at addresses `>8800` (read data), `>8802` (read status), `>8C00` (write data), `>8C02` (write register/address)
* The TMS9900 CPU is a 16-bit processor with word-aligned memory access
* The PICO9918 provides GROMCLK (essential for GROM access) and CPUCLK (used by the TMS9919 sound chip). The TMS9900 CPU clock comes from the TIM9904, not the VDP

## Related

* [TI-99/4A No-Cut Mod](TI‐99∕4A-No‐Cut-Mod): reversible installation with no case modification
* [Digital AV Dongle](Digital-AV-(HDMI)-Dongle): HDMI output, including the audio wiring for this machine
* [[F18A Programmers Reference]]: the enhanced registers, GPU and 80-column mode
* [[Hardware Setup]]: FFC cable, CPU and GRM jumpers
* [[Configurator]]: the TI-99/4A ROM and the web configurator
