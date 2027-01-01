# 3D Level Design for Games

Describe a level or a place for your game, and Claude builds it as a place you can walk through: a street, a cave, a castle, a station or a race track, with a start, a goal, side ways and a map.

## What you can ask

- "Design a level for my horror game: an old subway station with two tracks, dirty tiles, broken lights and a maintenance tunnel."
- "I need a cave level for my Unity game, with an underground lake, glowing crystals and old mining rails."
- "Design a dungeon level for my game: a prison under a castle with cells, a flooded corridor and a treasure room."

## What you get

- A web version in one .html file, which opens in a browser with a double click. You walk through the level on foot, jump to each part of it with a button, and see it from above on a map with its routes.
- The level as a GLB file: the button "Save GLB" in the web version downloads it.
- The Godot project as a ZIP. It opens in the Godot editor, so you can build your game on it.
- Pictures of the running level, so you see what it looks like.

## Into your own engine

The level is a Godot 4 project. Its shapes are made by scripts when it starts, so the editor shows them only while the level runs.

For another engine there is the GLB file. It holds the shapes, their names and the simple materials with their textures, in some levels also the lamps. Three such files had 3, 7 and 68 MB. Unity reads it with its free package glTFast, and Unreal Engine imports GLB files itself. Fog, sky and collisions don't come along: set them up in your engine, and expect to adjust the light. We opened such a file in other programs for 3D models, but not in Unity, Unreal Engine or Roblox Studio.

## What it can't do

It is a place, not a finished game: there are no enemies, no score and no story in it. For a whole game ask for one, and Claude can go on from there.

Everything is built from shaped parts and simple textures made in code. It doesn't look like the levels of a big studio, and the engine takes no picture, sound or model files, so your own assets can't go in. It doesn't rebuild a level from a known game.

The engine takes no C#, no add-ons and no scripts for the editor (`@tool`). Large levels need a graphics chip: on a computer without one they run slowly.

Test levels made with this plugin were looked at place by place: a subway station, a cliff castle, a garden seen from below, a hill town, two caves with a lake, a kart track, a rainy back street, a forest with a mill and a dungeon. Four of them were opened in Chromium, three of these also upright at the size of a phone. In several of them a test body ran every route without getting stuck. How a level plays with your own character and rules, only you can test.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. A finished game takes one run, and so does a test of a script. A game that doesn't start takes none. Plans are on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the files of the game or script, its title and the test's key presses to api.pagespool.com. To go on with a saved game, it only has to send what is different. Pagespool saves the project and its title, so that you can go on with the game in another chat: for 7 days after its last run on the free plan, with Pro as long as you have the plan and 30 days longer. One earlier version of each game is saved with it. A small test project that Claude writes around your script is saved the same way; a script tested on its own is not. Ask Claude to delete a game and it is deleted. The finished game and a ZIP of its project wait on the server for 60 minutes behind download links and are deleted within ten minutes after that. Anyone who has a link can download the file during that time. A game for the browser is also saved with the project, so that you can play it on pagespool.com or download it again, and it is deleted together with the project. Usage records say which tool was called, when and how the call ended, how large the files were, which system the game was for, whether it was saved already and roughly how much of its text was sent, without the title or a word of the project.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

The games are played and built with [Godot](https://godotengine.org), an open-source game engine.

## Trademarks

Godot and the other product names here are trademarks of their owners. Pagespool is not affiliated with or endorsed by the Godot Foundation or any of them.
