This page documents what the PICO9918 actually does on the TMS9918A host bus, cycle by cycle. Every figure here is derived from the PIO programs in `src/tms9918.pio`, measured against the CPU-VDP interface timing in the TMS9918A datasheet (Figures 5-3 and 5-4). Read the note below before relying on a number.

> [!IMPORTANT]
> **These figures describe the development firmware, not a public release.** The newest release is
> **v1.2.0**, and two things below are newer than it:
>
> * **The host PIO clock is pinned.** The development firmware fixes both bus state machines at
>   252 MHz whatever the system clock preset, so every nanosecond figure on this page is a single
>   number. v1.2.0 sets `clkdiv = 1.0`, running them at the full system clock, so on a v1.2.0 board
>   every figure below scales with the selected preset: multiply by 252/preset.
> * **Every strobe edge is confirmed.** The development firmware ignores a `/CSW` pulse, or a high
>   blip inside either strobe, shorter than about 60 ns, and a `/CSR` pulse shorter than about 36 ns.
>   v1.2.0 takes a single sample on most of these edges, so a brief HIGH inside an asserted strobe
>   can start a second read.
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

U5's direction pin is wired straight to `/CSR_L`, so **the transceiver turns toward the host on the strobe edge whether or not the MCU is ready**. Any delay before the MCU drives `CD0-7` would leave it forwarding pins that nothing is driving yet.

So the PIO drives first and settles afterwards: it turns `CD0-7` around and puts the data byte out as soon as it sees the strobe, then confirms the strobe is still low, and only then samples MODE.

| Event | After the host's `/CSR` edge |
|---|---|
| `/CSR_L` reaches the MCU | 14-26 ns |
| Data byte on the MCU pins | 30-54 ns |
| Data byte at the host socket | 43-84 ns derived, **65 ns measured** (p50 58) |
| Settling check passes, MODE sampled | 62-86 ns |
| Status byte replaces the data byte | 87-127 ns |

On v1.3 boards add U4, a further 4-7 ns, to the socket figures. A Z80 at 4 MHz allows roughly 375 ns, so the margin is comfortable.

At the other end of the cycle, the MCU releases `CD0-7` one cycle after it sees `/CSR` rise, but that is not when the host bus is released. U5 turns away from the host when `DIR` follows `/CSR_L`, 14-26 ns after the host's edge, well ahead of the MCU. Measured at the socket, the byte is gone 15-22 ns after `/CSR` rises.

### Status reads show the data byte first

The read program cannot know which byte the host wants until it has sampled MODE, and it drives the data byte before that. So on a status read the data byte appears first and is replaced by the status byte about 40 ns later.

Against any real host's sampling point this is invisible, but it is worth knowing when probing the bus with an analyser: a status read genuinely does show two different bytes during the cycle.

## Write cycle

![Write cycle timing, showing MODE sampled after the falling edge and data captured at the rising edge](images/pico9918-write-cycle.svg)

The two halves of a write are sampled at opposite ends on purpose:

* **MODE is only guaranteed for `th(WL-A)` = 30 ns after `/CSW` falls.** It is sampled one PIO cycle after the strobe is seen, 4 ns in. MODE and `/CSW` take the same single buffer hop, so that lands inside the guarantee whatever the buffers' delay. Measured, MODE raised as `/CSW` falls is a control write and raised 25 ns later is not, exactly as on an original TMS9918A.
* **Write data is only guaranteed for `tsu(D-WH)` = 100 ns before `/CSW` rises.** It is taken from the poll loop's last sample, which reads the host bus somewhere between 35 ns before the rising edge and 1.5 ns after it. Measured, a byte changed 25 ns before the rise is written and one changed at the rise is not, again matching the original.

Sampling either one at the other's moment would be a spec violation, which is why the program captures MODE once at the start and then polls the bus continuously until the strobe releases.

| Event | Timing | Budget |
|---|---|---|
| MODE sampled | 4 ns after the fall | `th(WL-A)` = 30 ns |
| Falling edge confirmed | `/CSW` must stay low for 59.5 ns | - |
| Data taken from the host bus | -35 to +1.5 ns around the rise, measured -25 to 0 | `tsu(D-WH)` = 100 ns, `th(WH-D)` = 30 ns |
| Rising edge confirmed | `/CSW` must stay high for 59.5 ns | - |
| Word reaches the FIFO | 75-90 ns after the rise | `tw(CS-H2)` = 2 us |

On v1.3 boards the data window moves one buffer earlier, to between 42 ns and 2.5 ns before the rising edge.

The confirm check sits past the 30 ns data hold time, which looks wrong at first glance. It is safe because the value pushed was latched *before* the strobe rose; nothing is read from the bus after it.

## Glitch rejection

A few nanoseconds of ringing on a strobe is enough to look like a cycle, and the result is a phantom access: a VRAM byte, a register write, or a desynchronised address flip-flop, depending on what MODE and the data bus happened to hold. All four strobe edges are checked for settling before the firmware acts on them.

![A short glitch on CSW is discarded while a real cycle proceeds](images/pico9918-glitch-rejection.svg)

| Edge | PICO9918, measured: ignored up to / always taken from | Original TMS9918A, measured |
|---|---|---|
| `/CSW` falling, a write starts | 55 ns / 65 ns | 55 ns / 70 ns |
| `/CSW` rising, a write commits | 55 ns / 75 ns | no filter, see below |
| `/CSR` rising, the read path re-arms | 60 ns / 70 ns | no filter, see below |
| `/CSR` falling, a read starts | 35 ns / 50 ns | 50 ns / 60 ns |

