---
name: holder-mount-design-for-3d-printing
description: "Use when someone wants a 3D printed part that holds, hangs, mounts, clips or joins one thing to another: a holder, wall mount, bracket, clip, hook, cradle, phone or tablet stand, hose or tool adapter, for a named object or place. Makes an STL or 3MF file that fits both. Not for a box, a case for electronics, Gridfinity or drawer organizers, a copy of a broken part, a spacer or other single part, a STEP file or CNC part, or a figure."
---

# Holder & Mount Design

The connector has OpenSCAD with BOSL2: install nothing.

1. Don't ask first. Look up a named object's size or take the usual one, as named parameters.
2. Both ends must fit: object and place. `echo()` each gap.
   - Slide-in: 0.3 mm gap per side. Snap clip: opening 85 % of the diameter, arms 2.4 mm.
   - Screw holes: M3 3.4, M4 4.5, M5 5.5, M6 6.6, M8 9 mm, with a free way for the screwdriver.
   - 8040 extrusion: slots 40 mm apart on the wide side.
3. Best is one side profile, extruded and printed lying down: the layers run along the arm and don't split. Keep it light: 25 to 40 mm wide. Flat on z = 0, no supports, inner corners rounded.
4. `preview_openscad_code`, seen from the front right, walls at the back: one copy in use, with object and place as simple shapes in other colours, one as printed. Does the object go in? Is a screw blocked?
5. `convert_openscad_code_to_stl` with the printed copy only. If the tool says that today's runs are used up, begin the answer with that, don't call again, and hand over the code, which also opens in OpenSCAD on a computer.
6. Hand over the link (60 minutes), assumed sizes, print position, material, and the code, with a switch that makes a thin slice to try the fit.

Say that strength isn't calculated. Nothing that holds people or hangs above them. Tools missing: connect them on this plugin's page.
