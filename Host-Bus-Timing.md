This page documents what the PICO9918 actually does on the TMS9918A host bus, cycle by cycle. Every figure here is derived from the PIO programs in `src/tms9918.pio`, measured against the CPU-VDP interface timing in the TMS9918A datasheet (Figures 5-3 and 5-4). Read the note below before relying on a number.

> [!IMPORTANT]
> **These figures describe the development firmware, not a public release.** The newest release is
> **v1.2.0**, and two things below are newer than it:
>
> * **The host PIO clock is pinned.** The development firmware fixes both bus state machines at
>   252 MHz whatever the system clock preset, so every nanosecond figure on this page is a single
>   number. v1.2.0 sets `clkdiv = 1.0`, running them at the full system clock, so on a v1.2.0 board
>   every figure below scales with the selected preset: multiply by 252/preset.
> * **The read path confirms the release edge.** The development firmware requires `/CSR` to stay
>   high for 35.7 ns before it will start another read. v1.2.0 takes a single sample, so a brief HIGH
>   inside an asserted strobe can start a second read.
>
> Everything else, the signal path, the settle-then-commit sequence, the read-ahead FIFO word and the
> reason MODE and write data are sampled at opposite ends of a write, holds on both.

It is a reference for two situations: diagnosing a host that misbehaves, and understanding why the interface is built the way it is. If you are looking for the firmware's overall structure instead, see [[Firmware Architecture]].

## The PIO clock is pinned to 252 MHz

Both host interface state machines run on `pio1` at a fixed **252 MHz**, set by dividing whatever the system clock happens to be. One PIO cycle is **3.968 ns** at every preset:

| Preset | System clock | Host PIO clock | PIO cycle |
|--------|--------------|----------------|-----------|
| VGA 0 (default) | 252 MHz | 252.00 MHz | 3.968 ns |
| VGA 1 | 302.4 MHz | 252.16 MHz | 3.966 ns |
| VGA 2 | 352 MHz | 251.71 MHz | 3.973 ns |
| SCART 0 (default) | 270 MHz | 252.26 MHz | 3.964 ns |
| SCART 1 and 2 | 324 MHz | 252.11 MHz | 3.967 ns |

The divider is 16.8 fixed point, so the presets other than 252 MHz land within 0.12% rather than exactly. That is far below anything the bus can resolve, but it is not nothing: a fractional divider gates cycles rather than dividing cleanly, so on those presets an instruction boundary jitters by one system clock, 2.8 to 3.7 ns.

**Overclocking the board does not speed up the host bus.** It buys rendering throughput and GPU throughput; the interface a host talks to is deliberately the same at every setting.

## Signal path

MODE, `/CSW` and `/CSR` all reach the MCU through U6, but not by the same route.

![Signal path from the host socket through the buffers to the MCU](images/pico9918-signal-path.svg)

`/CSR` is deliberately jumpered back through four of U6's channels instead of one. The read cycle specifies `tsu(A-RL)` = 0 ns, meaning MODE is only guaranteed valid *at* the falling edge with no setup margin at all. The extra passes manufacture that margin in hardware: by the time the MCU sees `/CSR_L` fall, `MODE_L` has been stable at the pin for 11-20 ns.

MODE and `/CSW` take a single pass each, so their buffer delay is common mode and cancels between them. The write path's MODE sample is therefore independent of the buffers: it lands a fixed number of PIO cycles after the host's own edge.

The same delayed `/CSR_L` also drives U5's `DIR` pin, which has a consequence for the read cycle below.

## Read cycle

![Read cycle timing, from the host CSR edge to valid data on the MCU pins](images/pico9918-read-cycle.svg)

U5's direction pin is wired straight to `/CSR_L`, so **the transceiver turns toward the host on the strobe edge whether or not the MCU is ready**. For the first 70-odd nanoseconds of a read it is forwarding MCU pins that nothing is driving yet.

The PIO gets there in its own time, and it settles before it commits to anything: it confirms the strobe is still low, then samples MODE, then turns `CD0-7` around and drives.

| Event | After the host's `/CSR` edge | Cycles after `/CSR_L` |
|---|---|---|
| `/CSR_L` reaches the MCU | 14-26 ns | - |
| GPIO synchroniser | 22-38 ns | 2-3 |
| Poll loop detects the strobe | 22-46 ns | 2-5 |
| Settling check passes | 58-82 ns | 11-14 |
| MODE sampled | 62-86 ns | 12-15 |
| `pindirs` set to outputs | 70-94 ns | 14-17 |
| Data byte on the MCU pins | 74-98 ns | 15-18 |
| Status byte on the MCU pins | 82-105 ns | 17-20 |

End to end, a data read takes **87-128 ns** from the host's `/CSR` edge to a valid byte back at the socket, adding U5 (13-30 ns) to the last row but one. On v1.3 boards add U4, a further 4-7 ns, for 91-135 ns. A Z80 at 4 MHz allows roughly 375 ns, so the margin is comfortable.

