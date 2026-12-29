---
name: replacement-part-design-for-3d-printing
description: "Use when something broke, wore out or got lost and someone wants a new one from a 3D printer: a knob, clip, gear, battery cover, cap, latch, hinge, foot or handle, or a spare part for a car, bike, appliance or toy. Says what to measure and makes an STL file. Not for buying a part or repair advice without printing, a new holder, bracket or box, a spacer by given sizes, an electronics case, or a part for CNC."
---

# Replacement Part Design

The connector has OpenSCAD with BOSL2: install nothing.

1. Make a first version at once, in the usual size of such a part. With it, list the 3 to 6 measurements that decide the fit: name in the code, assumed value, how to take it. Never call an assumed size the original one.
2. Printed holes come out narrow. Add to the measured shaft 0.2 mm to press on, 0.4 mm to turn or slide. D-shaft: ask across the flat too (often 6 and 4.5 mm).
3. Gear: include `<BOSL2/gears.scad>`, `spur_gear(mod=, teeth=, thickness=, shaft_diam=)`. Module = outside diameter / (teeth + 2), near 0.5, 0.8, 1, 1.25 or 1.5, the same as its partner's.
4. Snap arms: 1.6 to 2 mm thick, 10 mm or longer, hook 0.8 mm, rounded root, lying flat in print.
5. Strengthen the spot that broke.
6. `preview_openscad_code`, seen from the front right above, with two copies: the side that fits turned to the viewer, and as printed. Then `convert_openscad_code_to_stl`. If the tool says that today's runs are used up, begin the answer with that, don't call again, and hand over the code, which also opens in OpenSCAD on a computer.
7. Hand over the link (60 minutes), the list, print position, material (hot place or car: ASA or PETG, not PLA) and the code.

No brakes, steering, gas, mains voltage, food contact or lifting. Tools missing: connect them on this plugin's page.
