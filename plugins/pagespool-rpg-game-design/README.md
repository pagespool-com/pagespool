# RPG Game Design

Describe a role-playing game, and Claude writes it, plays it in the Godot engine and gives you the finished file.

## What you can ask

- "Make a turn-based pixel art RPG in a medieval kingdom, with a party of three and a little romance."
- "I want a small RPG where I walk around a village, take quests and level up my hero."
- "Make an RPG for my Android phone about monster hunters in a sunken city."

## What you get

- A web version in one .html file, a Windows program (.exe in a ZIP) or an Android app (.apk). If you don't say which, you get the web version, which opens in a browser with a double click.
- The Godot project as a ZIP. It opens in the Godot editor, so you can go on with it yourself.
- Pictures of the running game, so you see what it looks like.

A big idea starts as one chapter you can play to its end. Say what should come next, such as a second hero, a new region or another quest, also in a new chat, and Claude adds it to the same game.

## What it can't do

The engine here runs Godot 4 projects made of text. It takes no C#, no add-ons, no scripts for the editor (`@tool`) and no picture or sound files, so games are drawn in code and their sounds are made in code.

Heroes, monsters and maps are small pixel figures and simple shapes. They don't look like the games of a big studio, and no figures, names or logos from other games are used.

It makes no files for RPG Maker and doesn't lead a tabletop campaign. Games for the web and Android can't go online, so they have no online high scores and no online multiplayer. There are no iPhone apps.

The Windows program is not signed. Windows warns when it is started for the first time: choose "More info", then "Run anyway". The Android app is signed for testing and can't go on Google Play. A newer version installs over the old one and keeps the progress saved in it, as long as Claude goes on with the same saved game.

One test game, about a baker who wins back her town from rats, was played by an automatic player in the engine itself, from the title to its ending, in the sizes of a laptop and a phone. In a new chat a third hero was added, and it was played to its ending again. It was also played by touch in Chromium at the size of a phone up to the first round of the first fight. A second one, about monster hunters in a sunken city, was played to its ending the same way, before and after a shop was added to it. No person has played one of them to the end. The Android app and the Windows program of a game made with this plugin have not been started on a phone or a PC yet.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. A finished game takes one run, and so does a test of a script. A game that doesn't start takes none. Plans are on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the files of the game or script, its title and the test's key presses to api.pagespool.com. To go on with a saved game, it only has to send what is different. Pagespool saves the project and its title, so that you can go on with the game in another chat: for 7 days after its last run on the free plan, with Pro as long as you have the plan and 30 days longer. One earlier version of each game is saved with it. A small test project that Claude writes around your script is saved the same way; a script tested on its own is not. Ask Claude to delete a game and it is deleted. The finished game and a ZIP of its project wait on the server for 60 minutes behind download links and are deleted within ten minutes after that. Anyone who has a link can download the file during that time. A game for the browser is also saved with the project, so that you can play it on pagespool.com or download it again, and it is deleted together with the project. Usage records say which tool was called, when and how the call ended, how large the files were, which system the game was for, whether it was saved already and roughly how much of its text was sent, without the title or a word of the project.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

The games are played and built with [Godot](https://godotengine.org), an open-source game engine.

## Trademarks

Godot and the other product names here are trademarks of their owners. Pagespool is not affiliated with or endorsed by the Godot Foundation or any of them.
