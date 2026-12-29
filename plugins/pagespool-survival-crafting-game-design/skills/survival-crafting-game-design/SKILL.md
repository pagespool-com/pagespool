---
name: survival-crafting-game-design
description: "Use when someone wants a survival or crafting game made, continued or changed, 2D or 3D: stranded on an island, gathering wood and stone, crafting tools, building a base, hunger, zombies or monsters at night. Makes a finished game in Godot for the browser, Windows or Android. Not for a build, mod or world for Minecraft itself, a farm or factory business game, real survival advice, a script or an error in someone's own project, Unity or Roblox."
---

# Survival & Crafting Game Design

Never download Godot: the connector has it. From above in 2D unless 3D is asked. Own names.

**Rules**
- A new island each game, starting on the beach: forest, rock, water; hundreds of things.
- Day 90 s, night 45: dark, light only near fire or torch. Fires burn down. Enemies shun light, from night 3 less, break walls; each night brings a new one.
- At most three bars: health, hunger, warmth. No starving within three minutes.
- Eight recipes, each opening the next: axe, fire, pick, wall, spear, door, torch, bed. Show what is missing; one line names the next step.
- Build on a grid, ghost green or red.
- 2D figures, things: .svg with outline, light, shadow.
- Trees shake, fall, pieces fly to you; sound in code.
- An end: seven nights, or a boat, finished after night three at the earliest (no keys for 1 s). Saves every morning in `user://`.

**Engine**
- Title, bright buttons, controls, pause, end. Bars and texts on dark panels. Touch: stick, action, large recipes, own help.
- `canvas_items`, `expand`, in `_ready()` `get_window().content_scale_size = Vector2i(720, 720)`; text 24 and up; wrap only with a set width, never buttons. No emoji, arrows.
- Never `:=`, it stops scripts: `var p: Vector2 = a[i]`.
- New or changed: straight to `build_godot_game`, `web` unless named, keys that show play; no play test, no test code. Rebuild only for visible faults.
- `project.godot` names the system: `config/description="web"`. Older game: `open_saved_godot_game`, then `project` plus changes, for that system (none named, but `window/handheld/orientation=1`: `android`).

Hand over links, controls, three next steps. Tools missing: connect Pagespool Game Builder for Godot on this plugin's page.
