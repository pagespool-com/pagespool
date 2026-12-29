---
name: puzzle-game-design
description: "Use when someone wants a puzzle, logic or maze game made, continued or changed, for computer or phone: pushing boxes, sliding blocks, sorting, matching, merging, pipes, mirrors, or a rule of their own. Also for \"go on with\" and the name of a game made here. Makes a finished game whose levels can all be solved, for the browser, Windows or Android. Not for a crossword, sudoku or riddles to print, solving a puzzle they have, a script or an error in someone's own Godot project, Unity or Roblox."
---

# Puzzle Game Design

Never download Godot: the connector has it. Own names.

- One rule, learned by playing: level 1 takes two moves, every third level adds one thing. Twelve levels, level choice, saved progress.
- One function `step(state, move)` without nodes is the rule for player, undo, solver.
- Levels: one script, once, 60 seconds in all, no waiting beside it: random boards, or backwards from the end; solve, sort by moves. Never hunt for an exact length.
- Proof: in the editor `_ready()` solves every level by search, plays the moves through `step`, checks the goal, prints "Level 3: solved in 14 moves", three seconds for all. Report these numbers; nothing printed, nothing proven.
- Luck (match three): always a possible move, else shuffle; a program plays each level ten times, prints its wins.
- Undo, restart, hint (the solver's next move), moves beside the fewest.
- Title: large name above a moving board, Play below, nothing covered.
- Pieces shaded, outlined, told apart by shape and color, on a drawn scene; they slide, squash, click (sound from code).
- Main node `Node2D`; `canvas_items`, `expand`, in `_ready()` `get_window().content_scale_size = Vector2i(720, 720)`; on size_changed texts and buttons beside the board when wide, below when upright. Text 24 and up, no emoji, arrows. Tap, swipe, keys.
- Never `:=`, it stops scripts: `var p: Vector2 = a[i]`.
- Straight to `build_godot_game`, `web` unless named, phone: `android`; no play test. `keys` 1, 2, 3 at 1.2, 2.2, 3.2 open a middle level, the last one solved, the title again, only `if OS.has_feature("editor")`. Rebuild only for visible faults.
- `project.godot` names the system: `config/description="web"`. Older game: `open_saved_godot_game`, then `project` plus changes, for that system.

Hand over links, controls, three next steps. Tools missing: connect Pagespool Game Builder for Godot on this plugin's page.
