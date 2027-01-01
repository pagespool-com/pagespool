# Desktop App Design

Describe a small program, and Claude writes it, starts it once as a test and gives you a file for your computer.

## What you can ask

- "Make me a small time tracker for Windows."
- "I need a simple desktop app to track my expenses, with categories and a monthly total."
- "I want a little program for my Windows PC where I type when I started and stopped work, and it tells me my pay with overtime."

## What you get

- A Windows program (.exe in a ZIP) that starts with a double click after unpacking. On a Mac or on Linux, ask for the web version: one .html file that opens in a browser.
- The project of the program as a ZIP. It opens in the Godot editor, so you can go on with it yourself.
- A picture of the running program with example entries, so you see what it looks like.

The program saves what you type on your own computer. Say what is missing, also in a new chat, and Claude adds it to the same program.

The connector was made for games. Where the sections below say "game", your program is meant.

## What it can't do

The engine here runs Godot 4 projects made of text. It takes no C#, no add-ons, no scripts for the editor (`@tool`) and no picture or sound files, so symbols are drawn in code.

These are small programs for one person on one computer. They have no sign-in, no shared data and no version for phones. They can't look into other programs, and they can't remind you of anything while they are closed. The test here has no network, so a program that needs the internet can't be tested.

The Windows program is not signed. Windows warns when it is started for the first time: choose "More info", then "Run anyway".

Claude's test lasts a few seconds. Try the program with a few entries of your own before you rely on its numbers, above all where money or working hours are concerned.

Test programs made with this plugin were used in their web version in Chromium: a time tracker, a stock list for a workshop, a calculator for working hours and pay, and a loan calculator. In the first three, entries were still there after a reload. The pay and loan sums were checked by hand. The pay calculator got a page for each month in a later chat and kept its entries. Two Windows programs were started on Linux with Wine. Their entries were still there after a restart, and also in the next version from a later chat. None has been started on a Windows PC yet.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. A finished game takes one run, and so does a test of a script. A game that doesn't start takes none. Plans are on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the files of the game or script, its title and the test's key presses to api.pagespool.com. To go on with a saved game, it only has to send what is different. Pagespool saves the project and its title, so that you can go on with the game in another chat: for 7 days after its last run on the free plan, with Pro as long as you have the plan and 30 days longer. One earlier version of each game is saved with it. A small test project that Claude writes around your script is saved the same way; a script tested on its own is not. Ask Claude to delete a game and it is deleted. The finished game and a ZIP of its project wait on the server for 60 minutes behind download links and are deleted within ten minutes after that. Anyone who has a link can download the file during that time. A game for the browser is also saved with the project, so that you can play it on pagespool.com or download it again, and it is deleted together with the project. Usage records say which tool was called, when and how the call ended, how large the files were, which system the game was for, whether it was saved already and roughly how much of its text was sent, without the title or a word of the project.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

The games are played and built with [Godot](https://godotengine.org), an open-source game engine.

## Trademarks

Godot and the other product names here are trademarks of their owners. Pagespool is not affiliated with or endorsed by the Godot Foundation or any of them.
