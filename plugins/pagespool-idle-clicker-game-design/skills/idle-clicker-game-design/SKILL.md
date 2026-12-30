---
name: idle-clicker-game-design
description: "Use when someone wants an idle, clicker or incremental game made, continued or changed, also in the browser: cookies, an idle tycoon, something that earns while they are away, upgrades, prestige or rebirth, big numbers, or one like a known idle game they name, in any language (Klicker-Spiel, juego idle). Also for \"go on with\" and the name of a game made here. Makes a finished game in Godot for the browser, Windows or Android that saves progress. Not for a tycoon or management game with staff and customers, real money or trading, an error in someone's own Godot project, Unity or Roblox."
---

# Idle & Clicker Game Design

The connector builds it in Godot: never download Godot, never write HTML instead. Own names, no known brand. No bets, nothing that imitates gambling.

- The numbers live in `economy.gd` without nodes: one table of all upgrades (price, growth, effect), `tick(seconds)`, `buy(id)`. Screen, time away and test use the same functions.
- The game tests itself, never a second program in Python or Node: that takes the person half an hour. First guess: each next building costs 11 times the last and earns 8 times as much, each further piece costs 1.15 times more, an upgrade costs ten pieces and doubles. In the editor only (`if OS.has_feature("editor")`), `_ready()` plays 14 days in two seconds, never more than 8 (the server stops a longer start), with the game's own table: ten minutes of tapping at first, then four visits of five minutes a day, always buying what pays back fastest. It prints the time of each first purchase, the longest wait, what is never bought, and the day the content runs out.
- Right is: first purchase after 10 seconds, something new every minute for ten minutes, then on every visit; no upgrade that is never bought; the first prestige on day 1 to 2, and the content lasts as long as they asked (14 days if nothing is said).
- New game: straight to `build_godot_game`; its answer holds the printed lines; at most two repairs, then hand it over. New upgrades, "too fast", "boring", prestige: `play_test_godot_project` with `project` and changes until the lines are right, then one build. Show the plan as a small table: when comes what.
- Everything bought is seen in the scene, which fills up: more bees, bigger houses, night and day. The thing to tap is large, squashes, throws numbers and crumbs; sounds from code with a mute button.
- Time away counts up to 12 hours: "While you were away". Saves every 10 seconds in `user://`. Numbers as 1.2K, 3.4M.
- Main node `Node2D`; stretch `canvas_items`, aspect `expand`, in `_ready()` `get_window().content_scale_size = Vector2i(720, 720)`. The scene fills wide and upright windows; text 24 and up, bright buttons, no emoji or arrows; panels with set_anchors_and_offsets_preset().
- Never `:=`: write `var p: Vector2 = a[i]`. A dictionary gets all its keys when it is made.
- `keys`: editor keys 1, 2, 3 show day 1, day 5 and the prestige.
- `project.godot` names the system: `config/description="web"` unless they name one, a phone: `android`. A game made before: `open_saved_godot_game`, then `project` plus changes, for that system.

Hand over the links, the controls and three fitting next steps. Tools missing: connect Pagespool Game Builder for Godot on this plugin's page.
