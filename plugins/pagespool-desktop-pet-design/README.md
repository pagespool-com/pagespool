# Desktop Pet Design

Describe a cat, a dog, a frog or a figure of your own, and Claude builds it as a small Windows program: it walks along the bottom of your screen, sleeps and follows the mouse.

## What you can ask

- "Make a little cat that lives on my Windows desktop. It walks along the bottom of the screen and sleeps when I don't touch the mouse."
- "I want a desktop pet that looks like my dog and follows the mouse."
- "Make a desktop pet, a fox that jumps when I click it."

## What you get

- A Windows program (.exe in a ZIP) that starts with a double click after unpacking.
- How to quit the pet, and how it starts together with Windows if you want that.
- The Godot project as a ZIP. It opens in the Godot editor, so you can go on with it yourself.
- Pictures of the pet on a desktop drawn for the test.

Say what it should learn next, also in a new chat, and Claude adds a trick or a second pet to the same program.

The connector was made for games. Where the sections below say "game", your pet is meant.

## What it can't do

The test here has no Windows desktop, so Claude draws one and shows the pet in it. How the pet looks on your own screen, you see when you start it. If you see a box around it or part of it is cut off, say so or send a screenshot, and Claude changes the same program.

The engine here runs Godot 4 projects made of text. It takes no C#, no add-ons, no scripts for the editor (`@tool`) and no picture or sound files, so the pet is drawn in code and its sounds are made in code.

It is for Windows only. There is no version for a Mac or a phone. Clicks on the pet itself don't go through to what is behind it. The pet is a drawing, no photo of your animal, and no figures, names or logos from other programs or games are used.

The Windows program is not signed. Windows warns when it is started for the first time: choose "More info", then "Run anyway".

One idea was tried while this plugin was written: an orange cat that walks, sleeps and runs after the mouse, and a frog that jumps over it. The finished program was started on one Windows PC, and it worked there. It has not been tried on a second one.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. A finished game takes one run, and so does a test of a script. A game that doesn't start takes none. Plans are on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the files of the game or script, its title and the test's key presses to api.pagespool.com. To go on with a saved game, it only has to send what is different. Pagespool saves the project and its title, so that you can go on with the game in another chat: for 7 days after its last run on the free plan, with Pro as long as you have the plan and 30 days longer. One earlier version of each game is saved with it. A small test project that Claude writes around your script is saved the same way; a script tested on its own is not. Ask Claude to delete a game and it is deleted. The finished game and a ZIP of its project wait on the server for 60 minutes behind download links and are deleted within ten minutes after that. Anyone who has a link can download the file during that time. A game for the browser is also saved with the project, so that you can play it on pagespool.com or download it again, and it is deleted together with the project. Usage records say which tool was called, when and how the call ended, how large the files were, which system the game was for, whether it was saved already and roughly how much of its text was sent, without the title or a word of the project.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

The games are played and built with [Godot](https://godotengine.org), an open-source game engine.

## Trademarks

Godot and the other product names here are trademarks of their owners. Pagespool is not affiliated with or endorsed by the Godot Foundation or any of them.
