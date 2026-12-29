---
name: two-player-game-design
description: "Use when someone wants a game for two or to play together with friends made, continued or changed, side by side at one screen: multiplayer, 1v1, versus, a duel, co-op, split screen, one keyboard or one phone, in any language (Spiel zu zweit, multijugador). Also for \"go on with\" and the name of a game made here. Makes a finished game in Godot for the browser, Windows or Android. Not for a fighting game with punches, a sport, online play, a game to print, tips on games, Unity or Roblox."
---

# Two-Player Game Design

The connector builds it in Godot: no download, no HTML.

**First words, before any tool call, and again above the links: for two at one screen, it can't go online.**

- Bright title: both figures large, their keys as caps that light up: WASD and F, arrows and L (no Ctrl, Alt, Shift). "2 players", "1 player" (against the computer); F or L also starts and goes on. Over two friends: names, the winner stays on.
- Same start, own color and shape. Five hits cost a life, back after 2 s; who is behind gets help.
- Both always in view: zoom, or two halves with `SubViewport`.
- One main action, one to spoil the other's plan (push, steal, trap); every 20 s something new. Co-op: different abilities, doors that need both, a way to lose.
- Rounds of 60 s, first to three, winner large, Again.
- .svg figures, outline, gradient, 90 px, shadows, a real place; flash, crumbs, shake, coded sound.
- Touchscreen: a half each, stick and button, by touch index.
- Main node `Node2D`. Stretch `canvas_items`, aspect `expand`, `get_window().content_scale_size = Vector2i(720, 720)`; text from 24, bright buttons, no emoji or arrows; the scene fills wide and upright windows.
- Never `:=`: `var p: Vector2 = a[i]`. Dictionaries get all keys when made.
- Straight to `build_godot_game` (`web` unless named), no play test, again only for a visible fault. Keys 1, 2, 3, only `if OS.has_feature("editor")`, show the last round, the best moment, the end: `keys` start at 0.3, these at 1.2, 2.2, 3.2.
- `project.godot` names the system: `config/description="web"`. Saved game: `open_saved_godot_game`, send only changes, same system.

Hand over links, controls, three fitting next steps. Tools missing: connect Pagespool Game Builder for Godot on this plugin's page.
