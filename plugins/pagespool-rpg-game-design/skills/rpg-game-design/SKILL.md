---
name: rpg-game-design
description: "Use when someone wants a role-playing game made, continued or changed: an RPG or JRPG with turn-based or tactical battles, heroes, levels, quests, a party or romance, or one like a known RPG they name. Makes a finished game that runs in the browser, on Windows or on Android. Also when they go on with a game by its name ('go on with The Ember Oath: add a shop'). Not for a 3D game, a visual novel without battles, a strategy or tower defense game, a script or an error in someone's own Godot project, RPG Maker, Unity or Roblox, a tabletop campaign or being game master in the chat."
---

# RPG Game Design

Build it at once with Pagespool Game Builder for Godot: one chapter: map, quest, three fights, a boss. Own names.

- Title: large name, heroes, Start. Behind title, talks and fights a drawn place.
- Figures: 16x16 letter grids, made once into `ImageTexture`, nearest filter: dark outline, three shades; in fights a quarter of the screen.
- Fights: enemies show their next move; two skills each, like shield and break. Three rounds, boss eight. Health bars.
- Hits: white flash, jumping number, sound from code.
- Enemies stand on the map. A win heals, then one of two upgrades.
- One decision changes the ending. Romance: camp talks, hearts, a joint attack. Save after fights.
- Coloured buttons with a border; walk by key or tap.
- Window: `canvas_items`, `expand`, in `_ready()` `get_window().content_scale_size = Vector2i(720, 720)`. On size_changed: panel beside the map, below when upright; ground to every edge. Texts 26 or more, no arrows or emoji.
- Main node `Node2D`: a full-window `Control` swallows taps. Panels: containers in a `CanvasLayer`. Full-window nodes take set_anchors_and_offsets_preset(), wrapped labels `custom_minimum_size.x`, or buttons vanish.
- Never `:=`: write every type (`var h: int = y + 5`), or nothing starts.
- Straight to `build_godot_game`, no play tests; no system named: `web`. A hidden key, only `if OS.has_feature("editor")`, after Start too, opens a fight and strikes; `keys` press it at second 2. Build again only after a fault or "did not react".
- `project.godot` names the system: `config/description="web"`. Made before: `open_saved_godot_game`, then only the changes, for that system (none named, but `window/handheld/orientation=1`: `android`).

Hand over links, controls, three next steps for this story.

Tools missing: connect Pagespool Game Builder for Godot on this plugin's page.
