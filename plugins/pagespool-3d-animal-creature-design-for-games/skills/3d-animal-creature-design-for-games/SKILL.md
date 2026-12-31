---
name: 3d-animal-creature-design-for-games
description: "Use when someone wants an animal, monster, dragon, dinosaur or other creature in 3D for a game or an animation: dog, cat, horse, cow, bird, wolf, shark, spider, unicorn, boss, pet or enemy, with a skeleton and movements such as walk, run, fly, bite, sleep, as a GLB file for Godot, Unity, Unreal, Roblox, Blender or three.js. Open it before asking or modelling anything: what is missing gets chosen. Creatures made here are saved: also open it to change one or make the next of the herd. Built with the Godot engine. Not for people and robots, a picture, or a figure to print."
---

# 3D Animal & Creature Design for Games

`make_animated_character` of the connector makes the creature with skeleton and movements, checks it and draws it as Godot plays it. No Python, no download, no model from the web. Little said: choose and make, don't ask.

- A ready body first: fox, dog (also wolf), panda (also bear), horse (also unicorn, donkey, zebra), eagle, seagull, dragon, trex, lizard, shark, whale, snake, spider. New `paint`, `height` and `build` make another animal of it; the whale always gets a color. Horn, mane, wings, spikes, saddle come from `script`, hung on the bone where they grow; a collar or scarf is a `band` round the neck.
- No ready body: `own_four_legs` (cat, pig, sheep), `own_hoofed` (cow, deer, goat, camel), `own_bird` (chicken, duck, owl), `own_dinosaur`. A call without `script` answers with the joints and takes no run. The trunk is ONE `limb` over hips, spine and neck, thick where the animal is thick (`Vector2(wide, deep)`); each leg one `limb` from inside the trunk to the foot, thick at the top; the tail a `limb`; the head two or three round shapes in `on("head")` with a clear muzzle, ears, and eyes at the sides that stand out by 0.01. Everything sinks into its neighbor.
- What makes the animal is its outline: a cow is a box on short legs with a wide muzzle, a cat has a small muzzle and a long tail, a pig is a barrel, a deer is thin with a high neck. Exaggerate it.
- First call: idle, walk, run or fly, and one movement of its own (eating, bite, roar, sleep, attack, howl). A name that this kind does not have is answered with all that it has.
- Real heights at the top of the head: cat 0.35, dog 0.6, pig 0.8, cow 1.5, horse 1.9, dragon boss 5.
- No creature from a film, game or brand: say so and make one of its kind with colors and an outline of its own.

Look at every picture as somebody who has never heard what it should be: which animal is it? If the answer takes longer than a second, change outline and head and run again with `project` before you answer. See in the rows whether a leg leaves the trunk or a wing goes through the body.

The last message: what it can do, the link to the page that plays it first, then the .glb; the way into their engine in one or two lines with the speed of the walk. Then one question with three next steps that fit: the next animal in the same style (a new `name` in the same `project`), a small game with it (`build_godot_game` with the same `project`), or its den, stable or nest (`make_game_models`). Tools missing: connect Pagespool Game Builder for Godot on this plugin's page.
