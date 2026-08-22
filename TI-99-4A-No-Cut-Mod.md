# TI-99/4A No-Cut Mod

The no-cut mod for the TI-99/4A allows installing the PICO9918 without permanently modifying the computer's enclosure. It consists of a custom PCB which replaces the original A/V DIN socket, plus a 3D-printed enclosure.

## Overview

The mod replaces the original A/V DIN connector on the TI-99/4A motherboard with a custom PCB that passes through the original signals while adding a connector for the PICO9918 cable.

![No-cut mod PCB installed in TI-99/4A](images/nocut-ti99-installed-pcb.jpg)

## What's in the Kit

* No-cut A/V OUT PCB, plus the small DIN1 daughterboard
* VGA connector and two RCA jacks
* 3-pin header for the 5P/6P jumper
* The cable itself — an FFC ribbon or a JST lead, depending on which kit you have
* 3D-printed PCB spacer and enclosure (printed yourself, or supplied)

![No-cut A/V OUT kit with the FFC ribbon cable](images/nocut-ffc.jpg)

![No-cut A/V OUT kit with the JST lead instead of the FFC ribbon](images/2024-12-19T02_44_31.685Z-nocut-ti99-jst-kit.jpg)

*Both photos show the earlier v1.2 boards; the current PCB is v1.3.*

## PCB

There is now a single PCB (v1.3) for both JST and FFC connector types.

### 5P/6P Jumper Configuration

The 5P/6P jumper is used to connect the correct DIN pin to the ground plane of the no-cut PCB:

| Model | Jumper Position |
|-------|----------------|
| **US models (5-pin DIN)** | Place jumper between 5P and middle pin |
| **EU/AUS models (6-pin DIN)** | Place jumper between 6P and middle pin |

You can run the board with no jumper at all, however the ground for the audio connectors will then be provided via the PICO9918 cable.

PCB files are available in [`nocut/ti99/pcb/`](https://github.com/visrealm/pico9918/tree/main/nocut/ti99/pcb).

## Installation

### 1. Print and assemble the PCB spacer

1. Print the [3D printed spacer](https://github.com/visrealm/pico9918/blob/main/nocut/ti99/stl/pico9918-nocut-ti99-pcb-spacer.stl)
2. Print 2x copies of the [assembly spacer jig](https://github.com/visrealm/pico9918/blob/main/nocut/ti99/stl/pico9918-nocut-ti99-pcb-spacer-jig.stl)
3. Insert 8x standard dupont pins from a male pin header into the spacer's 8 holes
4. Using the assembly jigs on either side of the spacer, clamp the entire assembly together in a vice. This will space the pins centrally in the spacer.

### 2. Solder the spacer to the PCB

Fit and solder the spacer assembly to the **bottom** side of the no-cut PCB's DIN1 socket.

### 3. Remove the original A/V connector

Desolder and remove the A/V connector from your TI-99/4A main board.

### 4. Attach the original connector to the PCB

Fit and solder the original A/V connector to the **top** side of the no-cut PCB's DIN2 socket.

### 5. Install the assembly

Fit and solder the entire no-cut assembly to your TI-99/4A main board via the spacer.

![No-cut mod installed without enclosure](images/nocut-ti99-installed-bare.jpg)

## Enclosure

The vent holes on black versus beige TI-99/4A models are slightly different. Select the correct enclosure top for your model:

* [**Beige** enclosure top](https://github.com/visrealm/pico9918/blob/main/nocut/ti99/stl/pico9918-nocut-ti99-beige-top.stl)
* [**Black** enclosure top](https://github.com/visrealm/pico9918/blob/main/nocut/ti99/stl/pico9918-nocut-ti99-black-top.stl)
* [**Generic** enclosure bottom](https://github.com/visrealm/pico9918/blob/main/nocut/ti99/stl/pico9918-nocut-ti99-bottom.stl) (same for both)

### Printing

Print the enclosure top and bottom in the same orientation. All STL files are available in [`nocut/ti99/stl/`](https://github.com/visrealm/pico9918/tree/main/nocut/ti99/stl).

![3D print build plate layout](images/pico9918-nocut-ti99-build-plate.png)

### Assembly

The case is held together with 4x screws:
* Screw hole diameter: 2.4mm (3/32")
* Recommended: 4G x 3/8 self-tapping screws (some flexibility in sizes)

![Enclosure top view - black variant](images/nocut-ti99-enclosure-1.jpg)

![Enclosure interior view](images/nocut-ti99-enclosure-2.jpg)

### Finished Result

![Finished no-cut mod with black enclosure](images/nocut-ti99-enclosure-3.jpg)

![Finished no-cut mod with beige enclosure](images/nocut-ti99-installed-enclosure.jpg)

![Finished no-cut mod - rear angle view](images/nocut-ti99-installed-enclosure-2.jpeg)
