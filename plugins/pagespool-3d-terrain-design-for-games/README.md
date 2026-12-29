# 3D Terrain Design for Games

Name a mountain, an island or a canyon, and Claude gets its real landscape as terrain for your game. It makes real landscapes and no invented ones.

## What you can ask

- "Get me Mount Fuji as terrain for Unity, about 20 km wide, with the values for the import."
- "I'm making a survival game in Unreal Engine on a volcanic island. Pick a real island that fits and make the landscape."
- "Make a heightmap of the Grand Canyon for Godot. The player walks, so keep it small."

## What you get

- A heightmap in the size and format your engine takes: 16-bit PNG for Unreal Engine and Roblox Studio, 16-bit RAW for Unity, EXR for the Terrain3D add-on in Godot. For any other program it is a 16-bit PNG.
- The import steps with the scale values to type in, so that the mountains are neither stretched nor squashed
- Three masks for painting the ground: water, steep rock and flat ground
- A picture of the landscape in the chat, with its lowest and highest point
- The license texts of the height data. You may sell a game made with it, and these texts have to go along.

You don't have to name a place. Describe the game, and Claude suggests a real landscape that fits. The land can also be smaller or larger in the game than in reality.

## What it can't do

It doesn't invent a landscape: a level or an island that you lay out yourself, with a river here and a town there, is not what it is for. There are no towns, roads or trees in the terrain, and no aerial photos. If you want some on it, say so, and Claude writes a script or the steps for your engine. One point has one height, so caves, arches and overhangs are missing. The heights lie 10 meters apart in the USA and Switzerland and 30 meters elsewhere: mountains, valleys and coasts look right, but up close the ground is soft until you add fine noise and rocks in the engine. Outside the USA and Switzerland, narrow summits and steep small islands can come out clearly too low, because the height data smooths them: the highest point of Rarotonga is 652 meters high and comes out at 505. You import the files yourself, following the steps in the answer.

The terrain of Mount Fuji was opened by hand in Unity, Unreal Engine, Roblox Studio and Godot, and it worked.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. One landscape takes one run, and a changed one takes another. A square can be 1 to 300 km wide. A call that fails uses none. Plans are on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the name of the place, its coordinates, the size and the engine to api.pagespool.com. They are used for the one call and not kept. The finished package waits on the server for 60 minutes behind a download link and is deleted within ten minutes after that. Anyone who has the link can download it during that time. The heights are read from public servers, which see the area and nothing about you. Usage records say which tool was called, when and how the call ended, without the place.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

The heights are cut and converted with [GDAL](https://gdal.org), an open-source library for map data.

## Trademarks

GDAL, Unity, Unreal Engine, Godot and Roblox are trademarks of their owners. Pagespool is not affiliated with any of them.
