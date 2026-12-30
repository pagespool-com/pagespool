---
name: farming-cozy-game-design
description: "Use when someone wants a cozy, farming or village life game made, continued or changed: planting, fishing, cooking, decorating, villagers and friendship, an elf, witch or animal who settles somewhere, a calm game without losing, or one like a known farm life game they name, in any language (gemütliches Spiel, juego de granja). Also for \"go on with\" and the name of a game made here. Makes a finished game in Godot for the browser, Windows or Android. Not for a tycoon or factory, survival with hunger and monsters, a real garden or farm, an error in someone's own Godot project, Unity or Roblox."
---

# Farming & Cozy Game Design

The connector builds it in Godot: never download Godot, never write HTML instead. Own names, no known brand.

- One place seen from above at a slant, large enough to walk through (three screens), overgrown at first; what they clear, plant and build stays and is seen. A day lasts five minutes: morning, evening with lanterns, night; nobody loses.
- What happens is data in `days.gd` without nodes: tasks, crops, prices, villagers with their own voice, wishes and at least 12 lines each that know the day, the weather and what was built.
- The test: in the editor only (`if OS.has_feature("editor")`), `_ready()` lives 28 days without drawing as a calm player with 40 actions from morning to night, and prints for each day what is new, money, what can be built, lines heard twice, and days on which nothing is new.
- Right is: something new on each of the first 14 days, then every second one; no line twice within a week; a goal in sight that takes two or three days.
- New game: straight to `build_godot_game`; its answer holds the printed lines; at most two repairs, then hand it over. "Nothing to do", new crops, villagers or places: `play_test_godot_project` with `project` and changes until the lines are right, then one build. Tell them what now comes on which day.
- Looks: .svg figures with outline and gradient, warm light, long shadows, fireflies, smoke, grass that bends, water that glitters; soft sounds and a slow melody made in code, with a mute button. Everything answers a touch: a bush rustles, a cat purrs.
- Tap or click to walk, the same button to act; arrow keys too. Saves every night in `user://`.
- Main node `Node2D`; stretch `canvas_items`, aspect `expand`, in `_ready()` `get_window().content_scale_size = Vector2i(720, 720)`. The scene fills wide and upright windows; text 24 and up, bright buttons, no emoji or arrows; panels with set_anchors_and_offsets_preset().
- Never `:=`: write `var p: Vector2 = a[i]`. A dictionary gets all its keys when it is made.
- `keys`: editor keys 1, 2, 3 show the evening of day 1, day 7 and day 20.
- `project.godot` names the system: `config/description="web"` unless they name one, a phone: `android`. A game made before: `open_saved_godot_game`, then `project` plus changes, for that system.

Hand over the links, the controls and three fitting next steps. Tools missing: connect Pagespool Game Builder for Godot on this plugin's page.
