---
name: sprite-sheet-design-for-2d-games
description: "Use when someone wants a sprite, a sprite sheet or animation frames of a character, enemy, person or animal for a 2D game: walking, running, jumping, attacking, idle, in pixel art or smooth, from the side, top-down in 4 or 8 directions, or isometric, for Godot or any other engine, in any language. Open it before asking or drawing anything: what is missing gets chosen. Figures made here are saved: also open it to change one, add movements or make the next character in the same style. Not for a whole game that can be played, tiles and maps, a logo or icon, or a 3D file such as GLB."
---

# Sprite Sheet Design for 2D Games

`make_sprite_sheet` films all frames from one jointed figure, so face, clothes and colors stay the same from frame to frame. Never draw frames by hand in code or as SVG. Little said: choose and make, don't ask. **At most three runs, then an answer.**

- `view`: platformer or fighter `side`; role-playing, farm, survival or roguelike `top_down_4`; free movement `top_down_8`; isometric map `isometric_4`. Nothing said: `side`.
- `pixels`: 32 for a retro look, 48 to 64 usual, 96 to 128 large and detailed. Their tile size decides: a person is one and a half to two tiles high.
- `body`, `outfit`, `hair`, `paint`: small figures read by shape and color. `build` head 1.35 to 1.6; hair, top and trousers far apart in light and dark. What tells who it is comes as a large simple shape by `script`: hat, cape, sword, shield, bag. A hood hides the hair and the face from above.
- `moves`: idle, walk, run at the start; a hero also jump, attack, hit, death; an enemy idle, walk, attack, death; a villager idle, walk, talk. Eight fit in a sheet, fewer when the figure is large and has eight directions; the rest go into a second call with `project`.
- `palette`: 16 at 32 pixels, 24 at 64, 32 to 48 above. Characters of one game share view, pixels, palette, outline and proportions.

Look at the enlarged sheet as the player will see it: is it clear in one second who this is and what it does, does the face stand out, does a tool stay in the hand? If not, change `build`, colors or the shape and run again with `project`, sending only what is different, before you answer.

The last message: the link to the ZIP first, then the GIF, the movements by name, the size of a cell and the pixel of the ground in it. The files were tried in Godot 4; for another engine name the PNG and the JSON and say that nobody has tried it there. Then one question with three next steps that fit: the enemy or companion in the same style, more movements or directions, or the map this figure walks on (`make_tile_map`).

Tools missing: connect Pagespool Pixel Art for Games on this plugin's page.
