---
name: simulation-game-design
description: "Use when someone wants a tycoon, simulator, management, idle or factory game made, continued or changed: running a shop, farm, restaurant, city or company, conveyor belts and machines, money and upgrades, in any language (Wirtschaftssimulation, jeu de gestion). Makes a finished game for the browser, Windows or Android that saves progress. Not for real business plans, budgets, loans or scientific simulations, other kinds of games, an error in someone's own Godot project, Unity or Roblox."
---

# Simulation Game Design

The connector builds it in Godot; never download it. New or changed, straight to `build_godot_game`: no play test, no test code, each call costs a run. Again only for a visible fault. No system named: `web`.

- The place fills the window, seen from above at a slant: ground, houses, trees, shadows. Plots and machines are tapped there; bright panels take a quarter, in a wide window at the side. No dark lists.
- First sale after 5 seconds, first purchase before 20, next goal in sight.
- Prices and incomes in one table, reckoned beforehand: for ten minutes, 15 to 60 seconds between purchases.
- A choice under pressure: rent, price against queue, staff or stock. Broke after a warning.
- Every upgrade is seen. Sales, purchases and bills sound, made in code, with a button for silence. Every minute something happens: rush hour, breakdown, big order.
- Factory: grid, belts laid by dragging, turn, remove; a stopped machine says why.
- Pause, 1x, 2x, 4x. Saves every 10 s in `user://`.
- Stretch `canvas_items`, aspect `expand`, `get_window().content_scale_size = Vector2i(720, 720)`; buttons 64 px high, text from 22.
- Never write `:=`. Write the type: `var p: Vector2 = list[i]`. One wrong guess stops the script. Panels: set_anchors_and_offsets_preset(), never set_anchors_preset(); two in one column share a `VBoxContainer`, because texts wrap and a panel grows. No arrow signs or emoji.
- `project.godot` names the system: `config/description="web"`. Made before: `open_saved_godot_game`, then build only the differences for that system (none named, but `window/handheld/orientation=1`: `android`).

Hand over links, controls, three fitting next steps.

Tools missing: connect Pagespool Game Builder for Godot on this plugin's page.