At the other end of the cycle, the MCU releases `CD0-7` one cycle after it sees `/CSR` rise, but that is not when the host bus is released. U5 turns away from the host when `DIR` follows `/CSR_L`, 14-26 ns after the host's edge, well ahead of the MCU.

### Status reads show the data byte first

The read program cannot know which byte the host wants until it has sampled MODE, and `CD0-7` is turned around one cycle after that. So on a status read the data byte appears at 87-128 ns and is replaced by the status byte at 95-135 ns.

Against any real host's sampling point this is invisible, but it is worth knowing when probing the bus with an analyser: a status read genuinely does show two different bytes during the cycle.

## Write cycle

![Write cycle timing, showing MODE sampled after the falling edge and data captured at the rising edge](images/pico9918-write-cycle.svg)

The two halves of a write are sampled at opposite ends on purpose:

* **MODE is only guaranteed for `th(WL-A)` = 30 ns after `/CSW` falls.** It is sampled 8 PIO cycles in, 31.7 ns. That is 1.7 ns past the datasheet's guarantee, so it relies on hosts holding MODE longer than the minimum, which every supported machine does: MODE comes off an address line held for the whole I/O cycle.
* **Write data is only guaranteed for `tsu(D-WH)` = 100 ns before `/CSW` rises.** It is taken from the poll loop's last sample, which reads the host bus somewhere between 35 ns before the rising edge and 1.5 ns after it.

Sampling either one at the other's moment would be a spec violation, which is why the program captures MODE once at the start and then polls the bus continuously until the strobe releases.

| Event | Timing | Budget |
|---|---|---|
| MODE sampled | 31.7 ns after the fall | `th(WL-A)` = 30 ns |
| Data taken from the host bus | -35 to +1.5 ns around the rise | `tsu(D-WH)` = 100 ns, `th(WH-D)` = 30 ns |
| Rising edge confirmed | `/CSW` must stay high for 35.7 ns | - |
| Word reaches the FIFO | 51-66 ns after the rise | `tw(CS-H2)` = 2 us |

On v1.3 boards the data window moves one buffer earlier, to between 42 ns and 2.5 ns before the rising edge.

The confirm check sits past the 30 ns data hold time, which looks wrong at first glance. It is safe because the value pushed was latched *before* the strobe rose; nothing is read from the bus after it.

## Glitch rejection

A few nanoseconds of ringing on a strobe is enough to look like a cycle, and the result is a phantom access: a VRAM byte, a register write, or a desynchronised address flip-flop, depending on what MODE and the data bus happened to hold. Three of the four strobe edges are checked for settling before the firmware acts on them.

![A short glitch on CSW is discarded while a real cycle proceeds](images/pico9918-glitch-rejection.svg)

| Edge | Excursion rejected |
|---|---|
| `/CSR` falling, a read starts | shorter than 35.7 ns |
| `/CSR` rising, the read path re-arms | shorter than 35.7 ns |
| `/CSW` rising, a write commits | shorter than 35.7 ns |
| `/CSW` falling, a write starts | none |

Each check is the same shape: wait 8 PIO cycles, read the strobe again, and go back to waiting if it has changed back. 35.7 ns is about 18% of the 200 ns a real write cycle holds `/CSW` low, so a genuine cycle from any supported host clears it by an order of magnitude.

The read path's two checks are what stop a noisy `/CSR` from producing a second read, and the rising-edge one is newer than v1.2.0. On the read path the check happens before MODE is sampled and before `CD0-7` is turned around, so a rejected strobe leaves no trace at all.

The `/CSW` falling edge is the exception. The write program delays 8 PIO cycles before it samples, but nothing re-reads the strobe after that delay, so a low excursion long enough to clock the input synchroniser starts a write that runs to completion. This is derived from the program text and has not been measured on hardware.

## Notes

* All nanosecond figures are at the pinned 252 MHz host PIO clock and do **not** move with the system clock preset. On v1.2.0, which does not pin it, multiply every figure by 252 divided by the preset in MHz.
* Buffer delays are taken from the 74LVC245A and 74HC245 datasheets and vary with temperature and supply voltage; the ranges given are typical, not worst case.
* A range in the tables is the poll loop's own phase, three PIO cycles, plus the buffer spread. None of it is clock spread.
* `tw(CS-H1)` = 8 us is the datasheet's minimum interval between accesses. Fast hosts violate it routinely, a 4 MHz Z80 running `OTIR` manages about 5.25 us, and the original part drops or corrupts accesses under that condition. The PICO9918 does not.
* The board revisions differ in the data path only. v1.3 has two buffer hops (U5 and U4), v2.0 has one (U5). MODE and strobe timing is identical on both.

## Related

* [[Firmware Architecture]] - how the PIO state machines fit into the wider firmware
* [[Hardware]] - board revisions, connectors and buffer topology
* [[TMS9918 Family]] - the original parts and their variants
* [[PICO9918 Programmers Reference]] - register and VRAM behaviour
