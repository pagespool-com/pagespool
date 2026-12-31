# Realistic 3D Model Design for Games

Say what your game needs, and Claude builds it as 3D models with the surface of real wood, brick, stone, metal or leather: furniture, crates, doors, lamps, ruins and houses, as GLB files.

## What you can ask

- "Make a realistic old wooden chest with iron bands for my game. The lid should open."
- "I need furniture for a detective's office in Unreal: a desk, a leather armchair, a filing cabinet and a lamp."
- "Make a ruined brick house with a slate roof for my horror game, as GLB."

## What you get

- A page in one .html file. It opens in a browser, shows the whole set side by side, turns each model and saves it as a GLB file.
- A ZIP with a GLB file for each model and the set as a Godot project, with the scripts the models are made by.
- The size of each model in metres and its number of triangles.
- Pictures from the front and from the back, which Claude looks at before you do. The check also names pieces that hang in the air and shapes with a hole.

There are 38 surfaces to choose from, among them oak, old planks, bark, brick, stone, slate, plaster, concrete, rusty metal, corrugated iron, roof tiles, leather, denim, sand and snow. They are photos from the free library Poly Haven, laid on in their real size, with relief and shine. Each GLB file has the photos inside: 512 pixels each for color, relief and roughness.

A set is saved, so you can come back and add a chair in the same wood or make everything older.

## Into your own engine

Sizes are in metres and the zero point is on the ground, so a model stands where you put it. Lids, doors and wheels are parts of their own and turn round their hinge or axle.

Godot and Unreal Engine take the files when you drag them in, and Roblox Studio through File, Import. Unity first needs its free package glTFast: in the Package Manager choose "Install package by name" and type `com.unity.cloud.gltfast`. The pictures in the answer show the finished files in Godot. We have opened a finished model in Unity too, but none in Unreal Engine or Roblox Studio.

## What it can't do

The shapes come from a script that puts boxes, turned and bent forms together, so furniture, buildings and tools come out well. People, plants with single leaves and folded cloth don't. A photo repeats on a large wall, and there are no scratches or stains in a place you choose. It turns no photo of yours into a model and copies no product of a brand.

In a game that Claude builds through this connector the models have plain colors in place of the photos. For your own project use the GLB files.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. One call that makes or changes up to 12 models takes one run. While a model has an error, no files are handed out and the call takes none. Plans are on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the scripts of the models, their names, colors and surfaces and the title of the set to api.pagespool.com. To go on with a saved set, it only has to send what is different. Pagespool saves the set and its title, so that you can go on with it in another chat: for 7 days after its last run on the free plan, with Pro as long as you have the plan and 30 days longer. One earlier version is saved with it. Ask Claude to delete it and it is deleted. The finished page, the ZIP and the GLB files wait on the server for 60 minutes behind download links and are deleted within ten minutes after that. Anyone who has a link can download the file during that time. Usage records say which tool was called, when and how the call ended, how large the files were and whether the set was saved already, without a title, a name or a word of a script.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

The models are built and drawn with [Godot](https://godotengine.org), an open-source game engine. The surfaces are photos from [Poly Haven](https://polyhaven.com), which gives them away under CC0.

## Trademarks

Godot and the other product names here are trademarks of their owners. Pagespool is not affiliated with or endorsed by the Godot Foundation or any of them.
