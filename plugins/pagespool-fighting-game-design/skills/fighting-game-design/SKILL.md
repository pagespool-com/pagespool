---
name: fighting-game-design
description: "Use when someone wants a fighting or boxing game made, continued or changed: a beat 'em up, a duel with punches, kicks, combos and special moves, martial arts, wrestling, sword fights, friends as fighters, or one like a known fighting game, in any language (Kampfspiel, juego de boxeo). Also for \"go on with\" and the name of a game made here. For one or two players, made in Godot for the browser, Windows or Android. Not for shooting or tanks, a role-playing game, online play, real training, Unity or Roblox."
---

# Fighting Game Design

The connector builds it in Godot: no download, no HTML.

- Figures decide: 300 px tall, side view, .svg parts with outline and gradient joined at the joints: head with face, chest, hips, upper arms, forearms with fists, thighs, shins, feet pointing at the opponent; far limbs darker; own hair, clothes, size.
- Poses: lists of joint angles, blended in 0.08 s: guard, walk, jump, punch, kick, special, block, hurt, fall, win.
- Strike: 0.08 s wind-up, 0.1 hit, 0.2 recovery; fist or foot must touch; 0.07 s stop, spark, push, shake, coded sound. Keys count 0.12 s early. About 14 hits to a KO.
- Block takes a fifth; hits fill the special; three in a row: combo, shown large. Nobody walks through the other.
- Title: 1 PLAYER, 2 PLAYERS (WASD, F, G, H; arrows, J, K, L), a choice that shows every fighter, menus by key too, touch buttons. Online: impossible, say so.
- Best of three rounds of 60 s, slow KO. Four opponents, the first easy, the last a boss; they react after 0.35 s, block one of three, keep coming.
- Main node `Node2D`. Stretch `canvas_items`, aspect `expand`, `get_window().content_scale_size = Vector2i(720, 720)`; text from 24, bright buttons, no emoji or arrows; the scene fills wide and upright windows.
- Never `:=`: `var p: Vector2 = a[i]`. Dictionaries get all keys when made.
- Straight to `build_godot_game` (`web` unless named), no play test, again only for a visible fault. Keys 1, 2, 3, only `if OS.has_feature("editor")`, show a special, the boss, the KO: `keys` start at 0.3, these at 1.2, 2.2, 3.2.
- `project.godot` names the system: `config/description="web"`. Saved game: `open_saved_godot_game`, send only changes, same system.

Hand over links, controls, three fitting next steps. Tools missing: connect Pagespool Game Builder for Godot on this plugin's page.
