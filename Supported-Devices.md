The PICO9918 is a drop-in replacement for the TMS9918A family of Video Display Processors. It is compatible with any system that uses a TMS9918A, TMS9918, TMS9928A, TMS9929A or compatible VDP in a standard 40-pin DIP socket.

The following devices have been tested and confirmed to work. Each device family has its own wiki page with detailed compatibility notes, installation tips, and configurator support information.

## Game Consoles

| Device | VDP | Configurator | Page |
|--------|-----|-------------|------|
| ColecoVision (+ ADAM, CV-NUC+, Dina) | TMS9928A | Full (with firmware update) | [[ColecoVision]] |
| Sega SG-1000 / SC-3000 | TMS9918A | Lite (settings only) | [Sega SG-1000](Sega-SG‐1000) |
| Sega SG-1000 II | TMS9918A | Lite (settings only) | [Sega SG-1000](Sega-SG‐1000) |
| VTech CreatiVision / Dick Smith Wizzard | [TMS9929A](TMS9918-Family#tms9929a) | Planned (v1.2.1) | [[CreatiVision]] |
| Tomy Pyuuta / Tomy Tutor / Pyuuta Jr | [TMS9918A](TMS9918-Family#tms9918a) | - | [[Tomy Tutor]] |

## Personal Computers

| Device | VDP | Configurator | Page |
|--------|-----|-------------|------|
| Texas Instruments TI-99/4, 4A, 4QI | TMS9918A / TMS9928A | Full (with firmware update) | [Texas Instruments TI-99](Texas-Instruments-TI‐99) |
| MSX (12+ models tested) | TMS9918A / TMS9928A | Full (with firmware update) | [[MSX]] |
| NABU Personal Computer | TMS9918A | Lite (settings only) | [[NABU Personal Computer]] |
| Memotech MTX500 | TMS9929A | - | [[Memotech MTX]] |
| Sord M5 | TMS9918A | - | [[Sord M5]] |
| Powertran Cortex | [TMS9929A](TMS9918-Family#tms9929a) | - | [[Powertran Cortex]] |

## Homebrew Projects

| Device | VDP | Page |
|--------|-----|------|
| Troy Schrapel's HBC-56 | TMS9918A | [[Homebrew Projects]] |
| Stuart Connor's TM990 | TMS9918A | [[Homebrew Projects]] |
| John Winans' Z80-Retro | TMS9918A | [[Homebrew Projects]] |
| Martin's Z80Ardu | TMS9918A | [[Homebrew Projects]] |

## Configurator Support Tiers

The PICO9918 [[Configurator]] is available in different tiers depending on the platform:

| Tier | Features | Platforms |
|------|----------|-----------|
| **Full** | Configuration + firmware updates via ROM | TI-99/4A, ColecoVision, MSX |
| **Lite** | Configuration only (no firmware update) | SG-1000, NABU |
| **Web only** | Via [web configurator](https://visrealm.github.io/pico9918/config/index.html) | All other devices |

> [!NOTE]
> A lite configurator for the [[CreatiVision]] is planned for firmware **v1.2.1**; it does not ship yet. Until then, use the web configurator over USB.

## Unsupported Devices

So far, there aren't any known incompatible devices.

## VDP Variants

The PICO9918 replaces every part in the family: TMS9918, TMS9918A, TMS9928A, TMS9929A, TMS9118, TMS9128 and TMS9129. All of them share the same 40-pin DIP pinout and are register-compatible, and the PICO9918 outputs VGA (or SCART/HDMI via dongles) whichever one it replaces. See [Chip Variants](TMS9918-Family#chip-variants) for how they differ.

> [!IMPORTANT]
> The TMS9118, TMS9128 and TMS9129 put their clock outputs on different pins from the TMS9918A. Replacing one of those needs a matching [device mode](TMS9918-Family#device-mode-configuration) set over USB before installation, or the [CPU and GRM jumpers](Hardware-Setup#cpu-and-grm-jumpers) reconfigured.

> [!IMPORTANT]
> On every machine in this list, the host's own video output stops working once the PICO9918 is fitted - the PICO9918 produces neither composite nor Y/R-Y/B-Y on the socket. Video comes out of the PICO9918's own VGA, HDMI or SCART output instead. See [Video Output](TMS9918-Family#video-output).

---

If you have tested the PICO9918 on any other device, please let us know via the [AtariAge thread](https://forums.atariage.com/topic/367656-introducing-the-pico9918-a-tms9918a-drop-in-replacement-powered-by-a-pi-pico/) and we'll update this list.
