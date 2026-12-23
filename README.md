# Slice Template: Pico, Small, 2-Layer (TEMP_PICO_S2L)

A starting point for new BREAD Slice designs, not a board to manufacture on
its own. It carries the parts every G3 slice shares: the bus socket, the
AP63205 12 V to 5 V buck, a WS2812B status LED, the e-stop divider and solder
jumpers that link each bus line to a Raspberry Pi Pico. The rest of the board
is free for the new design.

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

The Pico's GPIO are 3.3 V and not 5 V tolerant, and all four lines reach them
with no level shifter. Until that is fixed, cut JP1-JP4 before using the board
on a 5 V bus.

## Pico pin map

| Pin | Net | Purpose |
| --- | --- | --- |
| GPIO0 | ESTOP_MCU | E-stop input, LOW = stop; R1 (33k) and R2 (68k) divide the bus line down (2.90 V at 4.3 V, 3.54 V at 5.25 V) |
| GPIO1 | LED | WS2812B status LED (D1) data |
| GPIO20 | I2C_DAT | bus I2C data (I2C0 SDA), through JP2 |
| GPIO21 | I2C_CLK | bus I2C clock (I2C0 SCL), through JP1 |
| GPIO22 | INT | bus interrupt, through JP3 |
| GPIO26 | SYNC | bus sync, through JP4 |

The slice's 5 V enters the Pico's VSYS through D2 (BAT54WS Schottky, 100 mA
average), which keeps USB power out of the slice's 5 V; C5 and C6 decouple
VSYS. All three are fitted. VBUS, the micro-USB 5 V, stays unconnected.

## Status

- Built: not yet built; a template, not meant to be built as it stands. The
  silkscreen title reads "BREAD Slice / Template / SLC_TEMP / G3 r1 12-2026".
- Assembly: snap the JLC panel's rails off and sand the edge before soldering the
  hand parts; a break-off tab sits partly in front of D1.
  Hand parts: J1 (PPTC101LGBN-RC), D1 (WS2812B-4020) and A2 (Raspberry Pi Pico,
  SC0915, plus two 1x20 2.54 mm pin headers; the Pico H, SC0917, has them fitted).
  To socket A2, fit two 1x20 female headers (Sullins PPTC201LFBN-RC or equal).
- Tested: no bench records.
- Known issues:
  [#13](https://github.com/feastorg/Slice_TEMP_PICO_S2L/issues/13) (no I2C
  level shifter between the bus and the Pico).

## Use

Copy the template into a new Slice repository, then rename the board, its
`slice.yaml` and its silkscreen title.

Firmware: none yet (`firmware/` is a placeholder). A design built from the
template reads the e-stop on GPIO0 with its internal pull-down turned off (it
lowers the divided level), and with no pull-up, as
[Slice firmware](https://github.com/feastorg/bread-infra/blob/main/spec/slice/firmware.md#e-stop-input)
requires of a G3 board.
