# 3D Character Design for Games

Describe a character, and Claude makes it in 3D with a skeleton and movements: a hero, a villager, a zombie or a robot that walks, runs, jumps, fights and dances, in one GLB file for your game.

## What you can ask

- "Make a 3D character for my game: a ranger with red hair and a green tunic who can walk, run, jump and shoot a bow."
- "I need a small round robot for my Unity game that walks, waves and dances."
- "Make three villagers for my game in the same style: a baker, a blacksmith and a farmer, each with idle, walk and one movement of the job."

## What you get

- A page in one .html file. It opens in a browser and plays every movement: turn the character, zoom in, slow it down, choose the next movement and save the GLB file.
- The GLB file with body, skeleton and movements.
- A ZIP with the GLB file and a Godot project in which the character stands.
- Pictures from the front, from the back and close up, and six moments of each movement, which Claude looks at before you do.

People come in fantasy clothes as a woman or a man, with long, tied, parted or short hair or a beard, and take other colors, another height and other proportions. Hats, capes, armor, bags and tools are added to them. Robots and toy figures are built from shapes on the same skeleton. There are 216 movements for people to choose from by name. A woman or a man has about 7,000 to 12,000 triangles.

Characters are saved, so you can come back and say "give her a blue cape" or "now she should climb too". Several can stand in one project, and Claude can make a small game in which you walk around as one of them.

## Into your own engine

The GLB file holds the body, the skeleton and the movements. Sizes are in metres, and the feet stand on the ground at the zero point. The answer names each movement as it is called in the file and, for walking and running, the speed at which the feet don't slide.

- Godot: drag the file into the project. Loops are set.
- Unity: install the free package glTFast once (Package Manager, "Install package by name", `com.unity.cloud.gltfast`), then drag the file into Assets.
- Unreal Engine: drag the file into the Content Browser.
- Roblox Studio: File, Import. Roblox takes one movement from a file, so ask for one file per movement.
- A web page: load it with the GLTFLoader of three.js.

Every character is played in Godot before you get it. We have opened a finished character in Unity too, but none in Unreal Engine or Roblox Studio.

## What it can't do

The style is that of a stylized game: no lifelike faces, no moving lips, no hair or cloth that swings. A ready body wears a villager's or a ranger's clothes, and other clothes are those two in new colors with added pieces. It copies no figure from a film, a game or a brand, makes no likeness of a real person and turns no photo into a model.

Added pieces follow the body stiffly, so in a wide movement a hand can go through a large bag. The answer names the movement when that happens. For animals and monsters there is a plugin of its own, 3D Animal & Creature Design for Games.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. One call that makes or changes a character takes one run. When a character can't be made, there are no files and the call takes none. Plans are on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the name of the character, its body, clothes, colors, proportions and movements, and the script for what is added to it to api.pagespool.com. To go on with a saved character, it only has to send what is different. Pagespool saves the character and its name, so that you can go on with it in another chat: for 7 days after its last run on the free plan, with Pro as long as you have the plan and 30 days longer. One earlier version is saved with it. Ask Claude to delete it and it is deleted. The finished page, the GLB file and the ZIP wait on the server for 60 minutes behind download links and are deleted within ten minutes after that. Anyone who has a link can download the file during that time. Usage records say which tool was called, when and how the call ended, how large the files were and whether the character was saved already, without a title, a name or a word of a script.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

The characters are put together by our own program and played and drawn with [Godot](https://godotengine.org), an open-source game engine. The ready bodies, clothes and movements come from the free libraries of Quaternius, Mesh2Motion and Kenney under CC0, so you may use them in games that you sell.

## Trademarks

Godot and the other product names here are trademarks of their owners. Pagespool is not affiliated with or endorsed by the Godot Foundation or any of them.
