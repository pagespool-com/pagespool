# Open World Game Design

Describe an open world game, and Claude writes it, plays it in the Godot engine and gives you the finished file: a place to walk and drive through, with cars, people, jobs and a map.

## What you can ask

- "I want to try building a small open world sandbox game and then make it bigger over time."
- "Make an island where I can drive around and do missions, with a village, a harbor and a mountain road."
- "Make a game where I can drive around a city and do missions."

## What you get

- A Windows program (.exe in a ZIP), a web version in one .html file or an Android app (.apk). If you don't say which, you get the web version, which opens in a browser with a double click.
- The Godot project as a ZIP. It opens in the Godot editor, so you can go on with it yourself.
- Pictures of the running game, so you see what it looks like.

The first version is one place you can play in, such as one district of a city or one small island. Say what should come next, also in a new chat, and Claude adds it to the same game: the police, a beach, a harbor with ramps, a boat you can buy, rain at night.

## What it can't do

The engine here runs Godot 4 projects made of text. It takes no C#, no add-ons, no scripts for the editor (`@tool`) and no picture or sound files, so games are drawn in code and their sounds are made in code.

Cars, people and houses are built from simple shaped parts. They don't look like the games of a big studio. No names, places, figures or logos from other games are used. A world here is a few dozen blocks or a small island, not a whole country. Each addition makes the game heavier. When building the world takes the engine here too long, nothing is built, no run is used, and Claude has to make the game lighter.

Games for the web and Android can't go online, so they have no online high scores and no online multiplayer. There are no iPhone apps.

The Windows program is not signed. Windows warns when it is started for the first time: choose "More info", then "Run anyway". The Android app is signed for testing and can't go on Google Play. A newer version installs over the old one and keeps the scores and progress saved in it, as long as Claude goes on with the same saved game.

Test games made with this plugin, four cities among them, were opened in Chromium, also upright at the size of a phone, and driven through the first streets. One city was made in one chat and extended in three more: with police, then a harbor district, then more cars and people and rain at night. A test program then played with the games' own keys. In one city it did eight jobs in a row, of three kinds. In the extended city it delivered a parcel, collected packages and shook off the police, but it did not manage every job. The Android app and the Windows program of a game made with this plugin have not been started on a phone or a PC yet. A 3D game needs a graphics chip: on a computer without one it runs slowly.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. A finished game takes one run, and so does a test of a script. A game that doesn't start takes none. Plans are on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the files of the game or script, its title and the test's key presses to api.pagespool.com. To go on with a saved game, it only has to send what is different. Pagespool saves the project and its title, so that you can go on with the game in another chat: for 7 days after its last run on the free plan, with Pro as long as you have the plan and 30 days longer. One earlier version of each game is saved with it. A small test project that Claude writes around your script is saved the same way; a script tested on its own is not. Ask Claude to delete a game and it is deleted. The finished game and a ZIP of its project wait on the server for 60 minutes behind download links and are deleted within ten minutes after that. Anyone who has a link can download the file during that time. A game for the browser is also saved with the project, so that you can play it on pagespool.com or download it again, and it is deleted together with the project. Usage records say which tool was called, when and how the call ended, how large the files were, which system the game was for, whether it was saved already and roughly how much of its text was sent, without the title or a word of the project.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

The games are played and built with [Godot](https://godotengine.org), an open-source game engine.

## Trademarks

Godot and the other product names here are trademarks of their owners. Pagespool is not affiliated with or endorsed by the Godot Foundation or any of them.
