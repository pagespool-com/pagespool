---
name: 2d-game-map-tileset-design
description: "Use when someone wants a map, a tileset, tiles or a level for a 2D game seen from above: village, farm, forest, island, town, dungeon, cave, room or shop in pixel art, for an RPG, farming, survival or adventure game, in Godot, Tiled or any other engine, in any language. Open it before asking or drawing anything: what is missing gets chosen. Maps made here are saved: also open it to change one or make the next room or region in the same style. Not for a whole game that can be played, a platformer level from the side, 3D terrain, a real place, or a map to print for a board game."
---

# 2D Game Map & Tileset Design

`make_tile_map` draws the tileset and lays the map with it. Never draw tiles or maps by hand in code or as SVG. Little said: choose and make, don't ask. **At most three runs, then an answer.**

- A place tells a story in one look: where one comes in, what stands in the middle, what is hidden at the edge. Give it one landmark (well, big tree, tower, altar) and two or three smaller spots, with calm ground between them.
- Outside, from lowest to highest: water, sand, path, field, grass. Paths two cells wide that bend and widen into a small square before doors; shores that wander; trees or rock along the border, so that nobody walks off the map. Trees in groups of three to seven, of two kinds, never in rows, not on paths.
- Inside: `void` around the room, a floor (planks, flagstone, carpet), walls as things of one cell with a high front; furniture along the walls, the middle free, each room with a door to walk through.
- 24 x 16 cells for a room or a first look, 32 x 21 to 40 x 28 for a village. Write the rows with care: all equally long. Count the cells before you place things on them, and put a door where a path ends.
- Things: 6 to 12 kinds in large simple forms, door and windows on the front (+z). A large roof needs rows of tiles in a second tone, or it looks empty. Two tones of each material, one bright accent. Tops and roofs come out in the hex as given, fronts darker.
- `walk` from the entrance to every door, chest and exit, in every call.

Look at the picture as a player: an empty corner, a row that looks planted by a machine, a house without a path, something cut off at the rim? Read THE WAY and LOOK AT in the answer: a place that cannot be reached is mended before you answer. A change is a short call: `project` with the id, and only what is different.

The last message: the link to the ZIP first, what the map holds, the size of a cell, one line on how to open it in their program. The files were tried in Tiled and Godot 4; for another engine name the PNGs and the JSON and say that nobody has tried it there. Then one question with three next steps that fit: the inside of the house, the next region, or the person who walks there (`make_sprite_sheet`, view `top_down_4`, 24 to 32 pixels for cells of 16).

Tools missing: connect Pagespool Pixel Art for Games on this plugin's page.
