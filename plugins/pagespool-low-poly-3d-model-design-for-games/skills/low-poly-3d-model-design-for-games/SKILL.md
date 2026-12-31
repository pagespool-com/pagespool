---
name: low-poly-3d-model-design-for-games
description: "Use when someone wants 3D models, assets, items or props for a game: cars, houses, trees, furniture, one piece or a whole set in one low-poly style, as GLB files for Unity, Unreal, Roblox, Godot or a web page. Open it before asking or modelling anything: what is missing gets chosen. Sets made here are saved: also open it to change or add models. Built with the Godot engine. Not for surfaces like a photo, a figure that walks, a level or a scene to walk through, a whole game, a part to print, or a model from a photo."
---

# Low Poly 3D Model Design for Games

`make_game_models` of the connector makes the files, checks them and draws them: no Python, no download. Little said: choose theme and models, don't ask.

- One palette for the set, 10 to 16 colors, two tones of each material (wood, wood_dark), one bright accent, no pure black or white. Lamps and lit windows `glow`.
- The outline tells what it is: roofs overhang 0.3 m, posts and handles are half as thick again as real ones, walls and legs taper a little.
- A size the person gives holds for the whole model, sign and awning included. Else real sizes: door 2 m, table 0.75, seat 0.45, car 4.2 long and 1.5 high, wheel radius 0.33, street lamp 3.2.
- Large form, three to six middle ones (chimney, sill, trim), few small ones (knob). Every piece sinks 0.03 into its neighbor or stands out by 0.02. The back is made too.
- `bevel` 0.02 to 0.06 near the eye, `vary` 0.3 to 0.6 on leaves, stones, planks, 6 to 12 sides on round things.
- Vehicles: the body one `prism` with axis "x" and the wheel arches in its outline; the cabin a `hull`, narrower at the top; panes, lights, bumpers on it.
- What turns or opens is a `part` with its pivot at the axle or hinge; a turret's barrel is a part inside its head. Movements are not in these files: a person or an animal that walks comes from `make_animated_character`; one made here has legs, head and arms as parts that a script turns.
- A prop 200 to 1,500 triangles, a house or car up to 3,000.

Look at each picture. Only a model that floats or looks wrong goes again, with `project`. A second look of the same models is a new set, unless they want the first one replaced.

The last message holds both links, the page first, and the way into their engine. Three next steps: another color for the whole set, more models in the same style, or a small game to walk among them (`build_godot_game` with the same `project`). Tools missing: connect Pagespool Game Builder for Godot on this plugin's page.
