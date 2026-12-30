---
name: card-game-design
description: "Use when someone wants a card game to play on a screen made, continued or changed: their own rules with normal cards, a shedding, trick or patience game, a deckbuilder or card battler with their own cards, against computer players, in any language (Kartenspiel, juego de cartas). Also for \"go on with\" and the name of a game made here. Makes a finished game in Godot for the browser, Windows or Android. Not for cards or board games to print, gambling with money, online play, tips on a card game, an error in someone's own Godot project, Unity or Roblox."
---

# Card Game Design

The connector builds it in Godot: never download Godot, never write HTML instead. Own names, no known brand. No bets, no money stakes.

- The rules live in `rules.gd` without nodes: `legal(state, player)`, `play(state, move)`, `winner(state)`. Player, computer and test all use them. A rule they left open: decide it, say it in one line. No move possible is a rule too (draw, pass) and is shown.
- The test: in the editor only (`if OS.has_feature("editor")`), `_ready()` lets computer players play 1,000 rounds without drawing, within three seconds, and prints: wins of each seat, rounds without an end, average length, how often somebody had no move. Card battle: fights won with the starting deck, and for each card how often it was in a winning deck.
- Right is: no round without an end, no seat more than 5 points above its share, the strong computer beats a random one in 6 to 8 of 10 rounds; the first fight won in 8 of 10, the last in 3 to 5, no card in fewer than 1 of 10 winning decks.
- New game: straight to `build_godot_game`; its answer holds the printed lines; at most two repairs, then hand it over. A new rule, card, player or "too easy": `play_test_godot_project` with `project` and changes until the lines are right, then one build. Tell them the numbers before and after.
- Computer players think: count what is out, keep the wild card, stop whoever is about to win. Three strengths to choose from, one second for a move.
- Cards are big (a hand card at least 150 px high), drawn in code: rounded, shadow, large corner sign, a picture of their own for faces or creatures. They fly, turn and fan out; playable ones stand higher. A table with a theme, soft sounds from code.
- Main node `Node2D`; stretch `canvas_items`, aspect `expand`, in `_ready()` `get_window().content_scale_size = Vector2i(720, 720)`. The scene fills wide and upright windows; text 24 and up, bright buttons, no emoji or arrows; panels with set_anchors_and_offsets_preset().
- Never `:=`: write `var p: Vector2 = a[i]`. A dictionary gets all its keys when it is made.
- `keys`: editor keys 1, 2, 3 show a full table, a win and the end.
- `project.godot` names the system: `config/description="web"` unless they name one, a phone: `android`. A game made before: `open_saved_godot_game`, then `project` plus changes, for that system.

Hand over the links, the controls and three fitting next steps. Tools missing: connect Pagespool Game Builder for Godot on this plugin's page.
