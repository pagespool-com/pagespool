# Boss Fight & Enemy AI Design

Describe a boss or an enemy, and Claude builds the fight in the Godot engine, lets a test player fight it and gives you the finished game.

## What you can ask

- "I want a boss fight against a giant crab on a beach. I have a sword and can roll away."
- "Make a game where I sneak past guards in a museum. The guards should be smart and really search for me."
- "Make a boss rush game where I am a small bee against giant insects."

## What you get

- A web version in one .html file, a Windows program (.exe in a ZIP) or an Android app (.apk). If you don't say which, you get the web version, which opens in a browser with a double click.
- The Godot project as a ZIP. It opens in the Godot editor, so you can go on with it yourself.
- Pictures of the running game, so you see what it looks like.

A fight starts as one arena, one hero and one boss. Say what bothers you, such as "it is too easy" or "it hits me although I rolled", also in a new chat, and Claude measures it in test fights, changes the numbers and tells you both. For your own Godot game you can paste the script of an enemy; Claude works on it in a small arena and says what to paste where.

## What it can't do

The engine here runs Godot 4 projects made of text. It takes no C#, no add-ons, no scripts for the editor (`@tool`) and no picture or sound files, so games are drawn in code and their sounds are made in code.

The figures are drawings put together from parts. They are not the work of a game artist, and no figures, names or logos from other games are used.

The test fights are fought by a program. It reacts more evenly than a person, so you find out by playing how hard a boss feels.

Games for the web and Android can't go online, so they have no online high scores and no online multiplayer. There are no iPhone apps.

The Windows program is not signed. Windows warns when it is started for the first time: choose "More info", then "Run anyway". The Android app is signed for testing and can't go on Google Play. A newer version installs over the old one and keeps the scores and progress saved in it, as long as Claude goes on with the same saved game.

Two ideas were tried while this plugin was written, and both games ran in the Godot engine. In a fight against a giant crab, a test player that stood behind the crab could take half of its health; after the change it landed no hit from there, and a test player that rolled and struck still won. In a museum with guards, 20,000 lines of sight were checked after a guard had seen through a wall. 172 of them went past a wall corner, and that was repaired. No finished file of a game made with this plugin has been opened in a browser, on a phone or on a Windows PC yet.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. A finished game takes one run, and so does a test of a script. A game that doesn't start takes none. Plans are on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the files of the game or script, its title and the test's key presses to api.pagespool.com. To go on with a saved game, it only has to send what is different. Pagespool saves the project and its title, so that you can go on with the game in another chat: for 7 days after its last run on the free plan, with Pro as long as you have the plan and 30 days longer. One earlier version of each game is saved with it. A small test project that Claude writes around your script is saved the same way; a script tested on its own is not. Ask Claude to delete a game and it is deleted. The finished game and a ZIP of its project wait on the server for 60 minutes behind download links and are deleted within ten minutes after that. Anyone who has a link can download the file during that time. A game for the browser is also saved with the project, so that you can play it on pagespool.com or download it again, and it is deleted together with the project. Usage records say which tool was called, when and how the call ended, how large the files were, which system the game was for, whether it was saved already and roughly how much of its text was sent, without the title or a word of the project.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

The games are played and built with [Godot](https://godotengine.org), an open-source game engine.

## Trademarks

Godot and the other product names here are trademarks of their owners. Pagespool is not affiliated with or endorsed by the Godot Foundation or any of them.
