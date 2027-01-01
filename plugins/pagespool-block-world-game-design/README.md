# Block World Game Design

Describe a world of blocks, and Claude writes it, walks and digs through it in the Godot engine and gives you the finished game.

## What you can ask

- "Make a game with blocks that I can play in the browser. I want to dig, build and find caves."
- "Make a block world with a night, when monsters come out of the caves."
- "Make a block game where I craft a pickaxe and can save my world."

## What you get

- A web version in one .html file, a Windows program (.exe in a ZIP) or an Android app (.apk). If you don't say which, you get the web version, which opens in a browser with a double click.
- The Godot project as a ZIP. It opens in the Godot editor, so you can go on with it yourself.
- Pictures of the running game, so you see what it looks like.

Claude makes up a place for your world, such as islands of glazed clay or an autumn moor of slate, with blocks, plants and creatures of its own. The game is written to save the blocks you change. Say what comes next, also in a new chat, and Claude adds a night, creatures or tools to the same world.

## What it can't do

The engine here runs Godot 4 projects made of text. It takes no C#, no add-ons, no scripts for the editor (`@tool`) and no picture or sound files, so games are drawn in code and their sounds are made in code.

It makes a world of its own, also when you name a known block game: no names, figures, blocks or logos from other games are used. It makes no mods, maps or servers for other games.

You see only the land near you, and fog hides the rest, so that a browser can keep up. A 3D game needs a graphics chip: on a computer without one it runs slowly.

Games for the web and Android can't go online, so they have no online high scores and no online multiplayer. There are no iPhone apps.

The Windows program is not signed. Windows warns when it is started for the first time: choose "More info", then "Run anyway". The Android app is signed for testing and can't go on Google Play. A newer version installs over the old one and keeps the scores and progress saved in it, as long as Claude goes on with the same saved game.

One idea was tried while this plugin was written, and the game ran in the Godot engine: a desert of striped sandstone with digging, building and caves, a night with creatures that bite and can be killed, and two pickaxes to craft. A program walked 200 blocks, dug into a cave and never fell through the ground. A saved pickaxe was there again after loading.

The finished web version was opened in Chromium on a computer: a hole was dug and the world saved, the browser was closed, and after opening the file again the hole and the player were where they had been. Your browser keeps the save, so it is gone when you clear the browser's data, and it does not move to another computer with the file. The game has not been tried on a phone or as a Windows program.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. A finished game takes one run, and so does a test of a script. A game that doesn't start takes none. Plans are on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the files of the game or script, its title and the test's key presses to api.pagespool.com. To go on with a saved game, it only has to send what is different. Pagespool saves the project and its title, so that you can go on with the game in another chat: for 7 days after its last run on the free plan, with Pro as long as you have the plan and 30 days longer. One earlier version of each game is saved with it. A small test project that Claude writes around your script is saved the same way; a script tested on its own is not. Ask Claude to delete a game and it is deleted. The finished game and a ZIP of its project wait on the server for 60 minutes behind download links and are deleted within ten minutes after that. Anyone who has a link can download the file during that time. A game for the browser is also saved with the project, so that you can play it on pagespool.com or download it again, and it is deleted together with the project. Usage records say which tool was called, when and how the call ended, how large the files were, which system the game was for, whether it was saved already and roughly how much of its text was sent, without the title or a word of the project.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

The games are played and built with [Godot](https://godotengine.org), an open-source game engine.

## Trademarks

Godot and the other product names here are trademarks of their owners. Pagespool is not affiliated with or endorsed by the Godot Foundation or any of them.
