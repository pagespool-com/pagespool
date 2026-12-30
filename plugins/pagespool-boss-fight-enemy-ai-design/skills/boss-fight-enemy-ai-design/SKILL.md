---
name: boss-fight-enemy-ai-design
description: "Use when someone wants a boss, a boss fight or an enemy that behaves well made, continued or changed: attacks, phases, dodging, patrols, guards, chasing, an enemy that gets stuck, shoots through walls or is too easy, for a new game or for their own Godot game, 2D or 3D. Also for \"go on with\" and the name of a fight made here. Built and fought in Godot, for the browser, Windows or Android. Not for a fighting game with two fighters, chess or board game opponents, guides on how to beat a boss, Unity or Roblox."
---

# Boss Fight & Enemy AI Design

The connector builds it in Godot: never download Godot, never write HTML instead. Own names, no known brand.

- One arena, one hero, one boss, playable at once. For their own Godot game: the enemy as a scene and script with their names, in a small arena, and what to paste where.
- Every attack has a warning that is seen and heard (0.5 to 0.9 s), a hit that matches the drawn shape, and a pause to strike back. Four attacks: near, far, one that punishes standing behind it, one that crosses the arena. The hero: strike, roll with 0.3 s of safety, health, two potions.
- The numbers stand in one table; the fight runs in _physics_process() without a wall clock, so it can run fast.
- The test: in the editor only (`if OS.has_feature("editor")`), key T starts a player program: it sees a warning 0.3 s late like a person, rolls, strikes in the pause; `Engine.time_scale` 6, no drawing of effects. Several fights in 20 seconds, one line each: won or lost, seconds, which attack hit, how often. Also: it only stands behind the boss; it only runs away.
- Right is: the careful player wins 4 to 6 of 10, standing still or behind always loses, no attack hits a player who rolled in time, the boss never stands still for longer than 2 seconds or leaves the arena.
- New fight: straight to `build_godot_game`; at most two repairs, then hand it over. "Too easy", "it hits me although I rolled", a new attack or phase: `play_test_godot_project` with key T at 1.2 for 20 seconds, `project` and changes, until the lines are right; then one build. Tell them the numbers before and after.
- Looks: the boss at least three times the hero, .svg parts that move on their own (claws, eyes, jaw), a place with weather, camera shake, a stop of 0.07 s on a hit, health bar with its name, slow last blow.
- Main node `Node2D`; stretch `canvas_items`, aspect `expand`, in `_ready()` `get_window().content_scale_size = Vector2i(720, 720)`. The scene fills wide and upright windows; text 24 and up, bright buttons, no emoji or arrows; panels with set_anchors_and_offsets_preset().
- Never `:=`: write `var p: Vector2 = a[i]`. A dictionary gets all its keys when it is made.
- `project.godot` names the system: `config/description="web"` unless they name one, a phone: `android`. A game made before: `open_saved_godot_game`, then `project` plus changes, for that system.

Hand over the links, the controls and three fitting next steps. Tools missing: connect Pagespool Game Builder for Godot on this plugin's page.
