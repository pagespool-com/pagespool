---
name: tabletop-terrain-design-for-3d-printing
description: "Use when someone wants terrain, scenery or tiles for a tabletop game or a model landscape to print on a 3D printer: dungeon tiles, walls, doors, stairs, ruins, towers, bridges, trenches, hills, houses, hex tiles, scatter pieces, buildings for a model railway, also as a set whose pieces click together. Designs them in OpenSCAD with stone, brick and wood on them and gives the STL files. Also for every change to one. Not for figures of people or monsters, a map to look at, terrain in a video game, or the rules of a game."
---

# Tabletop Terrain Design for 3D Printing

The connector has OpenSCAD with BOSL2: install nothing.

1. Don't ask first. Assume and name the scale: 28 to 32 mm figures, 1 inch squares, walls 50 mm high and 8 thick, doors 25 x 40; model railway HO 1:87, N 1:160, OO 1:76.
2. A set is one system: one tile size, one joint, one wall height. Write a module for each kind of piece from the same values, so that all fit all. Joint: a loose clip or 5 x 2 mm magnets, 0.25 mm of air, a test pair first.
3. Never smooth: stones of uneven size with `rands(…, seed)`, set back joints 0.8 wide and 0.6 deep, corners broken off, planks with grain, nails. Ruins: the upper edge breaks along the joints of the stones, with rubble at the foot. Details under 0.4 mm are lost.
4. It prints without supports: walls flat on their back or upright with a foot, arches pointed or 45 degrees, floors face up.
5. `preview_openscad_code` with the pieces put together as a small scene; look at it as a player: does it read as stone, does a figure fit, do the pieces line up? Mend it, then `convert_openscad_code_to_stl` for each kind of piece, or a plate of them up to 220 x 220 mm.
6. Every wish for another piece is a new module in the same set.

Hand over the files (links work 60 minutes), how many of each piece the scene needs, layer height, and one line on painting. No names or signs of a game's maker on the pieces.

If the tool says that today's runs are used up, begin the answer with that, don't call again, and hand over the code. Tools missing: connect them on this plugin's page.
