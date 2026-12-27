# Slice Template: Pico, Small, 2-Layer (TEMP_PICO_S2L)

A starting point for new BREAD Slice designs, not a board to manufacture on
its own. It carries the parts every G3 slice shares: the bus socket, the
AP63205 12 V to 5 V buck, a WS2812B status LED, the e-stop divider, and solder
jumpers and level translators that link each bus line to a Raspberry Pi Pico.
The rest of the board is free for the new design.

**Board:** S, 70 × 100 mm, 2 layers · **MCU:** Raspberry Pi Pico (RP2040) ·
**Generation:** G3 · details in [`slice.yaml`](slice.yaml)

**Site:** [schematic, board renders, fab outputs and case](https://feastorg.github.io/hardware/Slice_TEMP_PICO_S2L/)

## Connections

The template has no connector beyond the bus socket (J1). A design built
from it adds its own here.

Solder jumpers JP1-JP4 link the bus lines to the Pico and are bridged by
default. Cut one to isolate that line from the MCU.

| Ref | Bus line | Pico pin |
| --- | --- | --- |
| JP1 | I2C_CLK (J1.3) | GPIO21 (I2C0 SCL) |
| JP2 | I2C_DAT (J1.4) | GPIO20 (I2C0 SDA) |
| JP3 | INT (J1.7) | GPIO22 |
| JP4 | SYNC (J1.8) | GPIO26 |

The bus runs at 5 V. Two PCA9306 translators, U2 for I2C and U3
for INT and SYNC, sit between the jumpers and the Pico and hold its pins at
3.3 V, with a 10k pull-up to the Pico's 3.3 V on each line (R4, R5, R7, R8).

- SCL and SDA get no pull-up on the bus side: the controller's side of the bus
  provides them.
- Keep GPIO26 (SYNC) an input. Drive GPIO22 (INT) open-drain: low, or released.
- JP5, open by default, joins a 10k pull-up (R9) from INT to the slice's 5 V.
  Leave it open: the controller's side pulls INT up
  ([SI1](https://github.com/feastorg/bread-infra/blob/main/spec/slice/slice-interface-1.md#int-and-sync)).
- With the slice's 5 V off, both translators are off and do not hold the bus.

## Pico pin map

| Pin | Net | Purpose |
| --- | --- | --- |
| GPIO2 | ESTOP_MCU | E-stop input, LOW = stop; R1 (33k) and R2 (68k) divide the bus line down (2.90 V at 4.3 V, 3.54 V at 5.25 V) |
| GPIO1 | LED | WS2812B status LED (D1) data, through R10 (430R) |
| GPIO20 | I2C_DAT | bus I2C data (I2C0 SDA), through JP2 and U2 |
| GPIO21 | I2C_CLK | bus I2C clock (I2C0 SCL), through JP1 and U2 |
| GPIO22 | INT | bus interrupt, through JP3 and U3 |
| GPIO26 | SYNC | bus sync, through JP4 and U3 |

**GPIO2 is the stack's e-stop. Never make it an output, and never switch its pull-up on.**
Driven HIGH, it hides a stop from this slice and lifts the line of every other one.
GPIO2 has no default role in the Pico SDK or in the Arduino core, so give it no other.

**Print over USB.** The SDK's `stdio_init_all()` and Arduino's `Serial1` use GPIO0 and
GPIO1 by default, and GPIO1 is the status LED. Set `pico_enable_stdio_uart(<target> 0)`
and `pico_enable_stdio_usb(<target> 1)`. GPIO0 is free. Keep GPIO1 low while the slice
has no 5 V: the LED is then unpowered.

The slice's 5 V enters the Pico's VSYS through D2 (1N5819HW Schottky, 1 A),
which keeps USB power out of the slice's 5 V; C5 and C6 decouple VSYS. All three
are fitted. VBUS, the micro-USB 5 V, stays unconnected.

The 5 V buck starts at about 7.6 V on the bus (8.1 V at most) and stops at about
6.7 V (7.4 V at most), so it stays off on a bus that only another Slice's USB feeds.
A bus dip below 7.4 V can reset the Pico, unless its own USB is plugged in.

**+3V3 budget: 300 mA** for everything outside the Pico, the limit its datasheet
recommends. With the Pico itself that is about 0.35 A through D2, by my estimate.
A design that needs more takes its own regulator from the slice's 5 V.

The Pico's USB socket faces the board's bottom edge. The printed case has no
opening for it yet: use USB with the case open.

## Status

- Built: not yet built; a template, not meant to be built as it stands. The
  silkscreen title reads "BREAD Slice / Template / SLC_TEMP / G3 r1 12-2026".
- Assembly: snap the JLC panel's rails off and sand the edge before soldering the
  hand parts; a break-off tab sits partly in front of D1.
  Hand parts: J1 (PPTC101LGBN-RC), D1 (WS2812B-4020) and A2 (Raspberry Pi Pico,
  SC0915, plus two 1x20 2.54 mm pin headers; the Pico H, SC0917, has them fitted).
  To socket A2, fit two 1x20 female headers (Sullins PPTC201LFBN-RC or equal).
- Tested: no bench records.
- Known issues: none open.

## Use

**Fit the Loaf's printed guide, supply off, and check that pin 1 meets pin 1.** One pin
off puts 12 V on the bus lines.

Copy the template into a new Slice repository, then rename the board, its
`slice.yaml` and its silkscreen title.

Firmware: none yet (`firmware/` is a placeholder). A design built from the
template reads the e-stop on GPIO2 with its internal pull-down turned off (it
lowers the divided level), and with no pull-up, as
[Slice firmware](https://github.com/feastorg/bread-infra/blob/main/spec/slice/firmware.md#e-stop-input)
requires of a G3 board.
