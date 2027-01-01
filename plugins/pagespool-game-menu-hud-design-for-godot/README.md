# Game Menu & HUD Design for Godot

Describe the menus of your game, and Claude builds them in Godot. You click through them in your browser and copy them into your own project.

## What you can ask

- "I need a main menu and a pause menu for my Godot game."
- "Make a health bar and an ammo counter HUD for my FPS in Godot 4."
- "My game's menu looks like the default gray Godot buttons. Make it look like a real fantasy game."

## What you get

- A web version in one .html file: your menus over a small stand-in for your game, to click through on a computer or a phone.
- The Godot project as a ZIP. Its `ui` folder has a scene for each screen, one theme for all of them and short scripts. You copy it into your project; the steps and the lines of code are in the answer.
- Pictures of the screens.

You don't have to paste anything. If you paste a small project (project.godot, the scripts and the scenes), Claude builds the menus into it. Say what should change, also in a new chat, and Claude goes on with the same menus.

## What it can't do

The engine here runs Godot 4 projects made of text. It takes no C#, no add-ons, no scripts for the editor (`@tool`) and no picture or sound files. Frames, icons and backgrounds are drawn as simple vector pictures (.svg), and the letters are Godot's own typeface, made bolder, wider or slanted. You put your own pictures and fonts in afterwards, in the Godot editor.

It is for Godot 4. For Unity, Unreal Engine or Roblox this plugin is of no use.

Claude doesn't see the parts of your game that you don't paste. It guesses the kind of game and says what it guessed. Buttons such as "Continue" and values such as health need a line of code in your game before they do something.

Test menus made with this plugin were used in Chromium at the size of a computer window and of a phone: title, pause and settings screens, an inventory with dragging, and a shop with health and mana bars. Displays for a racing game and a platformer were copied into two other small Godot projects by the steps in the answer, and both projects ran without an error. A game over screen was added to a set of menus in a later chat. No gamepad has been tried yet.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. A finished game takes one run, and so does a test of a script. A game that doesn't start takes none. Plans are on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the files of the game or script, its title and the test's key presses to api.pagespool.com. To go on with a saved game, it only has to send what is different. Pagespool saves the project and its title, so that you can go on with the game in another chat: for 7 days after its last run on the free plan, with Pro as long as you have the plan and 30 days longer. One earlier version of each game is saved with it. A small test project that Claude writes around your script is saved the same way; a script tested on its own is not. Ask Claude to delete a game and it is deleted. The finished game and a ZIP of its project wait on the server for 60 minutes behind download links and are deleted within ten minutes after that. Anyone who has a link can download the file during that time. A game for the browser is also saved with the project, so that you can play it on pagespool.com or download it again, and it is deleted together with the project. Usage records say which tool was called, when and how the call ended, how large the files were, which system the game was for, whether it was saved already and roughly how much of its text was sent, without the title or a word of the project.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

The games are played and built with [Godot](https://godotengine.org), an open-source game engine.

## Trademarks

Godot and the other product names here are trademarks of their owners. Pagespool is not affiliated with or endorsed by the Godot Foundation or any of them.
