---
name: platformer-game-design
description: "Use when someone wants a platformer, jump and run or side-scroller made, continued or changed: a hero who runs, jumps, climbs, collects coins and beats enemies, or a game like a famous jump and run with an own hero. Also for \"go on with\" and the name of a game made here. Makes a finished game with levels and a boss that runs in the browser, on Windows or on Android. Not for a game without jumping, a 3D game, one jump script or an error in someone's own Godot project, Unity or Roblox."
---

# Platformer Game Design

The connector builds it in Godot: never download Godot, never write HTML instead.

- Full speed after 0.1 s; jump works 0.1 s after the edge, 0.12 s early counts, letting go cuts it; falls 1.6 times faster.
- Levels are rows of letters, one body per tile row. Jump 3 tiles high, 4 wide: gaps at most 3, steps at most 2; springs lift, never cross gaps.
- Three one-minute levels, each shows one new thing, first safely. Coins draw the jump. Checkpoints and flag count at any height. Boss: three announced attacks.
- Stretch `canvas_items`, aspect `expand`, in `_ready()` `get_window().content_scale_size = Vector2i(720, 720)`; text size 24 and up. The scene fills wide and upright windows, no plain borders. Touch buttons; accents work, no emoji or arrows.
- .svg files with gradients: hero, enemies, ground tiles, coins, trees, clouds; three moving background layers.
- Title: hero large, controls. Icons for coins, hearts; end, restart, squash, dust, coded sounds.
- Never `:=`, it often stops the script; write `var p: Vector2 = points[i]`. A dictionary gets all its keys when it is made.
- Keys 1, 2, 3 jump to level 2, boss, end, only `if OS.has_feature("editor")`.
- Straight to `build_godot_game`; default `web`. Its test sees 4 seconds, so `keys`: start at 0.3, then 1, 2, 3 at 1.2, 2.2, 3.2 (pictures at 2, 3, 4). No second run without a visible fault or error.
- `project.godot` names the system: `config/description="web"`. Saved game: `open_saved_godot_game`, then `project` plus changes, for that system (none named, but `window/handheld/orientation=1`: `android`).

Hand over links, controls and three fitting next steps. Tools missing: connect Pagespool Game Builder for Godot on this plugin's page.
