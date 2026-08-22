# SCART RGB A/V Dongle

The SCART RGB A/V dongle provides RGB video and audio output directly to any SCART-compatible display. It connects to the PICO9918 via the FFC connector available on v1.2+ boards.

![SCART RGB A/V dongle](images/scart_with_audio.jpg)

When fitted, the SCART dongle is automatically detected by the PICO9918 and outputs a clean RGB PAL 576i @ 50 Hz signal by default. NTSC 480i @ 60 Hz output is also supported — see [[SCART Output Reference]] for timing details and build flags.

The auto-detection only occurs on first power-up. If the dongle is swapped while the PICO9918 is powered, the output signals will not change.

> [!IMPORTANT]
> Requires PICO9918 firmware v1.2.0 or newer - that is the release which added the SCART mode setting.

## Compatibility

The SCART RGB A/V dongle is compatible with all FFC-equipped PICO9918 boards:

* **PICO9918 PRO v2.0**
* **PICO9918 v1.3**
* **PICO9918 v1.2**

## What's in the Kit

* PICO9918 SCART RGB A/V dongle
* 2-pin audio lead + header

An FFC cable and the SCART cable itself are **not** included — see below.

## Connection

### FFC Cable

The dongle connects to the PICO9918 via a 12-pin 0.5 mm pitch FFC cable (same cable used by the [[Digital AV Dongle]] and VGA dongle). If you already have one fitted, it can be reused. FFC cables are available as an option when purchasing.

See [Hardware Setup](Hardware-Setup#ffc-connector) for detailed cable connection instructions.

## Audio Wiring

The dongle includes a 2-pin JST lead which carries mono audio from the host system's mainboard through to the SCART output. The matching 2-pin header is included for soldering to the host board.

| System | Wiring Guide |
|--------|-------------|
| **TI-99/4A** | [HDMI Dongle Audio Wiring](Texas-Instruments-TI-99#hdmi-dongle-audio-wiring) (same audio tap point as the HDMI dongle) |

If the audio lead is left disconnected the video signal still works normally; only the audio pins on the SCART connector will be silent.

## Sega 10-Pin Mini-DIN Pinout

The dongle's Mini-DIN output follows the standard Sega Saturn RGB SCART pinout. The diagram below shows the wiring used by a typical Saturn → SCART cable (view looking at the rear of the console into the connector):

> [!CAUTION]
> This table is transcribed from a third-party Saturn cable diagram, not from the PICO9918 SCART dongle's own schematic, and the two disagree on which pins carry +5 V and ground. **Verify against `pcb/scart/pico9918_scart_v1_3.pdf` and your own cable with a multimeter before wiring anything** - getting these two pins the wrong way round shorts 5 V to ground.

![Sega 10-pin Mini-DIN to SCART pinout](images/scart_pinout.jpg)

| Mini-DIN Pin | Signal | SCART Pin |
|--------------|--------|-----------|
| 1 | Audio Right | 2 |
| 2 | *(unused)* | — |
| 3 | Audio Left / Mono | 6 |
| 4 | Ground | 4 / 5 / 9 / 13 / 17 / 18 |
| 5 | +5V (RGB enable via 180 Ω to pin 16) | 16 |
| 6 | Red | 15 |
| 7 | Blue | 7 |
| 8 | Composite video (sync) | 20 |
| 9 | *(unused)* | — |
| 10 | Green | 11 |

Composite sync is driven on pin 8 (typically fed to SCART pin 20 via the cable). RGB blanking during sync and back porch is handled on-board by the dongle.

### SCART Cable

Video and audio exit the dongle via a **10-pin Mini-DIN socket** that matches the pinout used by the **Sega Saturn SCART cable**. These cables are readily available from retro gaming suppliers and online marketplaces.

<img src="images/sega-saturn-scart.jpg" alt="Sega Saturn SCART cable" width="400">

Plug the Mini-DIN end into the dongle and the SCART end into your display or upscaler.

## Installation

1. Fit an FFC cable between the PICO9918's FFC connector and the SCART dongle. See [Hardware Setup](Hardware-Setup#ffc-connector).
2. Solder the supplied 2-pin header to the audio tap point on your host system's mainboard and plug in the audio lead (optional — video works without this).
3. Connect a Sega Saturn SCART cable from the dongle's 10-pin Mini-DIN socket to your SCART display or upscaler.
4. Power on. The PICO9918 will detect the dongle and switch to SCART RGBs output automatically.

## Output Format

| Region | Default Output |
|--------|---------------|
| PAL | 720×576i @ 50 Hz |
| NTSC | 720×480i @ 60 Hz |

Both modes are interlaced RGBs at a 13.5 MHz pixel clock. For full timing, voltage levels, sync pulse structure and build flags, see [[SCART Output Reference]].

## Related

* [[SCART Output Reference]] — PAL/NTSC timing and voltage specifications
* [[Digital AV Dongle]] — HDMI alternative
* [[Hardware Setup]] — FFC cable routing
