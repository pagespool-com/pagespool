---
name: sports-game-design
description: "Use when someone wants a sports or ball game made, continued or changed: soccer, football, basketball, tennis, table tennis, volleyball, hockey, baseball, golf, mini golf, with teams, opponents, holes or a cup, in any language (Fußballspiel). Also for \"go on with\" and the name of a game made here. Makes a finished game in Godot for the browser, Windows or Android. Not for boxing or fights, car racing, real results or bets, a club's schedule or bracket, training tips, online play, Unity or Roblox."
---

# Sports Game Design

The connector builds it in Godot: no download, no HTML.

- Football: soccer unless American is said. 3D unless 2D is said, from the stand, camera follows the ball: striped lawn or court, crowd (`MultiMesh`). Players of rounded parts with outline, faces, kits; arms and legs swing.
- Ball: friction, bounce, shadow; its owner pushes it ahead, contact takes it; still for 3 s: referee's ball. A goal counts once: dead until kick-off.
- Every player has a post that moves with the ball: the nearest chases, the next covers, others run free. Keeper throws out after 1 s, opponents back off.
- You steer the nearest (ring), pass to the mate you face, hold to shoot harder. The computer decides every 0.4 s, with errors; three levels.
- Two halves of 60 s, two to five goals, draw: penalties. Cup of three teams: the first easy, the last quick, shooting from 18 m, beats a slow player.
- Basketball: shot bar, a basket every 10 s, few steals. Tennis: a mark where the ball lands. Golf: aim line, power, slopes, nine holes.
- Main node `Node3D`. Stretch `canvas_items`, aspect `expand`, `get_window().content_scale_size = Vector2i(720, 720)`; text from 24, bright buttons, no emoji or arrows; the scene fills wide and upright windows. Upright, the camera is closer.
- Never `:=`: `var p: Vector2 = a[i]`. Dictionaries get all keys when made.
- Straight to `build_godot_game` (`web` unless named), no play test, again only for a visible fault. Keys 1, 2, 3, only `if OS.has_feature("editor")`, show the second half, a goal, the end: `keys` start at 0.3, these at 1.2, 2.2, 3.2.
- `project.godot` names the system: `config/description="web"`. Saved game: `open_saved_godot_game`, send only changes, same system.

Hand over links, controls, three fitting next steps. Tools missing: connect Pagespool Game Builder for Godot on this plugin's page.