Each check is the same shape: wait a fixed number of PIO cycles, read the strobe again, and go back to waiting if it has changed back. A real write cycle holds `/CSW` low for 200 ns, so a genuine cycle from any supported host clears every threshold several times over.

The write start matches the original part almost exactly, and the two end edges use the same threshold. The original has no end-edge filter of its own: a high blip inside a strobe splits the access in two only once the blip is longer than its own gap between accesses, 1.0-1.6 us for a read and 1.6-2 us for a write. Copying that would mean copying its access rate, so the board settles for the same 60 ns as the start edge.

The read start is the exception, and on purpose. Its check happens before MODE is sampled, and the read cycle has no address hold time in the datasheet, so lengthening it would move the status-or-data decision past the 25-50 ns at which the original makes it.

On the read path a rejected strobe leaves nothing behind but a byte driven for a few nanoseconds; on the write path it leaves nothing at all.

## An original TMS9918A, measured

The same host-bus probe that measures the PICO9918 was pointed at an original TMS9918A, driving the chip's pins directly. Everything below is from that one chip, with the display blanked unless stated, on the probe's 5 ns grid.

![An original TMS9918A measured on the host bus: what each strobe needs, when the read data appears, how long MODE must be held, and how far apart accesses must be](images/tms9918a-measured-cycles.svg)

| Measurement | Original TMS9918A | Notes |
|---|---|---|
| `/CSR` or `/CSW` pulse ignored | shorter than 50 ns | a 60 ns `/CSR` is always a read |
| Read data valid | 95 ns after `/CSR` falls | p50 92.5 ns |
| Read data held | 0-20 ns after `/CSR` rises | per bit, from the bus's decay through the probe's pull-ups against the probe releasing the same byte itself; about 10 ns resolution |
| Read status or data decided | 25-50 ns after `/CSR` falls | MODE raised by 25 ns reads status, by 50 ns reads data |
| Shortest read strobe | 160 ns | 140 ns reads nothing correctly |
| Shortest write strobe | 70 ns | 65 ns writes 41 times in 48, 60 ns 7 in 48, 55 ns never |
| Write MODE sampled | within 25 ns of `/CSW` falling | MODE raised at the fall works, raised 25 ns later does not; it may drop as late as 100 ns after the rise |
| Write data latched | at the `/CSW` rise | a byte changed 25 ns before the rise is written, one changed at the rise is not; a 25 ns window ending at the rise never latches |
| Second control byte | 1.2 us after the first byte's `/CSW` rise | 0.8 us loses it every time, 1.0 us most of the time |
| Gap between reads | 1.36 us | with a 4 us strobe |
| Gap between writes | 1.6 us | with a 4 us strobe |
| Datasheet worst-case cycles | all pass | `tsu(A-WL)`, `th(WL-A)`, `tsu(A-RL)` at 0 ns, `tsu(D-WH)` with `th(WH-D)`, and `tw(WL)` |

Every supported machine's tightest VDP loop ran clean in both directions with the display blanked: a 4 MHz Z80 `OUTI` at 4 us per access, a 3.58 MHz Z80 `OUTI` at 4.47 us, a 4 MHz `OTIR` at 5.25 us and a 3 MHz TMS9900 at 5.33 us. All of them are well inside the datasheet's 8 us. Only an 8 MHz Z80 at 2 us failed.

Three behaviours differ from the PICO9918 in ways a host could see:

* **A read decides status or data 25-50 ns into the strobe, but drives whatever MODE says now.** Drop MODE partway through a status read and the bus shows the data byte, yet the read-ahead does not advance: the read still counts as a status read. The PICO9918 makes the byte it drives and the read it performs agree.
* **The address flip-flop survives a data read.** A control write interrupted by a data access completes normally on the original part; the F18A's rule, which the PICO9918 follows, resets it.
* **The control port is slow.** The two bytes of an address or register write need over a microsecond between them, far more than a data access.

## Notes

* All nanosecond figures are at the pinned 252 MHz host PIO clock and do **not** move with the system clock preset. On v1.2.0, which does not pin it, multiply every figure by 252 divided by the preset in MHz.
* Buffer delays are taken from the 74LVC245A and 74HC245 datasheets and vary with temperature and supply voltage; the ranges given are typical, not worst case.
* A range in the tables is the poll loop's own phase, three PIO cycles, plus the buffer spread. None of it is clock spread.
* `tw(CS-H1)` = 8 us is the datasheet's minimum interval between accesses. Fast hosts violate it routinely, a 4 MHz Z80 running `OTIR` manages about 5.25 us. With the display blanked the original part copes with every stock host's tightest loop, down to 4 us (see [above](#an-original-tms9918a-measured)); the 8 us is the datasheet's figure for an active display, which has not been measured here yet. The PICO9918 needs neither.
* The board revisions differ in the data path only. v1.3 has two buffer hops (U5 and U4), v2.0 has one (U5). MODE and strobe timing is identical on both.

## Related

* [[Firmware Architecture]] - how the PIO state machines fit into the wider firmware
* [[Hardware]] - board revisions, connectors and buffer topology
* [[TMS9918 Family]] - the original parts and their variants
* [[PICO9918 Programmers Reference]] - register and VRAM behaviour
