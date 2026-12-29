---
name: roguelike-dungeon-game-design
description: "Use when someone wants a roguelike, roguelite or dungeon game made, continued or changed, 2D or 3D: a dungeon crawler, random rooms, loot, permadeath, a card battler played in runs, or one like a known roguelike they name. Also for \"go on with\" and the name of a game made here. Makes a finished game that runs in the browser, on Windows or on Android. Not for an RPG with a party and quests, a horror game, a dungeon map for the table, an error in someone's own Godot project, Unity or Roblox."
---

# Roguelike & Dungeon Game Design

Never download Godot: the connector has it. From above, real time, sword, bow, dash; turns, cards, 3D when asked. Own names.

- Three floors; first runs should die on the second or third: groups of six and more, little healing.
- New map each run: eight rooms, corridors, a loop, boss farthest away, treasure and shop in dead ends, small map. Rooms lock until won. Camera on the hero, a tenth of the window high; black outside.
- In the editor `_ready()` makes 200 maps, walks each over free tiles, prints how many reach every room.
- Every tile visible; torches, pillars, barrels that break, bones, carpets. First fight within ten seconds.
- Five enemies, new ones each floor; attacks show half a second before; stuck: turn away. Boss: name, bar, two phases, three attacks.
- After each room one of three finds that change how you fight (arrows bounce, the dash burns); twelve, they add up.
- Death: floor, finds, Again. Gold buys lasting upgrades, saved.
- Title: large name, hero and boss big in a lit hall, controls, bright buttons; upright too (3D: camera further back).
- Figures: .svg, outline, gradient. Hits flash, shake, sound from code.
- Main node `Node2D`; `canvas_items`, `expand`, in `_ready()` `get_window().content_scale_size = Vector2i(720, 720)`; text 24 and up, no emoji, arrows. Touch: stick, large buttons.
- Never `:=`, it stops scripts: `var p: Vector2 = a[i]`.
- Straight to `build_godot_game`, `web` unless named; no play test. `keys` 1, 2, 3 at 1.2, 2.2, 3.2 open a late fight, the boss, the title again, only `if OS.has_feature("editor")`. Rebuild only for visible faults.
- `project.godot` names the system: `config/description="web"`. Older game: `open_saved_godot_game`, then `project` plus changes, for that system.

Hand over links, controls, three next steps. Tools missing: connect Pagespool Game Builder for Godot on this plugin's page.
