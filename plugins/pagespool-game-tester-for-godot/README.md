# Game Tester for Godot

Paste your Godot code, and Claude runs it in the engine: you see pictures of it, the errors, what went wrong and the fix that was tested.

## What you can ask

- "My enemy walks through walls. Here is the script: [paste the script]"
- "Test this wave spawner before I put it in my game. Does it really stop after five waves? [paste the script]"
- "Play my game and tell me what is broken: [paste project.godot, the scripts and the scenes]"

## What you get

- The cause, with the line in your code, and the changed lines to paste.
- What the engine reported before and after the change: errors with file and line, printed values and pictures of the running scene.
- A list of what was replaced for the test and of what was not tested.

Games that Claude made here before are saved. Name the game and say what bothers you, also in a new chat, and Claude opens it, tests it and builds the repaired version.

## What it can't do

The engine here runs Godot 4 projects made of text. It takes no C#, no add-ons, no scripts for the editor (`@tool`) and no picture or sound files. For C#, for an add-on or for Godot 3, Claude still helps with the code and says that it has not run it.

It doesn't see your project: scenes, scripts and pictures that you don't paste are replaced by simple ones for the test. One test plays up to 20 seconds, with key presses that Claude plans beforehand, so it doesn't replace people who play your game. The test has no network.

A repaired game that Claude made here comes for the same system as before: Windows, web or Android. The Windows program is not signed. Windows warns when it is started for the first time: choose "More info", then "Run anyway". The Android app is signed for testing and can't go on Google Play. A newer version installs over the old one and keeps the scores and progress saved in it, as long as Claude goes on with the same saved game.

Two scripts were tested this way before this plugin was published: an enemy that walked through walls and a spawner that didn't stop after the last wave. In both the fault showed in the test, and the changed script passed the same test. Then two whole games were pasted, one with three faults built in on purpose and one with seven that beginners often make. All ten were found.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. A finished game takes one run, and so does a test of a script. A game that doesn't start takes none. Plans are on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the files of the game or script, its title and the test's key presses to api.pagespool.com. To go on with a saved game, it only has to send what is different. Pagespool saves the project and its title, so that you can go on with the game in another chat: for 7 days after its last run on the free plan, with Pro as long as you have the plan and 30 days longer. One earlier version of each game is saved with it. A small test project that Claude writes around your script is saved the same way; a script tested on its own is not. Ask Claude to delete a game and it is deleted. The finished game and a ZIP of its project wait on the server for 60 minutes behind download links and are deleted within ten minutes after that. Anyone who has a link can download the file during that time. A game for the browser is also saved with the project, so that you can play it on pagespool.com or download it again, and it is deleted together with the project. Usage records say which tool was called, when and how the call ended, how large the files were, which system the game was for, whether it was saved already and roughly how much of its text was sent, without the title or a word of the project.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

The games are played and built with [Godot](https://godotengine.org), an open-source game engine.

## Trademarks

Godot and the other product names here are trademarks of their owners. Pagespool is not affiliated with or endorsed by the Godot Foundation or any of them.
