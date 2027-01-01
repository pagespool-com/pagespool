# Idle & Clicker Game Design

Describe an idle or clicker game, and Claude writes it, plays days of it in seconds in the Godot engine and gives you the finished file.

## What you can ask

- "Make an idle game about a honey farm. The bees make honey also while I am away, and I buy upgrades."
- "Make a clicker game with upgrades: I click a dragon egg and it grows."
- "Make an idle tycoon game about a lemonade empire with offline earnings."

## What you get

- A web version in one .html file, a Windows program (.exe in a ZIP) or an Android app (.apk). If you don't say which, you get the web version, which opens in a browser with a double click.
- The Godot project as a ZIP. It opens in the Godot editor, so you can go on with it yourself.
- Pictures of the running game, so you see what it looks like.

The game saves your progress on your device and counts up to 12 hours while you are away. Claude shows you in a small table when each upgrade comes. Say "it gets boring after five minutes" or "the numbers jump too fast", also in a new chat, and Claude changes the prices in the same game and plays the days again.

## What it can't do

The engine here runs Godot 4 projects made of text. It takes no C#, no add-ons, no scripts for the editor (`@tool`) and no picture or sound files, so games are drawn in code and their sounds are made in code.

There are no bets and nothing that imitates gambling. No figures, names or logos from other games are used, and the pictures are simple vector drawings.

The days are played by a program that always buys what pays back fastest. You will play differently, so your own days run faster or slower than the table says.

Games for the web and Android can't go online, so they have no online high scores and no online multiplayer. There are no iPhone apps.

The Windows program is not signed. Windows warns when it is started for the first time: choose "More info", then "Run anyway". The Android app is signed for testing and can't go on Google Play. A newer version installs over the old one and keeps the scores and progress saved in it, as long as Claude goes on with the same saved game.

Two ideas were tried while this plugin was written, and both games ran in the Godot engine: a honey farm that fills up with bees, trees and houses, and a dragon egg that cracks bit by bit. In both, a program played two weeks to see when each upgrade comes and how long the content lasts. Closing a game and coming back to it later has not been tried in a browser. No finished file of a game made with this plugin has been opened in a browser, on a phone or on a Windows PC yet.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. A finished game takes one run, and so does a test of a script. A game that doesn't start takes none. Plans are on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the files of the game or script, its title and the test's key presses to api.pagespool.com. To go on with a saved game, it only has to send what is different. Pagespool saves the project and its title, so that you can go on with the game in another chat: for 7 days after its last run on the free plan, with Pro as long as you have the plan and 30 days longer. One earlier version of each game is saved with it. A small test project that Claude writes around your script is saved the same way; a script tested on its own is not. Ask Claude to delete a game and it is deleted. The finished game and a ZIP of its project wait on the server for 60 minutes behind download links and are deleted within ten minutes after that. Anyone who has a link can download the file during that time. A game for the browser is also saved with the project, so that you can play it on pagespool.com or download it again, and it is deleted together with the project. Usage records say which tool was called, when and how the call ended, how large the files were, which system the game was for, whether it was saved already and roughly how much of its text was sent, without the title or a word of the project.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

The games are played and built with [Godot](https://godotengine.org), an open-source game engine.

## Trademarks

Godot and the other product names here are trademarks of their owners. Pagespool is not affiliated with or endorsed by the Godot Foundation or any of them.
