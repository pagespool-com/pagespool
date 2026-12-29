---
name: open-world-game-design
description: "Use when someone wants an open world game made, continued or changed, also \"go on with\" and the name of a game made here: a city, town or island to roam on foot and by car, with missions, traffic, police and a map, a sandbox, or one like a big open world game they name, in any language (mundo abierto, monde ouvert). Makes a finished 3D game for the browser, Windows or Android. Not for a race, a horror, RPG, survival or tank game, a city builder, the landscape of a real place, Minecraft, someone's own Godot project, Unity, Unreal Engine or Roblox."
---

# Open World Game Design

Never download Godot: the connector has it. Third person, 3D. Own names.

**World**
- First one dense district of 5 by 5 blocks, or an island 300 m across; each later wish a file of its own. Fog, water or hills close the edge.
- One table of streets, houses, jobs feeds world, map, traffic.
- Houses, lamps, trees: `MultiMesh` per block. Eight kinds of house with drawn textures: brick, windows, shop fronts, awnings, roofs.
- Twelve cars, twenty people around you; 80 m behind, they return ahead. Cars brake; people flee.
- Walk, run, take any car (E): heavy, leaning, handbrake slides. Start looking along a street; the camera never enters a wall.
- Three kinds of job: deliver, chase, collect. Starts, parcels, goals are slim lights that code puts on points of the street table; typed metres end inside houses. Arrow, distance, money to spend.
- Round minimap, M opens the whole map. Low sun, haze; at night windows, lamps, headlights. Saves.

**Engine**
- Drawing is slow here, which is no refusal. Shadows from one light, six materials, no MSAA in project.godot. "too_slow": a loop, or a script builds the world too slowly.
- Title, bright buttons, controls, pause. Touch, from the start if DisplayServer.is_touchscreen_available(): stick, look area, buttons. Upright nothing overlaps: texts top left, map top right, arrow and distance below both, hints above the buttons. `canvas_items`, `expand`, in `_ready()` `get_window().content_scale_size = Vector2i(720, 720)`; text 24 and up; wrap only with a set width, never buttons. No emoji, arrows.
- Never `:=`, it stops scripts: `var p: Vector3 = a[i]`.
- New or changed: straight to `build_godot_game`, `web` unless named, keys that show play; no play test. `if OS.has_feature("editor")`: start beside what is new, for the pictures. Rebuild only for faults you see.
- `project.godot` names the system: `config/description="web"`. Older game: `open_saved_godot_game`, then `project` plus changes, for that system (none named, but `window/handheld/orientation=1`: `android`).

Hand over links, controls, three next steps. Tools missing: connect Pagespool Game Builder for Godot on this plugin's page.
