---
name: godot-game-design
description: "Use when someone wants a game, a mechanic or a script made with Godot or GDScript, asks how to do or fix something in a Godot project, or pastes GDScript or a Godot error, also with C# or an add-on. Also for a whole game as a Windows program (.exe) or an Android app (.apk) when no engine is named. Not for a game with neither engine nor file type named, a shader or visual effect, a menu or HUD, the landscape of a real place, Unity, Unreal Engine or Roblox, or a question about Godot's license or which engine to pick."
---

# Godot Game Design

Never download or compile Godot: the connector has the engine.

**Whole game**, also when they ask how to make one or only for its code ("write snake in GDScript"): build it, a play test is not enough.

1. Small and complete: start screen over the bright scene, never on black, with the name and the hero large, the controls and one bright button; goal, score, end, restart. Sound made in code. From a big idea, one playable part.
2. 2D: main node `Node2D`, because a full-window `Control` swallows taps. Figures, ground, trees and coins as .svg files with outline and gradient; a detailed ground is drawn once into a `SubViewport`.
3. Every window: stretch mode `canvas_items`, aspect `expand`, in `_ready()` `get_window().content_scale_size = Vector2i(720, 720)`, and the scene fills it, wide and upright. Text size 24 and up, wrapped only with a set width, no arrow signs or emoji. Panels: set_anchors_and_offsets_preset(), never set_anchors_preset(). At the right edge also `grow_horizontal = Control.GROW_DIRECTION_BEGIN`, at the bottom edge the same with grow_vertical, or a button there is cut off.
4. Never write `:=` in a whole game. Write every type (`var p: Vector2 = points[i]`), or the script often doesn't start. A dictionary gets all its keys when it is made.
5. New or changed, go straight to `build_godot_game`: it plays the game first, so no play test and no test code in the game. `keys` start after second 1: before that, the test presses Play itself. To show the boss or the end in the same build, add a key that works only `if OS.has_feature("editor")` and press it at second 1.2; the test ends at second 4. No system named: `web`. Android: touch controls, read in _unhandled_input().
6. Build again only for a fault in the pictures or errors, or when a button "did not react", and hand over that one.
7. Hand over how to start, how to play, what to change next, and both links.

**Script, mechanic or error** for their own project: no game around it.

1. Code first, keeping their names. More than a few lines: one `play_test_godot_project`, in a small scene where something is visible, with stand-ins for nodes and classes they didn't paste. Print the values that prove it: "no error" proves little.
2. Call tested only the exact code that ran. If you changed a line afterwards or ran a shortened version, run it again or say which part was not run.
3. Say where it goes and what was a stand-in.

**A game made here before**, when they name one or say "my game": open it with `open_saved_godot_game` before you write anything new. Then, and for every correction of a game, send its `project` and only what is different. `project.godot` names the system, `config/description="web"`, and a saved game is built for that one again (none named, but `window/handheld/orientation=1`: `android`).

**Can't run here:** C#, add-ons, `@tool`, Godot 3, their own pictures and sounds, online play. Write it for what they use and say that it was not run.

Send files only when the rest is ready. The last message holds everything they asked for, then the links. Never end on what you will do next.

Tools missing: connect Pagespool Game Builder for Godot on this plugin's page.
