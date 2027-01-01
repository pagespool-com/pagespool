# Realistic 3D Game Design

Describe a place, and Claude builds it as a small 3D game that looks as real as the engine allows here: low sun and long shadows, fog, rain, water, bark, stone and wet asphalt. Claude plays it in the Godot engine, looks at the pictures and gives you the finished file.

## What you can ask

- "Make a forest walking game that looks as real as possible, with sun coming through the trees and fog."
- "A realistic 3D game on a wet street at night in the rain, with neon signs. I walk around and look for my lost dog."
- "Make a realistic 3D sea game: I steer a small boat through waves to a lighthouse at sunset."

## What you get

- A Windows program (.exe in a ZIP), a web version in one .html file or an Android app (.apk). If you don't say which, you get the web version, which opens in a browser with a double click.
- The Godot project as a ZIP. It opens in the Godot editor, so you can go on with it yourself.
- Pictures of the running game, so you see what it looks like.

The first version is one small place with something to do in it. Say what should look different, also in a new chat, and Claude changes the same game: the light, the time of day, the weather, the water, the plants.

## What it can't do

The engine here runs Godot 4 projects made of text. It takes no C#, no add-ons, no scripts for the editor (`@tool`) and no picture or sound files, so games are drawn in code and their sounds are made in code.

Realistic here means light, air and surfaces, not photographs. All trees, houses and surfaces are made in code, so leaves and grass look like cut shapes when you stand close to them. There are no people with real faces, no scanned objects and no ray tracing. Every version uses the engine's simplest way of drawing, so that a Windows program should look like the pictures you see in the chat. A place with too many plants or lamps can be too slow to draw here in time. You still get the game, but without pictures in the chat, so you are the first to see it run. That happens most often with forests.

Games for the web and Android can't go online, so they have no online high scores and no online multiplayer. There are no iPhone apps.

The Windows program is not signed. Windows warns when it is started for the first time: choose "More info", then "Run anyway". The Android app is signed for testing and can't go on Google Play. A newer version installs over the old one and keeps the scores and progress saved in it, as long as Claude goes on with the same saved game.

Test games made with this plugin were opened in Chromium, also upright at the size of a phone, among them a boat trip to a lighthouse and two forests, one of which a second chat turned into a rainy evening. In the engine a test program reached the end of a forest walk, of the boat trip and of the search on a wet street, each in one and a half minutes or less, so these games are short. The Android app and the Windows program of a game made with this plugin have not been started on a phone or a PC yet. These games need a graphics chip: on a computer without one they run slowly, and how smoothly they run on a phone has not been measured.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. A finished game takes one run, and so does a test of a script. A game that doesn't start takes none. Plans are on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the files of the game or script, its title and the test's key presses to api.pagespool.com. To go on with a saved game, it only has to send what is different. Pagespool saves the project and its title, so that you can go on with the game in another chat: for 7 days after its last run on the free plan, with Pro as long as you have the plan and 30 days longer. One earlier version of each game is saved with it. A small test project that Claude writes around your script is saved the same way; a script tested on its own is not. Ask Claude to delete a game and it is deleted. The finished game and a ZIP of its project wait on the server for 60 minutes behind download links and are deleted within ten minutes after that. Anyone who has a link can download the file during that time. A game for the browser is also saved with the project, so that you can play it on pagespool.com or download it again, and it is deleted together with the project. Usage records say which tool was called, when and how the call ended, how large the files were, which system the game was for, whether it was saved already and roughly how much of its text was sent, without the title or a word of the project.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

The games are played and built with [Godot](https://godotengine.org), an open-source game engine.

## Trademarks

Godot and the other product names here are trademarks of their owners. Pagespool is not affiliated with or endorsed by the Godot Foundation or any of them.
