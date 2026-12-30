---
name: board-game-insert-design-for-3d-printing
description: "Use when someone wants to organize a board game, card game or role-playing kit with 3D printed parts: an insert or organizer for the game's box, trays for tokens, coins, meeples and dice, card holders for sleeved or plain cards, player trays, card boxes, dice towers and lids that hold when the box stands upright. Plans the whole box, designs each tray in OpenSCAD and gives the STL files. Also for every change to one. Not for a drawer with Gridfinity bins, the game's rules or cards themselves, a digital game, or game figures."
---

# Board Game Insert Design for 3D Printing

The connector has OpenSCAD with BOSL2: install nothing.

1. Which game, which expansions, sleeved or not. Look up the box's inside size and the list of components (publisher, BoardGameGeek files, makers of inserts) and show both as a short table; what you could not find is assumed, named and marked "measure this". Don't ask first.
2. Plan the box in layers before you draw a tray: who takes what at the table, one tray per player, one per kind of supply. Boards and rules lie on top and hold everything down. Sum up every layer against the box's inside: 1 mm air on each side, 2 mm under the lid.
3. Card slot: card size + 2 mm, sleeved cards 0.63 mm each (plain 0.32, thick sleeves 0.75), a cut-out for the thumb down to a third of the height. Tokens: floor with a round trough, radius 10, so that fingers get them out. Walls 1.6, floor 1.2, outer corners 3 mm, inner corners rounded.
4. One OpenSCAD file, a module for each tray, all from the box's size as named values. `preview_openscad_code` with everything in its place in the box, drawn as a glass wall: look at it, does it fill the box, does nothing stand in anything, does it come out by hand?
5. Then `convert_openscad_code_to_stl` for each tray by itself, open side up, at most 220 x 220 mm, with the smallest tray as the first to print.
6. A lid: 0.25 mm of air and a click nub, or it slides. Every change that makes one tray wider goes back to 4.

Hand over the files (links work 60 minutes), a list which tray holds what, where it lies, how to pack the box, and grams for all of it, roughly. No logo or picture of the game on it.

If the tool says that today's runs are used up, begin the answer with that, don't call again, and hand over the code. Tools missing: connect them on this plugin's page.
