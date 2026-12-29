---
name: game-menu-hud-design-for-godot
description: "Use when someone wants menus or displays for their own Godot game: title screen, pause, settings, inventory, shop, health bar, ammo, score, dialogue box, a better look for grey standard buttons, or \"go on with\" and the name of menus made here, in any language (menú, Spielmenü). Builds working scenes, shows them running, hands over a folder to copy into the project. Not for a whole new game, an error in a script, Unity, Unreal Engine or Roblox, a website's menu or a restaurant's menu."
---

# Game Menu & HUD Design for Godot

The connector runs it in Godot; never download it. Don't ask for their project: guess the kind of game, say so, and go straight to `build_godot_game`, target `web`, no play test: each call costs a run, again only for a visible fault. Pasted code keeps its names and settings.

- They take home `ui/`: a .tscn for each screen with real nodes, `theme.tres`, a short script each, nothing needed from outside: signals out, functions in (set_health), their level as an exported field, none of their scripts on our scenes. `demo/` is a moving stand-in for their game in its style.
- One look from the game's world: four colours, one .svg frame, buttons in all five states.
- The standard letters give a game away: in `theme.tres` a `FontVariation` for titles (variation_embolden 1.1, spacing_glyph, slant by variation_transform), thick outline, shadow, and a milder one for the rest, from 24 px.
- Title screen: three moving layers of the game's world, big title, menu at the side, no box in the middle.
- Bars glide and show what was just lost, low health pulses, the middle stays free.
- Mouse, keys, gamepad: first button has the focus, Esc goes back, also while paused. Settings really work and stay in `user://`.
- Anchors, stretch `canvas_items`, aspect `expand`, in `demo/` get_window().content_scale_size = Vector2i(720, 720): whole on computer and upright phone.
- `if OS.has_feature("editor")`: keys 1 to 5 open the screens. Send `keys` for all of them, the first `at` 0.5: from 1.0 on the test presses Start itself.
- Never write `:=`. Write the type: `var p: Vector2 = list[i]`. No emoji or arrow signs.

Made before: `open_saved_godot_game`, build only the differences. Hand over both links and at most four steps: copy `ui/`, what goes where, the lines that call it. Three next steps.

Tools missing: connect Pagespool Game Builder for Godot on this plugin's page.
