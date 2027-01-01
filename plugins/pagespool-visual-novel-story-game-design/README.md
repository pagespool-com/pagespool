# Visual Novel & Story Game Design

Describe a story, and Claude writes it as a game with choices, plays it in the Godot engine and gives you the finished file.

## What you can ask

- "Make a visual novel about a cook on a spaceship who finds a stowaway in the pantry, with three endings."
- "I want a dating sim set in a small jazz bar, with three characters to get to know."
- "Turn my story idea into a game with choices for my Android phone: a detective on a night train."

## What you get

- A web version in one .html file, a Windows program (.exe in a ZIP) or an Android app (.apk). If you don't say which, you get the web version, which opens in a browser with a double click.
- The Godot project as a ZIP. It opens in the Godot editor, so you can go on with it yourself.
- Pictures of the running game, so you see what it looks like.

A long story starts as one short tale you can play to its endings. Say what should come next, such as a new character, another chapter or one more ending, also in a new chat, and Claude adds it to the same game.

## What it can't do

The engine here runs Godot 4 projects made of text. It takes no C#, no add-ons, no scripts for the editor (`@tool`) and no picture or sound files, so games are drawn in code and their sounds are made in code.

The characters and places are drawings made of simple shapes. They don't look like the paintings of an illustrator, and no figures, names or logos from other games are used. There are no recorded voices.

It makes no files for Ren'Py or Twine. Games for the web and Android can't go online, so they have no online high scores and no online multiplayer. There are no iPhone apps.

The Windows program is not signed. Windows warns when it is started for the first time: choose "More info", then "Run anyway". The Android app is signed for testing and can't go on Google Play. A newer version installs over the old one and keeps the progress saved in it, as long as Claude goes on with the same saved game.

One test game, about three siblings and a lighthouse, was played by an automatic player in the engine itself to all three endings, in the sizes of a laptop and a phone. It was also played by touch in Chromium at the size of a phone up to the second scene. A second one, a dating sim in a jazz bar, was played to all its endings the same way, and again after a fourth person with an ending of his own had been added in a new chat. No person has played one of them to the end. The Android app and the Windows program of a game made with this plugin have not been started on a phone or a PC yet.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. A finished game takes one run, and so does a test of a script. A game that doesn't start takes none. Plans are on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the files of the game or script, its title and the test's key presses to api.pagespool.com. To go on with a saved game, it only has to send what is different. Pagespool saves the project and its title, so that you can go on with the game in another chat: for 7 days after its last run on the free plan, with Pro as long as you have the plan and 30 days longer. One earlier version of each game is saved with it. A small test project that Claude writes around your script is saved the same way; a script tested on its own is not. Ask Claude to delete a game and it is deleted. The finished game and a ZIP of its project wait on the server for 60 minutes behind download links and are deleted within ten minutes after that. Anyone who has a link can download the file during that time. A game for the browser is also saved with the project, so that you can play it on pagespool.com or download it again, and it is deleted together with the project. Usage records say which tool was called, when and how the call ended, how large the files were, which system the game was for, whether it was saved already and roughly how much of its text was sent, without the title or a word of the project.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

The games are played and built with [Godot](https://godotengine.org), an open-source game engine.

## Trademarks

Godot and the other product names here are trademarks of their owners. Pagespool is not affiliated with or endorsed by the Godot Foundation or any of them.
