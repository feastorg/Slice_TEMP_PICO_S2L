---
title: "Testing Instructions"
description: "Bring-up steps for the parts that every Slice made from this template shares."
---

No board made from this template has been tested yet. These steps cover the shared
parts only; a Slice made from it adds its own.

1. **Look:** solder joints, and the direction of U1, U2 and U3, D1, D2, C5 and the Pico.
2. **Without the Pico, no power:** measure from +12V to ground and from +5V to ground.
   Neither may be a short.
3. **12 V on the bus socket, current limit 100 mA, still without the Pico:** +5V reads
   4.9 to 5.1 V.
4. **The buck's thresholds, still without the Pico:** raise the bus from 0 V. +5V comes on
   between 7.1 and 8.2 V. Lower it: +5V goes off between 7.4 and 5.9 V. Then, with this Slice
   alone on the Loaf and nothing on its outputs, step the bus from 4.6 V to 12 V, with an
   oscilloscope on +5V. The peak stays under 5.5 V.
5. **Fit the Pico with the power off, then power up:** +3V3 reads 3.2 to 3.4 V.
6. **E-stop:** the Pico's e-stop pin (GPIO2) reads LOW with bus pin 6 open, and HIGH with
   5 V on it through 1 kΩ. Use no internal pull-up.
7. **LED:** D1 shows red, green and blue in turn.
8. **I2C:** a controller on the bus finds the Pico, once with the bus pulled up to 5 V
   and once to 3.3 V.
9. **USB, with the 12 V off:** the Pico runs, and +5V stays well below 1 V. D2 keeps USB
   out of the slice, so the Slice may stay in the Loaf.
