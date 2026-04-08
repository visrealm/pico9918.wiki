# Hardware Setup

This page covers the physical configuration of PICO9918 boards, including the FFC connector, jumpers, and pin layout.

## FFC Connector

The FFC (Flat Flexible Cable) connector on the PICO9918 v1.2+ is used to attach accessories such as the VGA dongle or [[Digital AV Dongle]].

If ordering replacement cables from a third party, look for **12-pin 0.5mm pitch FFC cables**.

### Connecting the FFC Cable

**Step 1** - Open the FFC connector latch by lifting the locking tab upward.

**Step 2** - Insert the FFC cable into the connector with the **contacts facing down**.

**Step 3** - Push the cable fully into the connector until it seats flush.

**Step 4** - Close the latch by pressing the locking tab back down until it clicks.

**Step 5** - Confirm the cable is secure and the latch is fully closed.

For detailed photos of each step, see the [FFC connector documentation](https://github.com/visrealm/pico9918/tree/main/docs#ffc-connector) in the main repository.

## CPU and GRM Jumpers

The PICO9918 v1.x boards include solder jumpers for configuring the CPU clock and GRM clock outputs. In some cases, it may be necessary to cut the CPU jumper to ensure compatibility with TMS992xA devices. One example is using the ColecoVision Expansion Module 1 with your ColecoVision.

### Cutting a Jumper

The CPUCLK and GROMCLK jumpers are located on the board. Using a sharp hobby knife:

1. Position the blade across the jumper trace you wish to cut
2. Apply firm pressure to cut through the trace
3. Use a multimeter to confirm the jumper is fully open

### Replacing a Jumper

To re-connect a cut jumper, apply a small solder blob onto the pad.

## MDE1 Pin

One side of the PICO9918 v1.x includes 10 holes, but shipped units come with a 9-pin header installed. The unpopulated hole is reserved for the **MDE1** (Mode 1) pin.

MDE1 is not currently used by the firmware but is included on the board for future expansion - for example, to support V9938 and other enhanced VDP variants which make use of this pin.
