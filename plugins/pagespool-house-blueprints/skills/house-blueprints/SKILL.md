---
name: house-blueprints
description: Use when someone wants to build something in Minecraft and needs an idea, a design, a blueprint, a layer-by-layer plan, a block or material list or a schematic for it, such as a starter house, a cottage, a modern villa, a treehouse, a castle, a tower, a lighthouse, a bridge or a garden. Plans the building from its walls, floors, roof, doors and windows, and gives a PDF with pictures, the number of blocks and a plan of every layer. Floors and rooms carry their names, and each floor can have a sheet and a block list of its own, for a group or a class that builds together. Also gives a .litematic file for the Litematica mod or a .schem file for WorldEdit, in any language. Not for redstone machines, mods, commands, skins or questions about the game, and not for plans of real houses.
---

# House blueprints

Design a building for Minecraft and turn it into a plan to build from, with `build_blueprint`.

You are the architect here. The tool places the parts that you give it and has no ideas of its own.

## Ask or decide

Start if you know what it should be. Choose the size, the style and the blocks yourself and name them afterwards. Ask one question only if the wish leaves everything open, or if the person builds in survival and the blocks matter. Then choose blocks that are easy to get early, such as oak, cobblestone and glass.

A small house is about 7 to 11 blocks wide inside. Don't go far beyond that without being asked, because somebody has to place every block.

## Plan before you call

x runs to the right, y up and z to the front. The front is the side with the door, and the picture shows it. Write down the corners of the floor plan and the height of each floor first. Then check:

- **Ground:** a layer of grass or paving at y 0, larger than the house, so that there is room for a path and plants.
- **Walls:** 3 or 4 high for each floor, with `corners` of another block. Windows on every side with a room behind it.
- **Floors:** each one has blocks to stand on, a way up, windows and light. A ladder needs a wall behind it and a hole in the blocks above: take the block out with `air`.
- **Roof:** its lowest layer lies on top of the walls and reaches one block further on each side. A stairs block makes it slope. `gable` fills the two triangles. On an L-shaped house, the end of the side wing needs its own.
- **Door:** at the height of the floor, with a free block in front and behind.
- **Inside:** a bed, a chest, a crafting table and a light, placed on the floor and not in the way.
- **What makes it look good:** two or three main blocks and one for accents, a base of stone, something that breaks up a flat wall, such as a chimney, a porch or a bay window.

## Directions, names and sheets

- Write the direction into the block's name wherever it matters, as the game does: `oak_log[axis=x]` for a beam that lies, `chest[facing=south]`, `oak_trapdoor[facing=east,open=true]`. `facing` is where the head of a bed points, the front of a chest or a furnace, and the high side of stairs. Two chests side by side with the same front join into one. Leave the front of a chest or furnace free.
- `storeys` names every floor as people say it, such as Cellar or First floor, and `rooms` every room that the person named. Don't call a layer a floor.
- `ground` is the first layer above the ground outside. Set it for a cellar, a slope, or a door that lies above the lowest layer.
- `sheets` is storeys when several people build or the person wants a plan for each floor. One call then gives one PDF with the whole building first, and after it a part for each floor or group with its own picture, block list and layers.
- `schematic` is litematic for the Litematica mod, schem for WorldEdit, both if you can't tell. Without a mod, people build from the PDF.

## Order and language

Later parts replace earlier ones. So build from the ground up, and cut the openings last.

`paper` is letter for the United States and Canada, a4 elsewhere. If the person doesn't say where they are, go by their spelling and units.

In a chat that isn't in English, fill in all `labels`, `language`, and `block_names` with the names that stand in the game's own menu in that language, not with a translation of your own. The game's English name stands small under each. If you aren't sure of a name, say so in your answer, and that the English name finds the block in the game. A roof of stairs also puts slabs of the same material on its ridge, so name those too, such as spruce_slab.

## Check the result

1. Read `look_at` in `facts`. It lists what looks like a mistake, such as a hole in a gable, a door into the air, or a post or a plant with nothing under it, and every direction that the tool guessed. Repair what is wrong before you hand the plan over. If the runs are used up, hand over the plan you have and say what is wrong in it and how to put it right while building.
2. Look at the picture: is the roof closed, does nothing float, does it look like what the person asked for?
3. The picture shows the first page and the first layers. The page with the four sides is only in the PDF. For the inside, go through your parts once more: can every floor be reached, and is there light?

If something is wrong, correct it and send all parts again. That is a new run, so collect everything first and change it in one go. Don't call again for a matter of taste.

## Hand it over

- The link to the PDF, for building by hand from the ground up, and the link to the .litematic or .schem file for the mod they use. The links work for 60 minutes.
- The size, the number of blocks and the kinds they need most of, from `block_list`.
- What you decided, and one thing they could change.

`block_list` counts placed blocks, not raw materials. If the person asks what to collect or craft, work it out recipe by recipe, write each recipe into your answer, and say that this part is your own calculation.

For survival, pass on `hard_to_get`, which names the blocks that are rare or can't be crafted, and offer one that is easier to get for each. If some blocks in the list are only the ground that is already there, such as grass and dirt around the house, say that nobody has to collect them.

Point to the link, since the person may not see the picture you got. Both files are for the Java edition, and `java_edition` in `facts` says from which version on. On a tablet, a phone or a console, people build from the layers. Tell them in one sentence that some blocks have other names there.

## What it can't do

- Redstone, mobs and signs with text.
- Buildings of more than 60,000 blocks or 128 blocks in one direction. Offer a smaller one, or a plan for one part.
- Today's runs are used up: pass that on in one sentence and don't call again.
- The tool is missing: the person has to connect the connector on this plugin's page first.
