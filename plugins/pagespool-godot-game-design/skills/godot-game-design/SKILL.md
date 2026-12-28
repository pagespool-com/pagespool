---
name: godot-game-design
description: "Use when someone wants a game, a mechanic or a script made with Godot or GDScript, asks how to do or fix something in a Godot project, or pastes GDScript or a Godot error, also with C# or an add-on. Also for a whole game as a Windows program (.exe) or an Android app (.apk) when no engine is named. Not for a game with neither engine nor file type named, a shader or visual effect, a menu or HUD, the landscape of a real place, Unity, Unreal Engine or Roblox, or a question about Godot's license or which engine to pick."
---

# Godot Game Design

Never download or compile Godot: the connector has the engine.

**Whole game**, also when they ask how to make one or only for its code ("write snake in GDScript"): build it, a play test is not enough.

1. Small and complete: start screen with the controls, goal, score, end, restart. Shaded, moving shapes; sound made in code. From a big idea, one playable part.
2. Go straight to `build_godot_game`: it plays the game first. No system named: `web`. Android: touch controls.
3. Build again only for a fault in the pictures or errors. Then go straight to the corrected build, without another play test, and hand over that one.
4. Hand over how to start, how to play, what to change next, and both links.

**Script, mechanic or error** for their own project: no game around it.

1. Code first, keeping their names. More than a few lines: one `play_test_godot_project`, in a small scene where something is visible, with stand-ins for nodes and classes they didn't paste. Print the values that prove it: "no error" proves little.
2. Call tested only the exact code that ran. If you changed a line afterwards or ran a shortened version, run it again or say which part was not run.
3. Say where it goes and what was a stand-in.

**A game made here before**, when they name one or say "my game": open it with `open_saved_godot_game` before you write anything new. Then, and for every correction of a game, send its `project` and only what is different.

**Can't run here:** C#, add-ons, `@tool`, Godot 3, their own pictures and sounds, online play. Write it for what they use and say that it was not run.

Send files only when the rest is ready. The last message holds everything they asked for, then the links. Never end on what you will do next.

Tools missing: connect Pagespool Game Builder for Godot on this plugin's page.
