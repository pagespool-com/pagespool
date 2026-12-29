---
name: 3d-home-design
description: "Use when someone wants to see a house, flat, room, kitchen or bathroom in 3D and walk through it: a dream house, a new home, a renovation (maison en 3D, Haus in 3D). Homes made here are saved: also open it to go on with a house, apartment or room they name, for another wall, window, sofa, colour or light. Makes a walk-through in Godot for the browser, Windows or Android. Not for a floor plan on paper, a PDF or DWG, a house in Minecraft, a model to print, a game, a photo, building law or costs."
---

# 3D Home Design

The connector builds it in Godot; never download it. A walk-through, no game, no title screen.

**House**
- Plan first, in metres: rooms share walls, each with door and window. Given measures exactly. Outer walls 0.3, inner 0.12, ceiling 2.5, doors 0.9 x 2.1.
- `home.gd` holds only tables (rooms, walls, openings, furniture, colours, views); `main.gd` builds from them.
- Walls: boxes around each opening, no CSG. Frames, glass, sills, skirting; doors stand open, flat against a wall.
- Furniture in real sizes, 8 parts and more, rounded by one bevel mesh function, joined to one mesh per piece (`SurfaceTool`); 0.8 m free to walk. Plants: 40 bent leaves. Fine shaders for planks, tiles, fabric. Dark green lawn, hedge, trees, haze.
- Light, bright by day or walls turn grey: ambient 0.4, SSAO, filmic, exposure 1.1; behind each window an `OmniLight3D` with shadow as daylight (0.8 at noon, in a small room shared by its windows; warm at dusk); sun by the hour, in at the largest window; warm lamps from 17:00. White walls and tops 0.75, light wood, clear colours. Far rooms' lights off: under 1,000 draw calls.
- Starts at 15:00 in the largest room, eyes at 1.6 m, looking along it, nothing in the way. Keys or stick walk, dragging looks, walls stop you. Buttons: rooms, Plan (from above, whole also upright, no ceilings, names, m2, lengths), hour 6 to 22.
- In the test (`OS.has_feature("editor")`) flood the floor with the wall check and print each room view it doesn't reach. No graphics card there: no MSAA, SSAO or shadows; never MSAA in `project.godot`. Never dual paraboloid lamp shadows: on the web such lamps stay dark.

**Engine**
- `canvas_items`, `expand`, in `_ready()` `get_window().content_scale_size = Vector2i(720, 720)`; text 24, buttons 72 high, wrapping. No emoji, arrows.
- Never `:=`, write the type.
- Straight to `build_godot_game`, `web` unless named, `keys` for a second room and the plan. Again only for visible faults or a room not reached.
- `project.godot` names the system: `config/description="web"`. Made before: `open_saved_godot_game`, then `project` plus changes, for that system.

The last message holds both links, controls, what you assumed, three next steps; never end on what you will do. Tools missing: connect Pagespool Game Builder for Godot on this plugin's page.
