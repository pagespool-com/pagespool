---
name: electronics-case-design-for-3d-printing
description: "Use when someone wants a case, enclosure, housing or project box to print on a 3D printer for electronics: a Raspberry Pi, ESP32, Arduino, Pico or a circuit board of their own, with openings for USB, HDMI, a display, buttons, a fan or a battery. Makes the base and the lid as an STL or 3MF file. Not for a phone case, an ordinary box, a wall mount alone, a wiring diagram, checking a KiCad board, or a CNC part."
---

# Electronics Case Design

Never install OpenSCAD: the connector has it. Don't ask first; name what you assumed.

Published sizes in mm, seen from above, origin at the lower left corner of the board:

```
Pi 4 B     85 x 56, holes 2.7 at x 3.5 61.5, y 3.5 52.5. Edge y=0: USB-C x 11.2, micro HDMI 26 39.5, audio 54. Edge x=85: USB y 9 27, Ethernet 45.75. SD: edge x=0, below, y 28
Pi 5       board, holes, SD as Pi 4 B. y=0: USB-C 11.2, micro HDMI 25.8 39.2. x=85: Ethernet 10.2, USB 29.1 47. x=0: LED y 13.3, power button 18.4
Pi 3 B+    board, holes, SD as Pi 4 B. y=0: micro USB 10.6, HDMI 32, audio 53.5. x=85: Ethernet 10.25, USB 29 47
Pi Zero 2 W  65 x 30, holes 2.7 at x 3.5 61.5, y 3.5 26.5. y=0: mini HDMI 12.4, USB 41.4, power 54. SD: edge x=0, y 17
Pico       51 x 21, holes 2.1 at x 2 49, y 4.8 16.2. x=0: micro USB y 10.5
Arduino Uno R3  68.6 x 53.3, holes 3.2 at (14, 2.5) (15.2, 50.8) (66, 7.6) (66, 35.6). x=0: power y 7.6, USB-B 38
ESP32-DevKitC V4  48.3 x 27.9, no holes; antenna 6 mm past one short edge, USB in the middle of the other
Height above the board: USB-A 16, Ethernet 13.5, pins 8.5, USB-C 3.2, micro HDMI 3, audio 6
```

- Another board: the maker's drawing if you find one. ESP32 copies differ: named parameters, and ask to compare.
- Board on posts 4 mm high, 0.5 mm gap to the wall, wall 2 mm. No holes: ledges and corner stops.
- Openings 1 mm larger per side, and they run up to the rim of the base, or the board can't be put in; tongues on the lid close them. Openings less than 4 mm apart become one.
- Lid: rim with 0.2 mm gap per side. Vents. Fan 40 mm: holes 32 mm apart.
- First `preview_openscad_code`: base with a green board and its ports as blocks, and the lid floating above. The view is from the front right, so turn the ports there. Every port in its opening?
- `convert_openscad_code_to_stl`: base and lid side by side on z = 0, no supports.
- If the tool says that today's runs are used up, begin the answer with that, don't call again, and hand over the code, which also opens in OpenSCAD on a computer.
- Hand over the link (60 minutes), screws, assumed sizes, the code.

No case for mains voltage: say so. Tools missing: connect them on this plugin's page.
