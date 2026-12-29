---
name: mobile-game-design
description: "Use when someone wants a mobile game or phone game made, continued or changed: a game for Android, a game to play with one finger or on the way, an app that is a game, in any style from stacking and puzzles to runners, in any language (jeu mobile, Handyspiel, juego para el móvil). Makes the finished Android app to install. Not for a game for the computer, a store listing or advert, an app that is no game, an error in someone's own Godot, Unity or Roblox project, or a game that names no phone."
---

# Mobile Game Design

The connector builds it in Godot; never download it.

- New or changed, straight to `build_godot_game`, target `android` (iPhone: `web`): no play test, no test code, each call costs a run. Again only for faults in pictures or errors.
- Upright: `window/handheld/orientation=1`, 720 x 1280, stretch `canvas_items`, aspect `expand`. Place everything by `get_viewport_rect().size`, 90 px free at top and bottom.
- One gesture, anywhere on the screen; the finger never covers what it steers. Read only the left mouse button: touch sends it too.
- Buttons 110 px high, text from 34 px, no arrow signs or emoji.
- A scene behind it that fits the theme, in three layers; every piece with light, shade and outline.
- One tap to play or play again, rounds of one to three minutes.
- Every 20 seconds something new, from one list.
- Each touch answers at once: squash, particles, flying points, a sound made in code that climbs with a row of hits.
- Best score, and coins for new looks, in `user://`.
- Never write `:=`. Write the type: `var p: Vector2 = list[i]`. One wrong guess stops the script.
- `project.godot` names the system: `config/description="android"`. Made before: `open_saved_godot_game`, then build only the differences for that system (none named, but `window/handheld/orientation=1`: `android`).

Hand over links, how to install the .apk, controls, three fitting next steps.

Tools missing: connect Pagespool Game Builder for Godot on this plugin's page.
