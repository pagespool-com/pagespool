# 2D Game Map & Tileset Design

Describe a place for a 2D game seen from above, and Claude lays it out as a map in pixel art and draws the tileset that belongs to it.

## What you can ask

- "Make a pixel art village by a river for my RPG, with two houses, a well, a bridge and a wheat field."
- "I need a small dungeon map with four rooms, a treasure chest and a way out, tiles of 16 pixels."
- "Make an island tileset with sand, water, grass and palms, and a map that uses it."

## What you get

- The map and the tileset as PNG, and each house, tree or chest as a PNG with a clear background
- A .tmx file for Tiled and a scene for Godot 4, both with the cells marked that nobody can walk on
- A JSON file with the ground, the blocked cells and the places as numbers, for other engines
- The number of steps from the start to each door or chest, or a line that says nothing leads there

The map is saved. Ask for a different roof, a second bridge or the next region in the same style, also in another chat.

## What it can't do

Maps are seen from above. A level for a platform game seen from the side does not come from here, and neither does a real place or a battle map to print.

You can't send pictures to the connector, so it can't extend a tileset you already have. The tiles don't move: water and lava stand still.

The ground is drawn by a program, and houses, trees and furniture are built from simple shapes that Claude writes. No AI image model paints them, and they are not the work of a pixel artist.

Maps from this connector were opened in Tiled 1.12 and Godot 4.8 and compared with its own picture. Nobody has tried the files in Unity, GameMaker, RPG Maker or Phaser yet.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. Each drawn map is one run. A call that finds an error in a shape uses none. A map has up to 64 x 64 cells of 16, 24 or 32 pixels, 12 kinds of ground and 20 different things. Opening or deleting something saved uses no run. What Pro includes is on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the description of the map: its title, the kinds of ground, the rows of the map, the shapes and where they stand to api.pagespool.com. Pagespool draws it in a program without a network, whose copy is deleted when the call ends. It saves the description and the title in your account, with one earlier version, so that you can go on later: for 7 days after the map was last drawn, or, with Pro, for as long as you have the plan and 30 days after it ends. Ask Claude to delete a map and it is deleted at once. The finished files wait on the server for 60 minutes behind their download links and are deleted within ten minutes after that. Anyone who has a link can download the file during that time. Usage records say which tool was called, when and how the call ended, and roughly how large the description was. They don't contain its title, its text or its pictures.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

Houses, trees and furniture are drawn with [Godot Engine](https://godotengine.org/), and the ground with Pagespool's own code.

## Trademarks

Godot, Tiled and the other product names here are trademarks or names of their owners. Pagespool is an independent service and not affiliated with or endorsed by the Godot Foundation, the makers of Tiled or any of the others.
