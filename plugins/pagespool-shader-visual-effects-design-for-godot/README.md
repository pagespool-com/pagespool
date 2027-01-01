# Shader & Visual Effects Design for Godot

Describe an effect for your Godot game, and Claude writes the shader, runs it in the engine and looks at the pictures before you copy it.

## What you can ask

- "I need a stylized water shader for my Godot 4 game, 3D, with foam where it touches the rocks."
- "Godot 4, 2D pixel game: when an enemy dies, I want him to burn away from the bottom to the top instead of just disappearing."
- "I need a fire effect and an explosion for my Godot 4 game."

## What you get

- The shader as text (.gdshader), and a script where the effect needs one.
- Where it goes in your project: the node, the material and the settings.
- A table of the values you can turn, such as colors, speed and size.
- Pictures of the effect on a small test stage.

If you want to see it move, ask for the web version of the stage, one .html file that opens in a browser, or for its Godot project as a ZIP. Say what should change, also in a new chat, and Claude goes on with the same effect. You can also paste a shader that shows an error or the wrong picture.

The connector was made for games. Where the sections below say "game", the small stage with your effect is meant.

## What it can't do

The engine here runs Godot 4 projects made of text. It takes no C#, no add-ons, no scripts for the editor (`@tool`) and no picture or sound files. Patterns such as waves and flames are made by the shader itself or from Godot's own noise.

It is for Godot 4. For Unity, Unreal Engine or Roblox this plugin is of no use.

The test draws with Godot's Compatibility renderer, without a graphics card. Forward+ and Mobile can't be tested here, and neither can a phone. How fast an effect runs in your game, you see only there.

These effects were made while this plugin was written, and all of them ran in the Godot engine: water with foam in three looks, the same water at night with a moon, lava, an enemy that burns away, a shield that lights up where it is hit, and a screen that shakes and turns red. The foam flickered when the camera moved; that was seen in the pictures and repaired. None of the effects has been tried in somebody's own game, in Forward+ or on a phone yet.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. A finished game takes one run, and so does a test of a script. A game that doesn't start takes none. Plans are on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the files of the game or script, its title and the test's key presses to api.pagespool.com. To go on with a saved game, it only has to send what is different. Pagespool saves the project and its title, so that you can go on with the game in another chat: for 7 days after its last run on the free plan, with Pro as long as you have the plan and 30 days longer. One earlier version of each game is saved with it. A small test project that Claude writes around your script is saved the same way; a script tested on its own is not. Ask Claude to delete a game and it is deleted. The finished game and a ZIP of its project wait on the server for 60 minutes behind download links and are deleted within ten minutes after that. Anyone who has a link can download the file during that time. A game for the browser is also saved with the project, so that you can play it on pagespool.com or download it again, and it is deleted together with the project. Usage records say which tool was called, when and how the call ended, how large the files were, which system the game was for, whether it was saved already and roughly how much of its text was sent, without the title or a word of the project.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

The games are played and built with [Godot](https://godotengine.org), an open-source game engine.

## Trademarks

Godot and the other product names here are trademarks of their owners. Pagespool is not affiliated with or endorsed by the Godot Foundation or any of them.
