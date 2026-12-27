# Game Menu & HUD Design

Tell Claude which screens your game needs: a start screen, settings, a shop, an inventory, or the health bar and buttons that stay on screen while you play (the HUD). You click through them in a preview page, then get them for Godot, Unity, Roblox Studio or a browser game.

## What you can ask

- "I'm making a 2D platformer in Godot 4. Make a start screen with Play, Settings and Quit, and a health bar with a coin counter for the levels."
- "Make a shop for my Roblox wave defense game. Players buy guns with cash, see the guns they own in an inventory and switch between them."
- "Make a start menu, a pause menu and touch buttons for my browser game about a lighthouse keeper. It has to work on phones."

## What you get

- A preview page for your browser in which the buttons work, so you can walk from screen to screen
- The same screens for your engine: scenes and a theme for Godot, UXML and USS files with a C# script for Unity, Luau scripts for Roblox Studio, or a script and a style sheet for a browser game
- Steps that say where each file goes and what to click, in the answer and in a file called HOW-TO-USE.txt
- One look for all screens, with simple icons that Claude draws itself
- Texts in the language of your message. Button names you give stay as you wrote them.

You can also ask how to make one of these screens: you get a short answer and then the screen itself. Say "simple" if you want few screens and a plain look.

## What it doesn't do

- Claude writes the files for Unity and Roblox Studio but can't run them in the engine. The preview runs in a browser, so spacing and fonts can differ, and an error can turn up when you import the files. If that happens, paste the error into the chat.
- It doesn't write the game's logic behind the buttons unless you ask for it.
- It doesn't put files into your engine by itself. You copy them in, following the steps in the answer.
- The screens in the engine can look plainer than the preview: in one test the Godot version had a flat background and the default font.
- A question about an error or a line in code you already have gets an answer in the chat, without a preview. If you get only code for a new screen, ask for the preview.
- Icons are plain shapes. It draws no detailed item pictures or characters.

In our tests, the Godot files loaded without errors in Godot 4.7.2. We opened one Unity start menu in Unity and one Roblox shop in Roblox Studio by hand, and both worked. They were made with an earlier wording of these instructions. The touch buttons were tried in a browser at phone size, not on a phone. Other engines were not tried.

## Account and data

You need no Pagespool account and no connector. The plugin is a set of instructions for Claude and sends nothing to Pagespool. Your descriptions and files stay in your chat with Claude.

## Trademarks

Godot, Unity and Roblox are trademarks of their owners. Pagespool is not affiliated with them.
