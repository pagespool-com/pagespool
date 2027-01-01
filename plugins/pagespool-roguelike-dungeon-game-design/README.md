# Roguelike & Dungeon Game Design

Describe a dungeon game, and Claude writes it, plays it in the Godot engine and gives you the finished file.

## What you can ask

- "Make a roguelike with a sword and a bow, new rooms on every run and a boss at the end."
- "A card game where you climb a tower, pick new cards after each fight and start over when you die."
- "Make a dungeon crawler for my Android phone, with traps and treasure chests."

It can be seen from above, in 3D or a game with cards.

## What you get

- A web version in one .html file, a Windows program (.exe in a ZIP) or an Android app (.apk). If you don't say which, you get the web version, which opens in a browser with a double click.
- The Godot project as a ZIP. It opens in the Godot editor, so you can go on with it yourself.
- Pictures of the running game, so you see what it looks like.

Every run gets a new map. After a fight you choose one of three finds that change how you play, and when you die you start over.

A big idea starts as one run of three floors. Say what should come next, such as a second hero, another boss or a new trap, also in a new chat, and Claude adds it to the same game.

## What it can't do

The engine here runs Godot 4 projects made of text. It takes no C#, no add-ons, no scripts for the editor (`@tool`) and no picture or sound files, so games are drawn in code and their sounds are made in code.

Heroes, monsters and rooms are simple drawings, in 3D simple shapes. They don't look like the games of a big studio, and no figures, names or logos from other games are used.

It draws no dungeon maps for a tabletop evening and doesn't act as game master. Games for the web and Android can't go online, so they have no online high scores and no online multiplayer. There are no iPhone apps.

The Windows program is not signed. Windows warns when it is started for the first time: choose "More info", then "Run anyway". The Android app is signed for testing and can't go on Google Play. A newer version installs over the old one and keeps the gold and upgrades saved in it, as long as Claude goes on with the same saved game.

While the game is built, a program walks through 200 random maps and counts how many let you reach every room. It doesn't tell how hard a run is. If the game is too easy or too hard for you, say so, and Claude changes it.

The test games were opened in Chromium at the size of a computer and of a phone, the Android ones at the size of a phone. An automatic player then played five of them from the start of a run to its end, five or six runs each: three seen from above, one in 3D and one with cards. It won between two and six of these runs, and no run took it five minutes. No person has played one of them to the end. The Android app and the Windows program of a game made with this plugin have not been started on a phone or a PC yet.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. A finished game takes one run, and so does a test of a script. A game that doesn't start takes none. Plans are on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the files of the game or script, its title and the test's key presses to api.pagespool.com. To go on with a saved game, it only has to send what is different. Pagespool saves the project and its title, so that you can go on with the game in another chat: for 7 days after its last run on the free plan, with Pro as long as you have the plan and 30 days longer. One earlier version of each game is saved with it. A small test project that Claude writes around your script is saved the same way; a script tested on its own is not. Ask Claude to delete a game and it is deleted. The finished game and a ZIP of its project wait on the server for 60 minutes behind download links and are deleted within ten minutes after that. Anyone who has a link can download the file during that time. A game for the browser is also saved with the project, so that you can play it on pagespool.com or download it again, and it is deleted together with the project. Usage records say which tool was called, when and how the call ended, how large the files were, which system the game was for, whether it was saved already and roughly how much of its text was sent, without the title or a word of the project.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

The games are played and built with [Godot](https://godotengine.org), an open-source game engine.

## Trademarks

Godot and the other product names here are trademarks of their owners. Pagespool is not affiliated with or endorsed by the Godot Foundation or any of them.
