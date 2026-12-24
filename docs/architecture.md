---
title: "Architecture Overview"
description: "What the template provides: power, bus, planes and placement."
---

This page describes the template. A Slice made from it replaces this page with its
own design. The pin map, the jumpers and the assembly notes are in the
[README](../README.md).

## Power

| Rail | From | Feeds |
| --- | --- | --- |
| +12V | bus pins 2 and 9 | the buck U1; free for the new design |
| +5V | U1, an AP63205 buck, 2 A at most; on from about 7.6 V on the bus (R11, R12) | the Pico's VSYS through D2, the status LED, the translators' enable |
| +3V3 | the Pico's own regulator | the 3.3 V side of the level translators; 300 mA at most outside the Pico |

The ground is a pour on the bottom. The bus's power ground, GNDPWR, joins GND at the net
tie NT1 only.

## Bus

The bus may run at 5 V or 3.3 V. Two PCA9306 translators, U2 and U3, hold the Pico's
pins at 3.3 V. JP1 to JP4 cut a bus line from the Pico. The e-stop line is only
divided, by R1 and R2: LOW or open means stop.

## Placement

The bus socket, the mounting holes, the buck, the status LED and the Pico are where
bread-infra's [board formats](https://github.com/feastorg/bread-infra/blob/main/spec/slice/formats.md)
put them: do not move them. The Pico's USB socket faces the bottom edge. JLC's parts
are on both sides, so an order is two-sided.
