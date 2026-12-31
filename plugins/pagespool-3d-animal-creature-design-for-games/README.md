# 3D Animal & Creature Design for Games

Describe an animal or a monster, and Claude makes it in 3D with a skeleton and movements: a fox that runs, a dragon that breathes fire, a spider that attacks, in one GLB file for your game.

## What you can ask

- "Make a red dragon as the boss for my game. It should fly, roar and breathe fire."
- "I need a brown horse with a white mane for my Godot game that walks, trots, runs and rears."
- "Make a wolf and a fox in the same style for my forest game, with walk, run, bite and sleep."

## What you get

- A page in one .html file. It opens in a browser and plays every movement: turn the creature, zoom in, slow it down, choose the next movement and save the GLB file.
- The GLB file with body, skeleton and movements.
- A ZIP with the GLB file and a Godot project in which the creature stands.
- Pictures from the front, from the back and close up, and six moments of each movement, which Claude looks at before you do.

Ready bodies are a fox, a dog, a panda, a horse, an eagle, a seagull, a dragon, a T. rex, a lizard, a shark, a whale, a snake and a spider. In new colors, sizes and proportions, with horns, a mane or a saddle, they become other animals. For a cat, a cow or an owl Claude builds the body from shapes on a skeleton that fits. Each kind has between 6 and 19 movements, and most ready bodies have 1,000 to 4,000 triangles.

Creatures are saved, so you can come back and say "make it larger and give it horns". Several can stand in one project, and Claude can make a small game with them.

## Into your own engine

The GLB file holds the body, the skeleton and the movements. Sizes are in metres, and the feet stand on the ground at the zero point. The answer names each movement as it is called in the file and, for walking and running, the speed at which the feet don't slide.

- Godot: drag the file into the project. Loops are set.
- Unity: install the free package glTFast once (Package Manager, "Install package by name", `com.unity.cloud.gltfast`), then drag the file into Assets.
- Unreal Engine: drag the file into the Content Browser.
- Roblox Studio: File, Import. Roblox takes one movement from a file, so ask for one file per movement.
- A web page: load it with the GLTFLoader of three.js.

Every creature is played in Godot before you get it. We have opened a finished fox in Unity too, but no creature in Unreal Engine or Roblox Studio.

## What it can't do

The style is that of a stylized game: painted bodies with few triangles, no fur and no feathers that move. A creature that Claude builds from shapes looks simpler than a ready one. Animals on two legs that act like people belong to the plugin 3D Character Design for Games. It copies no creature from a film, a game or a brand and turns no photo into a model.

An animal has the movements of its kind and no others: a fox can't fly, and a shark can't walk.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. One call that makes or changes a creature takes one run. When a creature can't be made, there are no files and the call takes none. Plans are on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the name of the creature, its body, colors, proportions and movements, and the script for what is added to it to api.pagespool.com. To go on with a saved creature, it only has to send what is different. Pagespool saves the creature and its name, so that you can go on with it in another chat: for 7 days after its last run on the free plan, with Pro as long as you have the plan and 30 days longer. One earlier version is saved with it. Ask Claude to delete it and it is deleted. The finished page, the GLB file and the ZIP wait on the server for 60 minutes behind download links and are deleted within ten minutes after that. Anyone who has a link can download the file during that time. Usage records say which tool was called, when and how the call ended, how large the files were and whether the creature was saved already, without a title, a name or a word of a script.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

The creatures are put together by our own program and played and drawn with [Godot](https://godotengine.org), an open-source game engine. The ready bodies and movements come from the free libraries of Quaternius, Mesh2Motion and Kenney under CC0, so you may use them in games that you sell.

## Trademarks

Godot and the other product names here are trademarks of their owners. Pagespool is not affiliated with or endorsed by the Godot Foundation or any of them.
