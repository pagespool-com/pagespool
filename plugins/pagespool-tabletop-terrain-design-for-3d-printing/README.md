# Tabletop Terrain Design for 3D Printing

Describe dungeon tiles, a ruin, a tower or a bridge, and get the pieces for your 3D printer. Claude designs them as one set, so that they fit each other, with stones, bricks and planks on them.

## What you can ask

- "I want to 3D print my own dungeon tiles that click together, with a stone floor and walls, 1 inch squares."
- "I need a ruined half-timbered house for 28 mm figures, with two floors and a roof that comes off, so that I can put figures inside."
- "Make a small station building in H0 for my model railway."

## What you get

- A picture of the pieces put together as a small scene
- STL files with the pieces, lying the way they print
- How many of each piece to print, the layer height and a line on painting
- The OpenSCAD code, with the sizes to change

Ask for another piece, such as a door, a corner or a broken wall, and Claude makes it for the same set.

## What it can't do

It makes no figures of people or monsters, and it puts no names or signs of a game's maker on the pieces. Details under 0.4 mm are lost in print. Each piece or plate fits on a bed of 220 x 220 mm.

Two sets were tried while this plugin was written: dungeon tiles with walls, corners, clips, a door and a pillar for a room of 6 by 8 squares, and a ruined house with a staircase and a church in the same style. They were checked as files and pictures. None of the pieces has been printed yet, so print two tiles and a clip first and see how they fit. A model railway building has not been made yet.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. Each picture takes one run and so does each file, so a single piece usually takes two and a whole set several; code with an error uses none. A run gets 40 seconds, and a model can be up to 25 MB. Plans are on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the OpenSCAD code of your part to api.pagespool.com. The code stays in memory for the call and is gone when it ends. The picture and the model file wait in memory for 60 minutes behind a download link and are deleted then. Anyone who has the link can download the file during that time. Usage records say which tool was called, when and how the call ended. They don't contain your code.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

Models are made by [OpenSCAD](https://openscad.org/), with the libraries BOSL2 and MCAD. Pagespool is not affiliated with or endorsed by the OpenSCAD project.
