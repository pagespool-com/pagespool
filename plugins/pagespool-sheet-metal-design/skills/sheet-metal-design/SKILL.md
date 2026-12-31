---
name: sheet-metal-design
description: "Use for every part that is bent or folded from sheet metal, in steel, stainless, aluminum, copper or brass: a bracket, enclosure, chassis, tray, cover, U channel, hat channel, drip edge or panel with flanges (Blechteil, Abkantteil, tôle pliée, chapa doblada). Also for its flat pattern, flat length or blank, a DXF to laser cut and bend, bend allowance, bend deduction, K factor, a hole near a bend, or the order of bends on a press brake, and for each change. Folds and unfolds the part with a tool instead of adding up sizes. Not for a flat plate or sign without bends, a milled or 3D printed part, or a part that already lies there as a file."
---

# Sheet Metal Design

`fold_sheet_metal_with_freecad` folds the part, unfolds it and tries the bends on a press brake. Never work out a flat length yourself, also not for a short question: the tool answers it with the formula and the files.

1. Don't ask first. Assume and say so: outside sizes, mild steel of 1.5 mm, 90 degrees. Leave out `inside_radius` and `k_factor` unless the person or their shop gave them.
2. The largest face is the base, and every flange has a name and sits on the base or on another flange. A lip makes a thin wall stiff. Holes 2.5 thicknesses and more from the end of a bend, sharp free corners rounded, room for the screwdriver.
3. Read the answer and look at both pictures. What stands in something, sits too near to a bend or can't be bent: mend it with one more call, or leave it and name it.
4. No order of bends: a wider base, a lower wall, a lip turned outward, or two parts that are riveted. Try it with the tool.
5. Each change is a call with `part_id` and only what is different. A lid that has to fit is a part of its own: 0.5 mm of air on each side.

The last message: the DXF link first, then the drawing and the STEP file (60 minutes); the size of the flat sheet; material, thickness, inside radius and K factor, and which of them you assumed; the order of the bends, or that there is none; that a test piece is bent with the shop's own tools before the sheet is cut; that loads were not calculated. Never call it ready to produce. It is saved, so any later chat can go on with its `part_id`.

No tool: connect Pagespool for FreeCAD on this plugin's page.
