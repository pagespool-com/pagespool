---
name: 3d-level-design-for-games
description: "Use when someone asks for a level, map, scene, world or environment for their game, also a redesign. Open it before asking anything: missing engine, setting, size or files are no reason to wait. Places made here are saved: also open it to go on with a level, station, cave or town they name. Streets, castles, race tracks. Makes a 3D place in Godot to walk through and a GLB file for Unity, Unreal or Roblox. Not for a whole game with a goal, a real landscape, a Minecraft map, 2D, a 3D model or a home."
---

# 3D Level Design for Games

The connector builds it in Godot; never download it. A place, no enemies, no score. Little said: choose, don't ask.

- Plan first: what the player does here, three zones that look different, a landmark seen from most of them, a loop, a side way with a find, start, goal. 60 to 120 m across.
- `level.gd`: the plan as tables, all built under one node `Level`, a child per zone.
- Shapes of this place, never plain boxes: caves, rocks from a mesh pushed by noise along a `Curve3D`; arches, vaults, towers from `SurfaceTool`; pipes, cables along curves; walls with plinth, trim, damage; 12 kinds of props. No CSG.
- `StandardMaterial3D`, textures of 512 px made in code, dirt at the edges. The GLB loses shaders.
- One key light with shadows, lamps on the way, the goal brightest, fog, SSAO, filmic. Nothing burns out or drowns in black.
- Spheres 16 x 8, repeated pieces in a `MultiMesh`: under 400 draw calls, 300,000 triangles.
- Doors 1.2 x 2.2, steps 0.2 or ramps. In the test (`OS.has_feature("editor")`) a hidden body of the player's size runs each route at 30 m/s and prints where it sticks. No graphics card there: no MSAA, SSAO, glow or shadows; never MSAA in `project.godot`. Never dual paraboloid lamp shadows: on the web such lamps stay dark.
- Starts facing the landmark. WASD or stick, drag looks, Shift, Space; a fall puts you back. Buttons: zones, Map (from above, whole also upright, names, routes), Save GLB (`GLTFDocument`, append_from_scene(), generate_buffer(), JavaScriptBridge.download_buffer()).

**Engine**
- `canvas_items`, `expand`, in `_ready()` `get_window().content_scale_size = Vector2i(720, 720)`; text 24, buttons 72 high, wrapping. No emoji, arrows.
- Never `:=`, write the type.
- Straight to `build_godot_game`, `web` unless named, `keys` for a second zone and the map. Again only for visible faults.
- `project.godot` names the system: `config/description="web"`. Made before: `open_saved_godot_game`, then `project` plus changes, for that system.

The last message holds both links, controls, the way into their engine (Godot: the project; others: the GLB), three next steps; never end on what you will do. Tools missing: connect Pagespool Game Builder for Godot on this plugin's page.
