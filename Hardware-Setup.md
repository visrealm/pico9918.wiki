# Hardware Setup

This page covers the physical configuration of PICO9918 boards, including the FFC connector, jumpers, and pin layout.

## FFC Connector

The FFC (Flat Flexible Cable) connector on the PICO9918 v1.2+ is used to attach accessories such as the VGA dongle or [[Digital AV Dongle]].

If ordering replacement cables from a third party, look for **12-pin 0.5mm pitch FFC cables**.

### Connecting the FFC Cable

![FFC connector with open latch](images/ffc_0.jpg)

**Step 1** — Open the FFC connector latch by lifting the locking tab upward. Do not force or over-extend the locking tab.

![Inserting the FFC cable](images/ffc_1.jpg)

**Step 2** — Insert the FFC cable into the connector with the **contacts facing down**.

![FFC cable seated in connector](images/ffc_2.jpg)

**Step 3** — Push the cable fully into the connector until it seats flush.

![Closing the FFC latch](images/ffc_3.jpg)

**Step 4** — Close the latch by pressing the locking tab back down until it clicks.

![FFC cable secured](images/ffc_4.jpg)

**Step 5** — Confirm the cable is secure and the latch is fully closed.

## CPU and GRM Jumpers

The PICO9918 v1.x boards include solder jumpers for configuring the CPU clock and GRM clock outputs. In some cases, it may be necessary to cut the CPU jumper to ensure compatibility with TMS992xA devices. One example is using the ColecoVision Expansion Module 1 with your ColecoVision.

> **Tip:** From firmware v1.1.1, the same pins can be disabled in software via the [[TMS9918 Family#device-mode-configuration|device mode setting]] in the web configurator. Prefer that over cutting a jumper unless you need the signal fully disconnected.

### Jumper Locations

The CPUCLK and GROMCLK jumpers are located on the top edge of the board, labelled **CPU** and **GRM**.

![PICO9918 jumper locations](images/jumpers_0.jpg)

### Cutting a Jumper

Using a sharp hobby knife, position the blade across the jumper trace you wish to cut.

![Blade positioned against jumper trace](images/jumpers_1.jpg)

Apply firm pressure to cut through the trace. Use a multimeter to confirm the jumper is fully open.

![Cut jumper confirmed open](images/jumpers_2.jpg)

### Replacing a Jumper

To re-connect a cut jumper, apply a small solder blob onto the pad.

![Replaced jumper with solder blob](images/jumpers_3.jpg)

## MDE1 Pin

One side of the PICO9918 v1.x includes 10 holes, but shipped units come with a 9-pin header installed. The unpopulated hole is reserved for the **MDE1** (Mode 1) pin.

MDE1 is not currently used by the firmware but is included on the board for future expansion - for example, to support V9938 and other enhanced VDP variants which make use of this pin.
