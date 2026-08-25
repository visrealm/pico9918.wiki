This page covers the physical configuration of PICO9918 boards, including the FFC connector, jumpers, and pin layout.

## FFC Connector

The FFC (Flat Flexible Cable) connector on the PICO9918 v1.2+ is used to attach accessories such as the VGA dongle or [Digital AV Dongle](Digital-AV-(HDMI)-Dongle).

If ordering replacement cables from a third party, look for **12-pin 0.5mm pitch FFC cables**. For what each pin carries, and the JST header that earlier boards used instead, see [[Dongles]].

### Connecting the FFC Cable

![FFC connector with open latch](images/ffc_0.jpg)

**Step 1**: Open the FFC connector latch by lifting the locking tab upward.

> [!CAUTION]
> Do not force or over-extend the locking tab. It snaps, and the connector is soldered to the board.

![Inserting the FFC cable](images/ffc_1.jpg)

> [!WARNING]
> Insert the cable **contacts facing down**. Inserted the other way up the dongle simply will not work, and the FFC connector is a reflowed 0.5 mm-pitch part that is not field-replaceable if it is damaged getting the cable back out.

**Step 2**: Insert the FFC cable into the connector with the **contacts facing down**.

![FFC cable seated in connector](images/ffc_2.jpg)

**Step 3**: Push the cable fully into the connector until it seats flush.

![Closing the FFC latch](images/ffc_3.jpg)

**Step 4**: Close the latch by pressing the locking tab back down until it clicks.

![FFC cable secured](images/ffc_4.jpg)

**Step 5**: Confirm the cable is secure and the latch is fully closed.

## CPU and GRM Jumpers

The PICO9918 includes solder jumpers for configuring the CPU clock and GRM clock outputs. They are present on the v1.x boards and on the PRO v2.0, where they are labelled **SB1** (CPUCLK) and **SB2** (GROMCLK) - see [the socket map](Schematics#socket-map). In some cases it may be necessary to cut the CPU jumper to ensure compatibility with TMS992xA devices. One example is using the ColecoVision Expansion Module 1 with your ColecoVision.

> [!TIP]
> From firmware v1.1.1 the same pins can be disabled in software, via the [device mode setting](TMS9918-Family#device-mode-configuration) in the web configurator. Prefer that over cutting a jumper unless you need the signal fully disconnected - it is reversible, and it is the right answer for almost every machine.

### Jumper Locations

The CPUCLK and GROMCLK jumpers are located on the top edge of the board, labelled **CPU** and **GRM**.

![PICO9918 jumper locations](images/jumpers_0.jpg)

### Cutting a Jumper

> [!CAUTION]
> Cutting a jumper is destructive and awkward to undo - restoring one means bridging the pads with solder. Try the software [device mode setting](TMS9918-Family#device-mode-configuration) first, and cut only if the signal has to be physically disconnected because something else on the host board drives the same net.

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
