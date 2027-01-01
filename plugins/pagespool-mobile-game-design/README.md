# Mobile Game Design

Describe a phone game, and Claude writes it, plays it in the Godot engine and gives you the Android app to install.

## What you can ask

- "Make me a mobile game where I stack falling boxes as high as I can."
- "I want a phone game for the bus, something with one finger and a high score, so I can install it on my phone."
- "Build a mobile puzzle game with colorful cargo boxes, three delivery trucks and a conveyor belt."

## What you get

- An Android app (.apk). Open the file on your phone and allow the installation. It runs on phones with Android 7 or newer and a 64-bit ARM processor.
- If you ask for it, a web version in one .html file that you can open in a browser.
- The Godot project as a ZIP. It opens in the Godot editor, so you can go on with it yourself.
- Pictures of the running game, so you see what it looks like.

Ask for a small game with one idea. Then say what should come next, also in a new chat, and Claude adds it to the same game.

## What it can't do

The engine here runs Godot 4 projects made of text. It takes no C#, no add-ons, no scripts for the editor (`@tool`) and no picture or sound files, so games are drawn in code and their sounds are made in code.

The Android app is signed for testing and can't go on Google Play. A newer version installs over the old one and keeps the scores and progress saved in it, as long as Claude goes on with the same saved game.

Games for the web and Android can't go online, so they have no online high scores and no online multiplayer. There are no iPhone apps. There are no ads and no purchases in the games.

Two test games made with this plugin, a tower of stacked boxes and a cargo puzzle, were played in their web version in Chromium at the size of a phone, by touch, the tower to the end of a round and into the next. Its best score was still there after a reload. A third one, a cat that jumps from roof to roof, was played by a test program for five rounds, and for five more after birds and a second life were added in a later chat. The Android app of another game made with this connector works on a phone. The app of a game made with this plugin has not been started on a phone yet.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. A finished game takes one run, and so does a test of a script. A game that doesn't start takes none. Plans are on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the files of the game or script, its title and the test's key presses to api.pagespool.com. To go on with a saved game, it only has to send what is different. Pagespool saves the project and its title, so that you can go on with the game in another chat: for 7 days after its last run on the free plan, with Pro as long as you have the plan and 30 days longer. One earlier version of each game is saved with it. A small test project that Claude writes around your script is saved the same way; a script tested on its own is not. Ask Claude to delete a game and it is deleted. The finished game and a ZIP of its project wait on the server for 60 minutes behind download links and are deleted within ten minutes after that. Anyone who has a link can download the file during that time. A game for the browser is also saved with the project, so that you can play it on pagespool.com or download it again, and it is deleted together with the project. Usage records say which tool was called, when and how the call ended, how large the files were, which system the game was for, whether it was saved already and roughly how much of its text was sent, without the title or a word of the project.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

The games are played and built with [Godot](https://godotengine.org), an open-source game engine.

## Trademarks

Godot and the other product names here are trademarks of their owners. Pagespool is not affiliated with or endorsed by the Godot Foundation or any of them.
