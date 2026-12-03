From firmware v2.0.0, the PICO9918 can be a Yamaha V9938, the MSX2 VDP, instead of a TMS9918A. The V9938 sits underneath the F18A the same way the TMS9918A does: software sees a V9938 until it unlocks the F18A, so F18A software and the [[Configurator]] keep working with either base selected.

> [!NOTE]
> **Correct as at v2.0.0 alpha 1.** v2.0.0 is still in development, and details may change before the final release. See [[Firmware Version History]].

## Contents

* [Two Firmware Images](#two-firmware-images)
* [The Two Layers](#the-two-layers)
* [Selecting the Base](#selecting-the-base)
* [Testing the MDE1 Pin](#testing-the-mde1-pin)
* [MODE1 and the Four Ports](#mode1-and-the-four-ports)
* [What Is Emulated](#what-is-emulated)
* [Compatibility](#compatibility)
* [Detecting a V9938 from Software](#detecting-a-v9938-from-software)
* [Detecting a PICO9918 with V9938 Support](#detecting-a-pico9918-with-v9938-support)
* [Known Limitations](#known-limitations)

## Two Firmware Images

The V9938 is a separate firmware image, with `v9938` in its file name. The standard image stays a TMS9918A and F18A, unchanged from v1.3.0, so nobody who has no use for a V9938 pays anything for it.

| | Standard image | V9938 image |
|---|---|---|
| Base VDP | TMS9918A | V9938 or TMS9918A, chosen in the configurator |
| F18A on unlock | Yes | Yes, from either base |
| VRAM seen by a V9938 program | - | 128 KB; 192 KB on the PICO9918 PRO, which adds the V9938's 64 KB expansion RAM |
| Boards | All | All, including the PRO. PCB v0.3 runs limited mode only |

On PCB v0.3 the pin that carries MODE1 on later revisions is GROMCLK, which the firmware drives as a clock. The V9938 base still runs there in limited mode: the configurator's MDE1 test fails on a pin that is toggling, so ports 2 and 3 are never turned on.

## The Two Layers

![The PICO9918 as two layers. At power on, and after any relock, software sees the base VDP: a TMS9918A, or on the V9938 image a V9938, chosen by the Base VDP setting, config byte 15, after a reboot. Writes to register 57 lift it to the F18A layer from either base. The standard unlock, 0x1C twice, passes through the F18A mode setting, config byte 22: Allow lets it through and Block shuts it. The PICO9918 key, 0x99 then 0x1C, bypasses F18A mode and is how the configurator gets in. Any other register 57 value, or an R50 reset, drops back to the base.](images/pico9918-vdp-layers.svg)

A PICO9918 is two VDPs stacked. Two configurator settings decide what each layer is, and so what a program finds when it looks:

* **The base VDP** is what every program meets at power on: a TMS9918A, or on the V9938 image a V9938 if **Base VDP** says so. It is a full chip in its own right. TMS9918A software runs on either, and V9938 software needs the V9938.
* **The F18A** sits on top. A program reaches it by unlocking, writing `0x1C` to register 57 twice, from either base. It stays there until register 57 gets any other value or R50 resets the VDP, which drops it back to the base.
* **F18A mode** decides whether that unlock is allowed. On **Allow**, the default, it works as it always has. On **Block**, it does nothing, so the board answers as the base VDP alone.

Block exists for software that checks for an F18A and, finding one, runs only its F18A version. On a PICO9918 there is otherwise no way to see what such a program does on the standard chip. With Block set, it finds a TMS9918A or a V9938, whichever base is selected, and runs as it would there.

The configurator still has to reach the F18A to do its work, so it unlocks with a key, writing `0x99` to register 57 just before the `0x1C` writes. That gets through whatever F18A mode says. See [F18A Mode](PICO9918-Programmers-Reference#f18a-mode-pico9918) for the sequence. Configurators older than v2.0.0 do not send the key, so they cannot reach a board set to Block; set it back to Allow with a current configurator or the [web-based configurator](https://visrealm.github.io/pico9918/config/index.html), which always writes Allow.

| Base VDP | F18A mode | A program probing the board finds |
|---|---|---|
| TMS9918A | Allow | A TMS9918A that unlocks to an F18A: any PICO9918 or F18A |
| TMS9918A | Block | A TMS9918A |
| V9938 | Allow | A V9938 that unlocks to an F18A, which no real chip does |
| V9938 | Block | A V9938 |

F18A mode is in both firmware images and needs no reboot. Base VDP is in the V9938 image only and takes effect after a reboot.

## Selecting the Base

The V9938 image adds a **Base VDP** row at the top of the native configurator's main menu, with the choices TMS9918A and V9938. The row only appears when the firmware reports that it has the V9938, so the standard image never shows it. The change takes effect after a reboot.

The setting is config byte 15: 0 for the TMS9918A, 1 for the V9938. See [Configuration Option Map](PICO9918-Programmers-Reference#configuration-option-map).

The base needs no wiring. Without MODE1 the V9938 answers ports 0 and 1 only, so a machine that has never been modified can run the V9938 registers, display modes, 128 KB VRAM, sprites and command engine. What it cannot do is write the palette (port 2) or use indirect register writes (port 3); the palette stays at the V9938's power-on colours. This is **limited** mode. With MODE1 wired, ports 2 and 3 work as well, which is **full** mode.

There is no setting to choose between them. On the TI-99/4A and MSX, the configurator tests the [MDE1 pin](Hardware-Setup#mde1-pin) whenever V9938 is picked, and again whenever the settings are saved with V9938 selected, then shows the result on its help line:

| Message | Meaning |
|---|---|
| `V9938: full (MDE1 detected)` | MODE1 is wired, active high. Ports 2 and 3 work |
| `V9938 limited (MDE1 not found)` | MODE1 is not connected, or is stuck. Ports 0 and 1 only |
| `V9938 limited (MDE1 inverted)` | MODE1 is wired but active low, which is not supported yet. Ports 0 and 1 only |

The result is config byte 21: 1 for full, 0 for limited.

The other machines' configurators cannot run the test, so they never turn full mode on. They list the choice as **V9938L**, with the help line `V9938L = limited on this device`.

> [!WARNING]
> **Full mode belongs to the board, not the machine.** Byte 21 is saved on the PICO9918, so a board saved in full mode and then moved to a machine that does not drive MODE1 leaves the pin floating, and writes land on random ports. That can be bad enough that the configurator will not load. To recover, write a new configuration with the [web-based configurator](https://visrealm.github.io/pico9918/config/index.html) over USB: it always sets byte 21 to 0.

## Testing the MDE1 Pin

The test sends the PICO9918 32 writes to pseudo-randomly chosen ports. Each write's data byte names the port it was aimed at, and the firmware checks which port it actually arrived on:

* **Every write on its named port:** MODE1 is wired, active high.
* **Every write with ports 0 and 2 swapped, and 1 and 3:** MODE1 is wired, active low.
* **Anything else:** the pin is not connected, or is stuck high or low.

A floating pin could in principle land every one of the 32 writes on its named port by chance, about one in four billion. A 10k resistor from the MDE1 pin to GND removes that case: an unconnected pin then always reads low and always fails. A host that drives MODE1 overrides the resistor, so it does no harm on a wired board. Boards built from now on carry the resistor. On an existing board one can be fitted by hand, since MDE1 (DIP position 11) sits beside GND (position 12). See [Socket map](Schematics#socket-map).

The test writes to the V9938's palette port, which is why only the TI-99/4A and MSX configurators have it: on those machines those writes are known to be harmless. On other machines the same address can reach a different device.

## MODE1 and the Four Ports

A TMS9918A has two ports, chosen by the MODE pin. A V9938 has four, chosen by MODE and a second line, MODE1:

| MODE1 | MODE | Port | Use |
|---|---|---|---|
| 0 | 0 | 0 | VRAM data |
| 0 | 1 | 1 | Control: register writes, address setup, status reads |
| 1 | 0 | 2 | Palette data |
| 1 | 1 | 3 | Indirect register writes |

The PICO9918 brings MODE1 in on the [MDE1 pin](Hardware-Setup#mde1-pin), DIP position 11, through the same bus buffer as MODE. Ports 0 and 1 work without it, so most V9938 features do too. The palette and indirect register writes need the host to drive MODE1 from the address line above the one driving MODE.

On a TI-99/4A that line is A13: MODE is A14, which separates `>8C00` from `>8C02`, and A13 separates `>8C04`/`>8C06` (ports 2 and 3) from them. How the signal gets to the MDE1 position depends on the machine and the board; nothing on this page is a tested modification for any particular host.

MODE1 must be active high: high selects ports 2 and 3. A host that drives it inverted is not supported yet. The test above recognises it and leaves the V9938 in limited mode.

## What Is Emulated

* **Display modes**: TEXT1, TEXT2 (80 columns, with blinking), MULTICOLOR, GRAPHIC1 to GRAPHIC3, and the bitmap modes GRAPHIC4 to GRAPHIC7 (SCREEN 5 to 8). The TMS9918A modes take the V9938's wider table addresses.
* **Lines**: 192 or 212, vertical scroll through R#23, page select and page blinking.
* **Interlace** with even/odd pages (R#9 IL and EO). On VGA the two pages are woven into one steady 424-line picture rather than alternating fields, so the 512-wide modes show as a full 512x424.
* **VRAM**: 17-bit addressing through R#14, and the planar layout GRAPHIC6 and GRAPHIC7 use.
* **Sprites**: sprite mode 1 in the TMS9918A modes; sprite mode 2 in GRAPHIC3 to GRAPHIC7, with per-line colour, eight sprites a line, the CC, IC and EC bits, collision coordinates and GRAPHIC7's fixed sprite colours.
* **Command engine**: every command and logical operation, including the CPU transfers.
* **Palette**: 16 entries written through port 2.
* **Interrupts and status**: the line interrupt on R#19, and status registers S#0 to S#9.

## Compatibility

With the V9938 base selected:

* **TMS9918A software runs as normal.** Until a program writes a register or mode bit only a V9938 has, R#0 to R#6 decode at TMS9918A widths. That is a little more forgiving than a real V9938 of software that leaves stray bits set in its table addresses.
* **F18A software still works.** The F18A unlock is honoured from the V9938 base, so the GPU, enhanced modes and configurator are all there. With [F18A mode](#the-two-layers) on Block, only the configurator gets in.
* **A VRAM run past `>3FFF` does not change R#14.** In TEXT2 and the bitmap modes the run carries on into the next 16 KB, but the next address set lands back in the bank R#14 was set to. The V9938 data book says R#14 itself increments, but TI-99/4A disk DSRs write up to `>3FFF` and expect their next access in bank 0, and FunnelWeb's FW80 editor hangs on a real TI if R#14 moves. Software that sets R#14 before each address, as MSX software does, sees no difference.
* **The one gotcha** is TMS9918A software that writes registers 8 to 15 and relies on them wrapping onto R#0 to R#7. A V9938 has real registers there.

## Detecting a V9938 from Software

Use the status registers rather than probing VRAM, so the test does not depend on how much VRAM is fitted or how R#8 is set. The native configurator detects the V9938 this way.

Per the V9938 data book, S#4 reads `1111111X` (bits 7-1 always set), and S#1 carries the chip ID in bits 5-1: 0 for a V9938, 2 for a V9958.

1. Write R#15 = 4, then read status. Expect `(s AND 0xFE) = 0xFE`.
2. Write R#15 = 1, then read status. Expect `(s AND 0x3E) = 0x00` for a V9938, `0x04` for a V9958.
3. Write R#15 = 0, and restore R#7.

On a TMS9918A or a locked F18A, a write to R#15 lands on R#7, which is why step 3 restores it, and each read returns S#0. One S#0 value cannot pass both checks: step 1 needs bits 1-4 set and step 2 needs them clear.

> [!TIP]
> **Run this before any F18A unlock test.** A PICO9918 on the V9938 base unlocks as an F18A as well, so a program that unlocks first only ever sees the F18A.

## Detecting a PICO9918 with V9938 Support

* **On the V9938 base**, the check above reports a V9938, and the F18A unlock test then also passes. No real V9938 does both, so the pair identifies a PICO9918 running as a V9938. With [F18A mode](#the-two-layers) on Block the unlock test fails, and the board is indistinguishable from a V9938, which is the point of that setting.
* **On the TMS9918A base**, a PICO9918 with the V9938 image looks like any other PICO9918, but it can be asked through the [configuration registers](PICO9918-Programmers-Reference#configuration-registers-pico9918):
  1. Unlock the F18A.
  2. Write R15 = 12, selecting status register 12.
  3. Write R58 = 205, the capabilities byte.
  4. Read status. Bit 0 set means the firmware has the V9938. `0xFF` means unknown, which is what older firmware returns.
  5. Write R15 = 0.

  Config byte 15, read the same way, gives the base currently selected, and config byte 21 says whether ports 2 and 3 are live (1) or not (0).

> [!WARNING]
> Only the V9938 image writes the capabilities byte. A board flashed with the V9938 image and then back to the standard one can still report the bit, so treat it as "this board can probably do it" rather than a guarantee.

## Known Limitations

* The palette and indirect register writes need MODE1 wired, active high. The PRO has no pull on MODE1, so a board with nothing connected leaves it floating, which is why the configurator tests the pin rather than offering a setting.
* Full mode can only be turned on from the TI-99/4A and MSX configurators.
* PCB v0.3 runs limited mode only, because its MDE1 position carries GROMCLK.
* Active-low MODE1 is detected but not supported yet.
* A read of port 2 or 3 returns what a read of port 0 or 1 would.
* R#18 (display adjust) moves the picture sideways but not up or down, and only on outputs with a border to move into.
* Sprite mode 1 sets the collision flag but not the collision coordinates in S#3 to S#6.
* Commands run at a real V9938's measured average speed rather than cycle by cycle, so software that times them against the raster will see small differences.
* The PICO9918 still fits the TMS9918A socket only. MSX2 machines carry the V9938 itself, whose pinout is different, so this is a V9938 for TMS9918A-socket machines rather than a drop-in for an MSX2. See [MSX2 Note](MSX#msx2-note).

## Related

* [[Firmware Version History]]: what v2.0.0 adds, and its status
* [MDE1 Pin](Hardware-Setup#mde1-pin): where MODE1 enters the board
* [Configuration Option Map](PICO9918-Programmers-Reference#configuration-option-map): config bytes 15, 21, 22 and 205
* [F18A Mode](PICO9918-Programmers-Reference#f18a-mode-pico9918): the unlock key, for programmers
* [[Configurator]]: the Base VDP and F18A mode rows
* [[TMS9918 Family]]: the chips the standard base emulates
