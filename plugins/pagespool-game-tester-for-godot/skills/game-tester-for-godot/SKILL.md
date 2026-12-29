---
name: game-tester-for-godot
description: "Use when someone wants their own Godot code or game tested, played, checked or debugged: a pasted GDScript that misbehaves (walks through walls, jumps forever, never stops), a Godot error, \"does this work?\", \"play my game and tell me what is broken\", in any language. Runs it in the real engine, shows the fault in pictures and numbers, and proves the fix. Not for making a new game or a new script from an idea, Unity, Unreal Engine or Roblox, or testing a website or app."
---

# Game Tester for Godot

Never download Godot: the connector plays their code. Never answer from reading alone.

1. **See the fault first.** `play_test_godot_project` with their code unchanged, in the smallest scene where the fault must show: a wall in the enemy's way, a floor, stand-ins for what they didn't paste. Draw a shape for everything, print the deciding values twice a second, press `keys` like a player. 5 seconds, 3D at most 4. "Sometimes": many tries in one run, first and later ones, edge and middle of a button. Every call costs a run: put the cases side by side in one scene, such as one enemy with a wall and one without.
2. **Change as little as possible**, keep their names, and run the same scene again with `project` and `changes`.
3. Look for the next fault in the same code: second round, restart, a freed node, two keys at once, a menu opened in _input() that takes the same tap. Test it or call it unproven.

**A whole game:** start, lose and restart it; list the faults by how much they hurt the player. Nothing pasted: `open_saved_godot_game`, else ask for project.godot, scripts and scenes as text.

**A saved game:** one test, with all tries in its test script (each call costs a run). Then `build_godot_game` with the fix and without the script, for the system in `config/description` (none, but `window/handheld/orientation=1`: `android`; else `web`). Hand over the links.

C#, add-ons, `@tool`, Godot 3, picture and sound files don't run here: say so.

Answer: the cause with its line, the lines to paste, a small table of measured values before and after, the stand-ins, the next test.

Tools missing: connect Pagespool Game Builder for Godot on this plugin's page.
