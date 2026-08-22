# F18A to PICO9918 Dongle Adapter

The F18A to PICO9918 Dongle Adapter Kit allows you to connect an [F18A MkI](https://dnotq.io/f18a/f18a.html) VDP replacement to any PICO9918 VGA or HDMI output dongle, or a TI-99 4A No-Cut Mod.

![F18A to PICO9918 dongle adapter kit](images/f18a_adapter_kit1.jpg)

This adapter board is compatible with the **F18A MkI only** (the revision with a 22-pin FFC output cable).

## Compatibility

The adapter is compatible with the following PICO9918 accessories (not included):

* [VGA Dongle](https://lectronz.com/products/pico9918-vga-dongle)
* [HDMI AV Dongle (with audio)](https://lectronz.com/products/pico9918-hdmi-dongle): see [[Digital AV Dongle]]
* [No-cut Kit (TI-99/4A)](https://lectronz.com/products/pico9918-nocut-ti99): see [[TI-99 4A No-Cut Mod]]

## What's in the Kit

* 1x fully assembled F18A to PICO9918 Dongle Adapter PCB
* 1x 5V power lead (only required for the HDMI dongle)
* 1x 120mm (5") PICO9918 FFC cable

## Optional Accessories

* 200mm (8") PICO9918 FFC cable
* 300mm (12") PICO9918 FFC cable
* 200mm (8") F18A MkI FFC cable
* 300mm (12") F18A MkI FFC cable

## Board Overview

![F18A adapter connected between an F18A MkI board and a Digital AV (HDMI) dongle](images/f18a_adapter_hdmi.jpg)

The adapter has an FFC connector on each side:

* **F18A side**: connects to the F18A MkI's 22-pin FFC output cable.
* **PICO9918 side**: connects to a [PICO9918 FFC cable](Hardware-Setup#ffc-connector) (12-pin, 0.5mm pitch), which then plugs into your VGA dongle, HDMI dongle, or no-cut kit.

Two additional headers are broken out on the board:

| Header | Labels | Purpose |
|--------|--------|---------|
| HDMI power | `+5V` / `GND` | Connect the supplied 5V power lead here to power the HDMI dongle. Not required for the VGA dongle or no-cut kit. |
| F18A audio | `AOUT` / `AGND` | F18A audio output pass-through, for wiring to the HDMI dongle's audio input. |

Whether you need either of them depends on the accessory.

### With a VGA dongle or no-cut kit

Both accessories are passive: they draw no 5V rail and have no audio pins, so the two FFC cables are the whole install and both extra headers are left alone.

![F18A adapter wired to a VGA dongle or no-cut kit: the 22-way FFC in and the 12-way FFC out are the whole install, with the HDMI PWR and AOUT/AGND headers unused](images/pico9918-f18a-adapter-vga.svg)

### With an HDMI dongle

The HDMI dongle adds the 5V lead, because its MS9288C encoder runs off the +5V on FFC pin 12 and nothing else here supplies it. The audio jumper is optional.

![F18A adapter wired to an HDMI dongle: the same two FFC cables plus a required 5V lead into the HDMI PWR header, which feeds FFC pin 12, and an optional audio jumper from AOUT and AGND to the dongle's AUDIO header](images/pico9918-f18a-adapter-hdmi.svg)

The `AOUT`/`AGND` audio pass-through is a provision rather than a requirement. The F18A's own FFC output carries an audio pin (the standard F18A VGA dongle has the same provision), so the adapter breaks it out, but in practice it is rarely wired.

## Installation

1. Connect the F18A MkI's 22-pin FFC output cable to the adapter's F18A-side FFC connector.
2. Connect the included (or an optional longer) PICO9918 FFC cable between the adapter's PICO9918-side FFC connector and your chosen accessory: VGA dongle, [HDMI dongle](Digital-AV-Dongle), or [no-cut kit](TI-99-4A-No-Cut-Mod).
3. If using the HDMI dongle, connect the supplied 5V power lead to the adapter's `+5V`/`GND` header. Optionally, run a lead from the adapter's `AOUT`/`AGND` pads to the dongle's `AUDIO IN`/`GND` header for audio pass-through.
4. Power on your F18A-equipped system as usual.

## Related

* [[Digital AV Dongle]]: HDMI output dongle
* [[TI-99 4A No-Cut Mod]]: no-cut installation for the TI-99/4A
* [FFC Connector](Hardware-Setup#ffc-connector): FFC cable connection instructions
* [[F18A Programmers Reference]]: F18A enhanced register reference
