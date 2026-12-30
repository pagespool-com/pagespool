---
name: step-file-cnc-part-design
description: "Use for every part that a machine shop, a CNC mill or a lathe makes, and for every STEP file: a plate, shaft, mount, bracket, holder, bearing block, adapter, coupler, spacer, flange or housing in aluminium, steel or plastic, milled or turned, also for an online machining service. Gives the STEP file and the workshop drawing with holes, threads and fits. In any language. Not for something that goes to a 3D printer, feeds and speeds, G-code, a circuit board, a floor plan or a sculpted figure."
---

# STEP file and CNC part

Design it at once with `make_cad_part_with_freecad`: one call checks the solid and gives the STEP file, the FreeCAD project and a picture. Take standard sizes (NEMA, ISO, DIN) for what is missing. A wish that can't be made as asked: build the nearest version that can and say what you changed.

- Milled: inside corners with a radius of 3 mm or more, walls from 1.5 mm, everything reached from one or two sides. Turned: steps, bores and keyways, no square pockets.
- Holes: clearance (M5 5.5, M6 6.6) or the tap drill (M5 4.2, M6 5.0). Threads are not in a STEP file, so they go on the drawing.
- Outer edges broken by 0.5 mm, last.

Script: named measurements at the top, one solid labelled `Result`. `valid` must be true, `solids` 1, `size_mm` as planned, and the picture must show every hole.

The connector's sheet has outer sizes only. So make the drawing in your workspace, one PDF page with top and side view, every hole with position, diameter, thread and depth, fits such as 8 H7, material and general tolerance ISO 2768-m. Look at it: no text on a line or another text.

Hand over the STEP link, the drawing, what you assumed, and that strength was not calculated. No tool: connect Pagespool for FreeCAD on this plugin's page.
