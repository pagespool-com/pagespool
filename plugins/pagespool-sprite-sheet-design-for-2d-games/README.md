# Sprite Sheet Design for 2D Games

Describe a character, an enemy or an animal, and Claude makes its sprite sheet, with the same face, clothes and size in every frame.

## What you can ask

- "Make a pixel art sprite sheet of a ranger with a sword for my top-down RPG: idle, walk and attack in four directions."
- "I need a fox for a platformer that stands, walks, runs and jumps, 48 pixels high."
- "Make a zombie enemy for an isometric game, with walk, attack and death."

## What you get

- The sheet as one PNG with a clear background, every cell the same size (a very large sheet comes as one PNG for each movement)
- A GIF that shows the movements
- A SpriteFrames file for Godot 4
- A JSON file with the size of a cell, the rows and the speed of each movement, for other engines

The figure is saved. Ask for another hat, a new color or three more movements, also in another chat. New movements come out in the same size and colors.

## What it can't do

People wear one of two sets of fantasy clothes, which can be recolored and get hats, armor or tools built from simple shapes. An animal without a ready body, such as a cat or a cow, and a robot are built from such shapes too and look plainer. There are ready bodies for a fox, a dog, a panda, a horse and some birds and creatures.

You can't send pictures to the connector, so it can't animate a drawing or a sprite of yours. It makes no real persons and no characters from known games or films. There is one figure in a sheet.

A figure is a 3D model that is filmed frame by frame and turned into pixels. No AI image model paints it, and it is not the work of a pixel artist.

Sheets from this connector were opened in Godot 4.8, and every frame was compared. Nobody has tried them in Unity, GameMaker, RPG Maker or Phaser yet.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. Each drawn sheet is one run. A call that finds an error in a shape uses none. A sheet has up to 8 movements of 2 to 16 frames, and the figure is 16 to 256 pixels high. Large figures in eight directions leave room for fewer movements in one sheet. Opening or deleting something saved uses no run. What Pro includes is on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the description of the figure: its name, body, clothes, colors, added shapes and the list of movements to api.pagespool.com. Pagespool draws it in a program without a network, whose copy is deleted when the call ends. It saves the description and the title in your account, with one earlier version, so that you can go on later: for 7 days after it was last drawn, or, with Pro, for as long as you have the plan and 30 days after it ends. Ask Claude to delete a figure and it is deleted at once. The finished files wait on the server for 60 minutes behind their download links and are deleted within ten minutes after that. Anyone who has a link can download the file during that time. Usage records say which tool was called, when and how the call ended, and roughly how large the description was. They don't contain its title, its text or its pictures.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

The figures are filmed with [Godot Engine](https://godotengine.org/). The ready bodies, clothes and movements come from [Quaternius](https://quaternius.com/) and [Mesh2Motion](https://mesh2motion.org/), who gave them to the public domain (CC0 1.0).

## Trademarks

Godot, Tiled and the other product names here are trademarks or names of their owners. Pagespool is an independent service and not affiliated with or endorsed by the Godot Foundation, the makers of Tiled or any of the others.
