---
name: 3d-horror-game-design
description: "Use when someone wants a horror or scary game made, continued or changed, also when they only say \"horror game\": dark rooms, a torch or flashlight, a haunted house, a monster that hunts you, zombies in the dark, an escape. Makes a finished game in Godot for the browser, Windows or Android. Not for a VR headset, a horror story, film or picture, other kinds of games, a script or an error in someone's own project, Unity, Unreal Engine or Roblox, or a single 3D model."
---

# 3D Horror Game Design

Never download Godot: the connector has it. First person in 3D by default. Own names.

**Fear**
- Weak blue ambient, flickering lamps. Flashlight on F: strong, wide, soft edge, battery, spares. Shadows: only it and one lamp.
- Grimy walls: `NoiseTexture2D`, also as normal map, uv1_triplanar. Floors in big pieces. Fire: noise shader on billboards, embers.
- Letter map: 10 furnished rooms with loops.
- Five things, far apart, then the exit; each wakes the hunter more. Another task wished: that one, at most ten minutes, failing loses.
- It patrols, hears running, sees light, chases, loses you; each state lasts two seconds, or it freezes. For 30 s it stays far away. Lockers hide you.
- Its body: capsules, spheres; tall, crooked, long arms, torn jaw, glowing eyes.
- Sound in code: drone, steps, creaks, heartbeat as it nears.
- Three one-time scares. Caught: its face, one key restarts.

**Engine**
- Title: a lit picture of its own, never black: red-lit corridor, the hunter large in the middle, name above it, texts below it, one bright button. Pause, end. Mouse or arrows look. Touch: stick, look area, large buttons.
- `canvas_items`, `expand`, in `_ready()` `get_window().content_scale_size = Vector2i(720, 720)`; text 24 and up; wrap only with a set width, never buttons. No emoji, arrows.
- Never `:=`, it stops scripts: `var p: Vector3 = a[i]`.
- New or changed: straight to `build_godot_game`, `web` unless named, flashlight on; no play test, no test code. Rebuild only for visible faults.
- `project.godot` names the system: `config/description="web"`. Older game: `open_saved_godot_game`, then `project` plus changes, for that system (none named, but `window/handheld/orientation=1`: `android`).

Hand over links, controls, three next steps. Tools missing: connect Pagespool Game Builder for Godot on this plugin's page.
