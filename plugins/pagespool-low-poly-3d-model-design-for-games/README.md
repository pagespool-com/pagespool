# Low Poly 3D Model Design for Games

Say which models your game needs, and Claude makes them as one matching set: houses, vehicles, trees, furniture and props, as GLB files for Unity, Unreal Engine, Godot, Roblox Studio or a web page.

## What you can ask

- "Make ten low poly models for my village game in one style: a cottage, a windmill, a well, a market stall, a tree, a fence, a hand cart, a bench, a street lamp and a barrel."
- "Low poly cars for my racing game in Unity: a small hatchback, a pickup, a police car and a delivery truck. The wheels should be able to spin."
- "I need furniture for a small apartment in my game, as GLB files for Unreal."

## What you get

- A page in one .html file. It opens in a browser, shows the whole set side by side, turns each model and saves it as a GLB file.
- A ZIP with a GLB file for each model and the set as a Godot project, with the scripts the models are made by.
- The size of each model in metres and its number of triangles. Most props have 200 to 1,500, a house or a car up to 3,000.
- Pictures from the front and from the back, which Claude looks at before you do. The check also names pieces that hang in the air and shapes with a hole.

All models of a set share one palette. Say "make the roofs blue", and every roof in the set is blue. A set is saved, so you can come back and add a bridge or a bakery in the same style. It can also become a small game: ask Claude to let you walk around between your models.

## Into your own engine

Sizes are in metres and the zero point is on the ground, so a model stands where you put it. Wheels, doors and rotors are parts of their own and turn round their axle or hinge. The colors are inside the file.

Godot and Unreal Engine take the files when you drag them in, and Roblox Studio through File, Import. Unity first needs its free package glTFast: in the Package Manager choose "Install package by name" and type `com.unity.cloud.gltfast`. We opened finished sets in Godot and in Blender and a single model in Unity, but nothing in Unreal Engine or Roblox Studio.

## What it can't do

The style is low poly: flat faces and plain colors, without painted textures. There are no faces with expressions. Simple animals work, but they stand still: Claude makes a person or an animal that walks with another tool of the same connector. It doesn't turn a photo into a model and doesn't copy figures or cars from known games, films or brands.

Several closed shapes can stand inside each other in one model. That is usual for games, but not made for a 3D printer. Collision shapes are up to your engine.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. One call that makes or changes up to 12 models takes one run. While a model has an error, no files are handed out and the call takes none. Plans are on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the scripts of the models, their names and colors and the title of the set to api.pagespool.com. To go on with a saved set, it only has to send what is different. Pagespool saves the set and its title, so that you can go on with it in another chat: for 7 days after its last run on the free plan, with Pro as long as you have the plan and 30 days longer. One earlier version of each set is saved with it. Ask Claude to delete a set and it is deleted. The finished page and the ZIP wait on the server for 60 minutes behind download links and are deleted within ten minutes after that. Anyone who has a link can download the file during that time. Usage records say which tool was called, when and how the call ended, how large the files were and whether the set was saved already, without its title, a name or a word of a script.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

The models are built and drawn with [Godot](https://godotengine.org), an open-source game engine.

## Trademarks

Godot and the other product names here are trademarks of their owners. Pagespool is not affiliated with or endorsed by the Godot Foundation or any of them.
