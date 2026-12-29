---
name: 2d-game-design
description: "Use when someone wants a 2D game made, continued or changed: a top-down or space shooter, puzzle, arcade, fighting, card, idle or adventure game seen from above or from the side. Also for \"go on with\" and the name of a game made here. Makes a finished game that runs in the browser, on Windows or on Android. Not for a 3D game, a board game to print, a 2D drawing or floor plan, a script or an error in someone's own Godot project, Unity or Roblox."
---

# 2D Game Design

The connector builds it in Godot: never download Godot, never write HTML instead.

- No kind named: choose. Big idea: one finished part.
- Stretch `canvas_items`, aspect `expand`, in `_ready()` `get_window().content_scale_size = Vector2i(720, 720)`; text size 24 and up. The scene fills wide and upright windows, no plain borders. Seen from above: a real place in clear colours, patched ground, plants, things lying about, never a bare grid. Accents work, no emoji or arrows.
- Figures: .svg files with outline, gradient, highlight (code-drawn edges are jagged). One palette, shadows, three moving background layers.
- Actions answer at once: squash, flash, crumbs, shake, coded sound.
- Three levels or waves, each with something new, upgrades between them, a boss or last puzzle.
- Shooter: mouse aims, touch aims at the nearest; announced attacks. Puzzle: undo, levels built backwards from the solution. Two players: one keyboard.
- Title: hero large before the scene, controls, one bright button. Score, end, restart, saved best score.
- Never `:=`, it often stops the script; write `var p: Vector2 = points[i]`. A dictionary gets all its keys when it is made.
- Keys 1, 2, 3 jump to the last level, boss, end, only `if OS.has_feature("editor")`.
- Straight to `build_godot_game`; default `web`. Its test sees 4 seconds, so `keys`: start at 0.3, then 1, 2, 3 at 1.2, 2.2, 3.2 (pictures at 2, 3, 4). No second run without a visible fault or error.
- `project.godot` names the system: `config/description="web"`. Saved game: `open_saved_godot_game`, then `project` plus changes, for that system (none named, but `window/handheld/orientation=1`: `android`).

Hand over links, controls and three fitting next steps. Tools missing: connect Pagespool Game Builder for Godot on this plugin's page.
