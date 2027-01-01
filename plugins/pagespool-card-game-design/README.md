# Card Game Design

Tell Claude the rules of your card game and play it against the computer. Claude writes it, lets computer players play it many times in the Godot engine and gives you the finished file.

## What you can ask

- "Make my card game so I can play it against the computer: 52 cards, everybody gets 7, you put down a card of the same suit or the same number, with an 8 you can choose the suit, and the first one without cards wins."
- "Make a solitaire game for my PC, without ads."
- "Make a deckbuilder game about cooks, with cards of my own."

## What you get

- A web version in one .html file, a Windows program (.exe in a ZIP) or an Android app (.apk). If you don't say which, you get the web version, which opens in a browser with a double click.
- The Godot project as a ZIP. It opens in the Godot editor, so you can go on with it yourself.
- Pictures of the running game, so you see what it looks like.

Rules you leave open are decided and named, so you can change them. Say what should be different, also in a new chat, and Claude changes the same game and plays its test rounds again.

## What it can't do

The engine here runs Godot 4 projects made of text. It takes no C#, no add-ons, no scripts for the editor (`@tool`) and no picture or sound files, so games are drawn in code and their sounds are made in code.

There are no bets and no games for money. You play against the computer, not against other people over the internet. The cards are drawn in code, and no pictures, names or logos from other games are used.

The test rounds are played by computer players. They show whether a round can get stuck and who wins how often. Whether the game is fun, you find out by playing.

Games for the web and Android can't go online, so they have no online high scores and no online multiplayer. There are no iPhone apps.

The Windows program is not signed. Windows warns when it is started for the first time: choose "More info", then "Run anyway". The Android app is signed for testing and can't go on Google Play. A newer version installs over the old one and keeps the scores and progress saved in it, as long as Claude goes on with the same saved game.

One idea was tried while this plugin was written, and the game ran in the Godot engine: a game with 52 cards against one to five computer players, over five rounds with points. In its last test, computer players played about 1,200 rounds, and every one came to an end. A deckbuilder with cards of your own has not been tried yet. No finished file of a game made with this plugin has been opened in a browser, on a phone or on a Windows PC yet.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. A finished game takes one run, and so does a test of a script. A game that doesn't start takes none. Plans are on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the files of the game or script, its title and the test's key presses to api.pagespool.com. To go on with a saved game, it only has to send what is different. Pagespool saves the project and its title, so that you can go on with the game in another chat: for 7 days after its last run on the free plan, with Pro as long as you have the plan and 30 days longer. One earlier version of each game is saved with it. A small test project that Claude writes around your script is saved the same way; a script tested on its own is not. Ask Claude to delete a game and it is deleted. The finished game and a ZIP of its project wait on the server for 60 minutes behind download links and are deleted within ten minutes after that. Anyone who has a link can download the file during that time. A game for the browser is also saved with the project, so that you can play it on pagespool.com or download it again, and it is deleted together with the project. Usage records say which tool was called, when and how the call ended, how large the files were, which system the game was for, whether it was saved already and roughly how much of its text was sent, without the title or a word of the project.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

The games are played and built with [Godot](https://godotengine.org), an open-source game engine.

## Trademarks

Godot and the other product names here are trademarks of their owners. Pagespool is not affiliated with or endorsed by the Godot Foundation or any of them.
