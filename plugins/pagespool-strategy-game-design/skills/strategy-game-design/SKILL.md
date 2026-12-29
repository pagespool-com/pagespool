---
name: strategy-game-design
description: "Use when someone wants a strategy game made, continued or changed: tower defense, turn-based tactics, a war, empire or diplomacy game, city building or managing a colony, or one like a known strategy game they name. Makes a finished game that runs in the browser, on Windows or on Android. Also when they go on with a game by its name ('go on with Mossgate Defense: a new tower'). Not for an RPG with heroes and quests, a 3D game, a board or card game to print, tips for a game somebody plays, a script or an error in someone's own Godot project, Unity or Roblox."
---

# Strategy Game Design

Build it at once with Pagespool Game Builder for Godot: one map, ten minutes. Own names.

- Cards over the map: name, goal, Start; result, Again.
- Choices show price and effect before the tap: range, damage, the enemy's next move.
- Tower defense: fast, blast, slow, far towers, two upgrades, sell; runners, armour, boss; ten waves, the next shown; speed button.
- Tactics: 9x9, four a side, ground that counts, eight turns.
- Diplomacy, city: twenty turns, three goods, one dilemma each. Neighbours remember and say why.
- Doing nothing loses early, a sensible plan just wins: reckon it first.
- Shaded ground, trees, shadows, a colour per side, sparks, sound from code. Coloured buttons with a border.
- Window: `canvas_items`, `expand`, in `_ready()` `get_window().content_scale_size = Vector2i(720, 720)`. On size_changed: panel beside the map when wide, below when upright; ground to every edge. Texts 26 or more, no arrows or emoji.
- Main node `Node2D`: a full-window `Control` swallows map taps. Panels: containers in a `CanvasLayer`. Full-window nodes take set_anchors_and_offsets_preset(), wrapped labels `custom_minimum_size.x`, or buttons land off screen.
- Never `:=`: write every type (`var h: int = y + 5`), or nothing starts.
- Straight to `build_godot_game`, no play tests; no system named: `web`. A hidden key, only `if OS.has_feature("editor")`, opens a later turn and makes a move; `keys` press it at second 2. Build again only for a fault, or if Start "did not react".
- `project.godot` names the system: `config/description="web"`. Made before: `open_saved_godot_game`, then only the changes, for that system (none named, but `window/handheld/orientation=1`: `android`).

Hand over links, controls, three next steps for this game.

Tools missing: connect Pagespool Game Builder for Godot on this plugin's page.
