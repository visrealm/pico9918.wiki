Every published PICO9918 firmware release, newest first, plus the version in development, and a table of which release each setting first appeared in. This is the firmware counterpart to [Hardware > Revision History](Hardware#revision-history) - board revisions and firmware versions advance independently and share no numbering.

All releases and their `.uf2` and configurator ROM downloads live on the [Releases](https://github.com/visrealm/pico9918/releases) page. See [[Firmware]] for how to install one.

## Which version am I running?

Four ways, in order of convenience:

* **The boot splash.** The logo that slides into the lower border at power-on has the version baked into it - `PICO9918 v1.2.1`. It holds for about three seconds. Builds made with `PICO9918_NO_SPLASH` have no splash at all.
* **The performance diagnostic overlay**, `FWVER` row - see [Diagnostic Overlays > Performance Overlay](Diagnostic-Overlays#performance-overlay). That row exists from v1.0.3 onwards.
* **The native configurator's info screen**, which prints `Firmware version` alongside the hardware and F18A versions. Present since the configurator itself, v1.0.1. See [Configurator > Native Configurator](Configurator#native-configurator).
* **Config bytes 2 and 3** if you are reading the device from host software: byte 2 packs major and minor as one nibble each, byte 3 holds the patch number. See [Configuration Byte Map](Configurator-Technical-Reference#configuration-byte-map).

From v1.3.0, a pre-release build says so in all four places: a **BETA 1** badge beside the splash logo, `1.3.0 B1` on the `FWVER` row, `BETA 1` after the version in the configurator, and the stage in config byte 7. A final release shows none of these.

The web configurator is not one of them. It always targets the newest firmware and displays *that* version, regardless of what the connected device is running.

> [!IMPORTANT]
> **The PRO's "v2.0" is a board revision, not a firmware version.** The PICO9918 PRO is hardware v2.0; the newest firmware release is **v1.2.1**, with v1.3.0 in beta. Firmware v2.0.0, which adds [[V9938 Emulation]], is in development and shares the number by coincidence: it is not tied to the PRO, and one universal `.uf2` still covers every board from v0.3 to PRO v2.0.

## Release History

### v2.0.0 (in development)

**Not released.** Nothing in this entry is downloadable yet, and details may change before release.

A second VDP underneath the F18A: the board can be a Yamaha V9938, the MSX2 VDP, instead of a TMS9918A. The V9938 is a separate firmware image; the standard image stays exactly as v1.3.0. See [[V9938 Emulation]] for the whole picture.

* The V9938 as a selectable base, with 128 KB of VRAM, or 192 KB on the PICO9918 PRO with the 64 KB expansion RAM
* GRAPHIC4 to GRAPHIC7 (SCREEN 5 to 8) in 192 or 212 lines, with vertical scroll, page select, page blinking and interlace with even/odd pages, woven into one 424-line picture on VGA
* TEXT2 with blinking, and the TMS9918A modes on the V9938's wider table addresses
* Sprite mode 2 in GRAPHIC3 to GRAPHIC7, the full command engine, palette writes through port 2 and indirect register writes through port 3, the line interrupt and status registers S#0 to S#9
* The F18A unlock still works with the V9938 selected, so F18A software and the configurator keep working
* A **Base VDP** row at the top of the native configurator's main menu, shown only when the firmware has the V9938
* An **F18A mode** setting, in both images: Block refuses the F18A unlock, so software that switches to F18A features whenever it finds them shows its standard mode. The configurator still reaches the board through a PICO9918 key; older configurators cannot. See [F18A Mode](PICO9918-Programmers-Reference#f18a-mode-pico9918)
* The configurator's Output menu becomes **Video**, and CRT scanlines and Scanline sprites move into it. Saving an output driver, VGA mode or SCART mode change now says a reboot is required, as a clock change already did
* Runs on every board. Ports 2 and 3 need a host that drives MODE1, and PCB v0.4 or later, since v0.3 carries GROMCLK on that pin. See [Known Limitations](V9938-Emulation#known-limitations)

### v1.3.0 (beta 1, 2026-11-21)

**In beta.** [v1.3.0 beta 1](https://github.com/visrealm/pico9918/releases/tag/v1.3.0-beta1) is on the Releases page as a pre-release; the final release is not out yet. The library inside it is published alongside as [pico9918-core v1.3.0 beta 1](https://github.com/visrealm/pico9918-core/releases/tag/v1.3.0-beta1).

The largest F18A release since F18A support arrived. Every display mode now runs through one shared tile pipeline instead of carrying its own special case, so features that existed in only some modes exist in all of them, and the shared path is faster than the per-mode code it replaced.

* Tile layer 2, horizontal and vertical scrolling, Enhanced Color Mode and position-based attributes in **every** display mode: Graphics II, Multicolor and 40-column text included, where before they reached only Graphics I and 80-column text
* 80-column text at eight bits a pixel on the **PICO9918 PRO**, which brings the tile palette select, ECM and the bitmap layer to TEXT80. Four bits a pixel cannot carry those, so it is a PRO capability; the RP2040 board keeps the packed 80-column line
* Scanline interrupts become an interrupt source of their own, enabled by R0 bit 4 and latched in status register 1 until the host reads it, instead of borrowing the frame flag and R1's interrupt enable
* Faster per-scanline rendering in every mode, faster GPU execution on both boards, and GPU block copies that no longer move a byte at a time
* A `RENDER` row on the [performance overlay](Diagnostic-Overlays#performance-overlay), giving the average per-scanline render time in microseconds beside the frame time, and a redrawn overlay font
* F18A behaviour fixes: the backdrop and 40-column text take the tile palette select; a locked device masks a register write above R7 to three bits and aliases it onto R0-R7 rather than ignoring it; SR0 reports a fifth-sprite number of 0 where there is no fifth sprite
* GPU fixes: DMA reads a width or height of 0 as 256, wraps a transfer that runs past the end of the 64 KB map, and clears only its trigger byte at 0x8008 when it finishes
* Layering and register fixes: ECM0 tile layer 2 covers sprites when R50 bit 0 is clear, a full-width opaque priority bitmap layer no longer hides tile layer 2, R50 bit 2 drives the simulated scanlines with the configurator setting as its power-on default, R30 holds five bits with 31 as no limit and 0 restoring the configured sprite limit, R7 resets to 0x1F, and the elapsed-time counter holds its count while stopped
* The resident GPU program image is dropped. It is an SPI flash command server, and there is no SPI flash here to serve, so four of its five handlers could never do anything and the fifth duplicated the DMA engine. No configurator ROM or released software used it
* The TMS9918A and F18A emulation is published as [pico9918-core](https://github.com/visrealm/pico9918-core), a library in its own right for emulator authors. The firmware builds the same code, so this changes nothing about the device
* Host bus fixes beyond v1.2.1: a brief HIGH on /CSR during a read no longer counts as a second read, and sustained back-to-back reads are faster
* More F18A fixes: status register 15 returns the value of the register a read-address write names
* The configurator ROM is sized to the firmware it carries

### v1.2.1 (2026-11-14)

A maintenance release for the host bus interface, addressing intermittent failures on specific machines, which also brings progressive SCART modes.

* SCART 288p @ 50 Hz and 240p @ 60 Hz, progressive modes beside 576i and 480i, in both configurators. These match the non-interlaced output of the original TMS9918A. CRT scanlines are no longer applied to SCART output
* Host bus fixes: the interface runs at the same rate on every clock preset, MODE is sampled at the /CSW edge and the sampled value is the one acted on, so a status read can no longer be handled as a data read, a /CSW glitch is rejected before a write cycle is accepted, and a read drives the data bus sooner
* A display or clock change waiting for confirmation survives a host reset, so the configurator can still confirm it
* F18A fixes: a status read leaves palette data-port mode, the position-based tile attribute address is corrected, and the bitmap layer's row stride and 14-bit address wrap match the F18A
* GPU fixes: `PIX` addresses the bitmap layer the way the F18A does, and `SLC` executes with an immediate shift count above 3. GPU execution on the PRO is faster
* Configurator ROMs can be built for a single board, carrying only the firmware for that board

### v1.2.0 (2026-07-12)

The first release with SCART RGB support out of the box.

* Correct SCART interlaced timing, and boot-time auto-detection of the [SCART AV Dongle](SCART-RGB-AV-Dongle)
* Output driver selection - Auto (default), VGA/HDMI or SCART - and a SCART display mode switch between PAL RGBs 576i @ 50 Hz and NTSC RGBs 480i @ 60 Hz
* Display and clock changes now go through a confirm-or-roll-back flow - the setting is applied on the next boot and reverts unless you re-open the configurator and confirm it
* Configurator refuses to run against firmware older than it supports, and offers the upgrade instead
* Minor GPU performance improvements, and build configuration moved to an optional local `pico9918_config.cmake`

### v1.1.1 (2026-04-18)

* Added **device mode** - matches the GROMCLK and CPUCLK pin behaviour to the specific TMS9918 family part being replaced, without cutting a jumper. Web configurator only. See [Device Mode Configuration](TMS9918-Family#device-mode-configuration)
* Fixed visual glitches on some machines in 48- and 60-row modes
* Added the EGA palette preset; fixed the web configurator's `.uf2` block count and TI-99 bank count rounding

### v1.1.0 (2026-04-03)

First release supporting the RP2350-based PICO9918 PRO.

* PICO9918 PRO (RP2350) support, with hardware detection and device info in the configurator
* One combined `.uf2` for both RP2040 and RP2350 boards - filenames lose the per-output suffix here (`pico9918-v1-1-0.uf2`)
* Configurator ROMs likewise carry firmware for both, so a single ROM updates either board
* First "lite" (settings-only) configurator ROMs, for the TI-99/4A, MSX and ColecoVision
* Interrupt timing fixed for better compatibility on some systems; diagnostics screen timeout extended to 15 seconds
* Fixed sprite collision firing when sprites moved off the right edge, and a multi-page glitch with the colour table at `0xX800`

### v1.0.3 (2026-02-15)

* 48- and 60-row modes (R0 bit `0x08`)
* Opaque sprites (SAT entry bit `0x10`, when global 16px sprites are enabled)
* Optional palette reset on the register reset command (write `0xC0` to `VR(0x32)`)
* Firmware and hardware versions added to the performance diagnostic overlay, and automatic overlays now disappear once the host enables the display
* TEXT80 rendering performance improvements; palette presets added to the configurator
* Fixes: T1-layer position-based attributes with multiple pages, v0.3 hardware detection, sprite Y-flip off-by-one, ECM sprites using base palette 0, and a debounced host bus interface

### v1.0.2 (2025-10-06)

* Fixed VRAM read/write 16 KB rollover (ColecoVision *Konami Ping Pong*), and improved host read performance (ColecoVision *Buck Rogers* Super Game corruption)
* SG-1000/SC-3000 configurator builds; macOS builds; CI builds for firmware and configurators

### v1.0.1 (2025-05-04)

The first unified firmware-plus-configurator release, tagged `v1.0.1a` and labelled beta at the time. This is where software configuration begins.

* Firmware updates and settings changes from the retro machine itself, via the native configurator
* Configurable scanlines, maximum sprites per scanline, clock speed, diagnostic overlays and default palette
* Auto-detects v0.3 / v0.4 / v1.0+ hardware and adapts, so one image fits all boards
* F18A compatibility mode enabled by default; configurator ROMs for TI-99/4A, ColecoVision and MSX, settings-only for NABU and SG-1000

There is no published v1.0.0. The settings table below stamps the first configurable settings as 1.0.0 because that was the in-development version they were written under; v1.0.1 is the first release anyone received them in.

### v0.4.x (2024-08 to 2025-03)

Pre-configurator firmware. These builds had no persistent settings, so options such as scanlines, SCART output and PCB revision were separate `.uf2` files chosen at download time. Upgrading from any v0.4.x build to 1.x requires flashing over USB - the configurator's own updater needs 1.0.0 or newer already on the device.

| Release | Date | Notes |
|---------|------|-------|
| v0.4.4 | 2025-03-30 | Fixed write-PIO timing on the CreatiVision and potentially other machines |
| v0.4.3 | 2024-10-19 | SCART RGBs NTSC 480i and PAL 576i builds; reverted the faster read PIO after MSX problems |
| v0.4.2 | 2024-10-09 | 80-column fixes; Pico SDK 2.0.0; more than 4 sprites per scanline by default |
| v0.4.1-f18a-preview1 | 2024-10-09 | **Pre-release.** First public F18A support: ECM tiles and sprites, second tile layer, bitmap layer, position-based attributes, TMS9900 GPU core |
| v0.4.1 | 2024-08-21 | Status register responsiveness; VGA scale multiplier fix |
| v0.4.0 | 2024-08-04 | First release for the integrated v0.4 board |

### v0.3.x (2024-06 to 2024-07)

The original piggy-backed Pi Pico releases, for the v0.3 board only. **v0.3.1** (2024-07-12) moved the host bus interface from GPIO interrupts to PIO - the change the whole design still rests on - and cut the binary to about 26 KB. **v0.3.0** (2024-06-25) was the first public firmware.

### Other unreleased work

Nothing here has shipped, and none of it is downloadable yet.

* Separately, and not a branch matter: the cycle tables on [[Host Bus Timing]] were derived from a development state that predates v1.2.0, and do not describe any release. That page says so at the top.

## Settings by First Version

Each configurable byte carries the version it was introduced in: `configFields[]` in `src/config.c`, and `pico9918_config_fields[]` in `core/src/pico9918_config.c` from v1.3.0, where the table moves into the emulation core. This is what the firmware uses to decide what to migrate, so it is the authoritative answer to "can my firmware do this?".

| Setting | Config byte | First version |
|---------|-------------|---------------|
| CRT scanline effect | 8 | 1.0.0 |
| Sprites per scanline (4 / 8 / 16 / 32) | 9 | 1.0.0 |
| Clock preset | 10 | 1.0.0 |
| Register diagnostic overlay | 17 | 1.0.0 |
| Performance diagnostic overlay | 18 | 1.0.0 |
| Palette diagnostic overlay | 19 | 1.0.0 |
| Address diagnostic overlay | 20 | 1.0.0 |
| Device mode (GROMCLK / CPUCLK behaviour) | 12 | 1.1.1 |
| SCART display mode (PAL 576i / NTSC 480i, and 288p / 240p from 1.2.1) | 11 | 1.2.0 |
| Output driver preference (Auto / VGA / SCART) | 13 | 1.2.0 |
| VGA mode | 14 | 1.2.0 |
| Base VDP (TMS9918A / V9938) | 15 | 1.3.0 |
| F18A mode (Allow / Block) | 22 | 2.0.0 |

The 16 custom palette entries (bytes 128-159) are not version-stamped - they are validated on their own terms and carry across every upgrade.

Byte 15 is claimed and stamped by v1.3.0, so a unit upgrading from any older release has it written fresh at the TMS9918A base rather than inheriting whatever was there. v1.3.0 and the standard v2.0.0 image never act on it. The v2.0.0 V9938 image is the first firmware that does, and the first whose configurator shows it; see [Selecting the Base](V9938-Emulation#selecting-the-base).

> [!NOTE]
> A setting newer than the firmware you upgraded *from* is written fresh at its default, not carried over. Coming from pre-v1.2.0, expect SCART mode, output driver preference and VGA mode to be at defaults; coming from pre-v1.1.1, device mode resets too. Everything older survives. See [Firmware Architecture > Configuration Storage](Firmware-Architecture#configuration-storage).

## Related

* [[Firmware]]: downloading, installing and updating firmware, and what each output mode does
* [Hardware > Revision History](Hardware#revision-history): the PCB revision history this page mirrors
* [[Configurator]]: the native and web configurators, and which settings each exposes
* [Configuration Byte Map](Configurator-Technical-Reference#configuration-byte-map): every config byte, its range and its meaning
* [Firmware Architecture > Configuration Storage](Firmware-Architecture#configuration-storage): flash layout, version stamping and the migration rule
* [Releases](https://github.com/visrealm/pico9918/releases): the downloads and full release notes for every version above
