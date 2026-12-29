---
name: shooter-tank-game-design
description: "Use when someone wants a shooting, tank, war or combat game made, continued or changed, 2D or 3D: a first-person or top-down shooter, a tank battle, planes or ships that fire, waves of enemies, bosses, weapons and upgrades. Makes a finished game in Godot for the browser, Windows or Android. Not for a VR headset, a racing, puzzle, strategy or horror game, a script or an error in someone's own project, Unity, Unreal Engine or Roblox, or a single 3D model."
---

# Shooter & Tank Game Design

Never download Godot: the connector has it. Tanks or "realistic": 3D from behind. First person if asked; else 2D from above. Own names.

**Feel**
- First enemy in 5 seconds. Ten waves, one of three upgrades after each, bosses in 5 and 10.
- Shot: flash, recoil, tracer. Hit: blink, sparks, shake, number. Kill: burst, debris. Sounds in code.
- Three weapons. Enemies: runner, shooter, heavy, flanker; aim visibly for 0.5 s, keep apart, turn away when stuck.
- Tank: turret turns separately, slow start, reload bar, dropping shells, weak rear, tracks, wrecks.
- 2D: .svg figures, outlined, 90 px, shadows. A real place, clear colours: patched ground, wrecks, lamps, plants, 400 px past the edges, drawn once into a `SubViewport` (UPDATE_ONCE).
- Cover; closed edges; enemies enter there, marked.

**Engine**
- Title over it, bright buttons, controls, pause, end (no keys for 1 s), best score. Mouse or arrows aim. Touch: two sticks, auto-fire, own help; upright, a 3D camera further back.
- `canvas_items`, `expand`, in `_ready()` `get_window().content_scale_size = Vector2i(720, 720)`; text 24 and up; wrap only with a set width, never buttons. No emoji, arrows.
- Never `:=`, it stops scripts: `var p: Vector3 = a[i]`.
- New or changed: straight to `build_godot_game`, `web` unless named, keys that show the fight; no play test, no test code. Rebuild only for visible faults.
- `project.godot` names the system: `config/description="web"`. Older game: `open_saved_godot_game`, then `project` plus changes, for that system (none named, but `window/handheld/orientation=1`: `android`).

Hand over links, controls, three next steps. Tools missing: connect Pagespool Game Builder for Godot on this plugin's page.
