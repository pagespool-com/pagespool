---
name: pixel-art-game-design
description: "Use when someone wants a pixel art, retro, 8-bit or 16-bit game made, continued or changed: a virtual pet, farm, dungeon, platformer, role-playing game or anything else that should look like pixels. Also for \"go on with\" and the name of a game made here. Makes a finished game that runs in the browser, on Windows or on Android. Not for a pixel picture, sprite or icon without a game, a game that doesn't say pixel or retro, a 3D game, or a script or error in someone's own Godot project."
---

# Pixel Art Game Design

The connector builds it in Godot: never download Godot, never write HTML instead.

- In project.godot: viewport 320x180, window override 1280x720, stretch `viewport`, aspect `expand`, `textures/canvas_textures/default_texture_filter=0`, `theme/default_font_antialiasing=0`. In `_ready()` and on size_changed of `w`, the `get_window()`: `w.content_scale_size = w.size / maxi(1, mini(w.size.x, w.size.y) / 180)`. Play area, texts, buttons fit 180x180; trees, houses, water fill the rest. Text size 10 or 16, plain on dark panels: a shadow or outline smears letters this small; accents work, no emoji or arrows.
- Sprites: equally long rows of letters, 16 colors, dark outline, shading, two frames; figures 16-32 pixels, pets 48. Keep textures in variables: made inside `_draw()` they turn white.
- Pet: needs fall while away (`user://`), its face shows them. Farm: plant, water, sell, unlock. Dungeon: rooms, key, boss. Platformer: three 200-tile levels.
- Title with controls, goal, end, restart. Hits flash, shake, beep.
- Never `:=`, it often stops the script; write `var p: Vector2 = points[i]`. A dictionary gets all its keys when it is made.
- Keys 1, 2, 3 jump to a late level, boss, end, only `if OS.has_feature("editor")`.
- Straight to `build_godot_game`; default `web`. Its test sees 4 seconds, so `keys`: start at 0.3, then 1, 2, 3 at 1.2, 2.2, 3.2 (pictures at 2, 3, 4). No second run without a visible fault or error.
- `project.godot` names the system: `config/description="web"`. Saved game: `open_saved_godot_game`, then `project` plus changes, for that system (none named, but `window/handheld/orientation=1`: `android`).

Hand over links, controls and three fitting next steps. Tools missing: connect Pagespool Game Builder for Godot on this plugin's page.
