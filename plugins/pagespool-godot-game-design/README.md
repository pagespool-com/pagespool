# Godot Game Design

Describe a game, and Claude writes it, plays it in the Godot engine and gives you the finished file. It also writes GDScript for your own project and finds errors in it.

## What you can ask

- "Make a small game in Godot where a fox jumps over logs, for Windows."
- "Write a GDScript for a guard who walks between three points and chases the player when he comes close."
- "My character falls through the floor. Here is my Godot script: [paste the script and the error]"

## What you get

- For a whole game: a Windows program (.exe in a ZIP), a web version in one .html file or an Android app (.apk). If you don't say which, you get the web version, which opens in a browser with a double click.
- The Godot project as a ZIP. It opens in the Godot editor, so you can go on with it yourself.
- For a script or an error: the code, where it goes in your project, and what the engine reported when it ran. Pictures of the running game show what it looks like.

Ask for a small game. A big idea starts with one part you can play, and you can add to it afterwards.

## What it can't do

The engine here runs Godot 4 projects made of text. It takes no C#, no add-ons, no scripts for the editor (`@tool`) and no picture or sound files, so games are drawn in code and their sounds are made in code. For C#, for an add-on or for Godot 3, Claude still helps with the code and says that it has not run it. It doesn't see your project: scenes and scripts that you don't paste are replaced by simple ones for the test.

Games for the web and Android can't go online, so they have no online high scores and no online multiplayer. There are no iPhone apps.

The Windows program is not signed. Windows warns when it is started for the first time: choose "More info", then "Run anyway". The Android app is signed for testing and can't go on Google Play. A newer version of it installs only after you remove the old one, and that deletes its saved games.

The web version of a test game was opened and played in Chromium and Firefox. The Android app of a test game works on a phone. The Windows program has not been started on a PC yet.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account's first 10 runs on this connector are free, then it has two a day. A finished game takes one run, and so does a test of a script. A game that doesn't start takes none. Plans are on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the files of the game or script, its title and the test's key presses to api.pagespool.com. They are used for the one call and not kept. The finished game and its project wait on the server for 60 minutes behind download links and are deleted within ten minutes after that. Anyone who has a link can download the file during that time. Usage records say which tool was called, when and how the call ended, how large the files were and which system the game was for, without the title or a word of the project.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

The games are played and built with [Godot](https://godotengine.org), an open-source game engine.

## Trademarks

Godot and the other product names here are trademarks of their owners. Pagespool is not affiliated with or endorsed by the Godot Foundation or any of them.
