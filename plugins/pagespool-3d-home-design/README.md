# 3D Home Design

Describe your house, a flat or a single room, and Claude builds it to your measurements and gives you a walk-through in 3D: rooms with doors and windows, furniture, and the light at any hour of the day.

## What you can ask

- "Design my house in 3D so I can walk through it: 3 bedrooms, an open kitchen and big windows to the garden."
- "Make a 3D model of the apartment we are moving into, 62 m²: living room with open kitchen 6.4 x 4.5 m, bedroom 4 x 3.6 m, bathroom 2.4 x 2.2 m. I want to see the light in the evening."
- "I want to redo my 4 x 5 m bedroom with a walk-in closet and a reading corner. Can I see it in 3D first?"

## What you get

- A web version in one .html file, which opens in a browser with a double click. A Windows program (.exe in a ZIP) or an Android app (.apk) if you ask for one.
- A walk through the rooms at eye height, a button for each room, and a plan from above with the names, sizes and square meters of the rooms.
- A control for the hour of the day, from 6 in the morning to 10 in the evening. The sun moves, and in the evening the lamps come on.
- The Godot project as a ZIP. It opens in the Godot editor, so you can go on with it yourself.

What you didn't say, Claude assumes and tells you: where a door is, how high the windowsill is, which side faces south. Correct it, also in a new chat, and Claude changes the same home.

## What it can't do

It is a picture of an idea, not a building plan. It checks no building law, no statics, no pipes or wiring and no costs, and it makes no PDF or DWG drawing for a builder.

Furniture, plants and lamps are built from shaped parts in real sizes. They are no products from a shop, and the result doesn't look like a photo. The engine takes no picture files, so your own photos, scans and textures can't go in.

The light shows roughly where the sun falls at an hour of the day. It is not a daylight study.

The Windows program is not signed. Windows warns when it is started for the first time: choose "More info", then "Run anyway". The Android app is signed for testing and can't go on Google Play. There are no iPhone apps.

A 3D home needs a graphics chip: on a computer without one it runs slowly.

Test homes made with this plugin were looked at room by room: houses with a garden, one with a pool, one with two stories, flats, a living room, a bedroom, a kitchen and a tiny house. Five of them were opened in Chromium, in a wide window and upright at the size of a phone. In several a test program checked that every room can be reached on foot. Changes in a later chat, such as another bathroom, a stove or a new wall color, came back in the same home. The Windows program and the Android app of a home have not been started on a PC or a phone yet.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. A finished game takes one run, and so does a test of a script. A game that doesn't start takes none. Plans are on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the files of the game or script, its title and the test's key presses to api.pagespool.com. To go on with a saved game, it only has to send what is different. Pagespool saves the project and its title, so that you can go on with the game in another chat: for 7 days after its last run on the free plan, with Pro as long as you have the plan and 30 days longer. One earlier version of each game is saved with it. A small test project that Claude writes around your script is saved the same way; a script tested on its own is not. Ask Claude to delete a game and it is deleted. The finished game and a ZIP of its project wait on the server for 60 minutes behind download links and are deleted within ten minutes after that. Anyone who has a link can download the file during that time. A game for the browser is also saved with the project, so that you can play it on pagespool.com or download it again, and it is deleted together with the project. Usage records say which tool was called, when and how the call ended, how large the files were, which system the game was for, whether it was saved already and roughly how much of its text was sent, without the title or a word of the project.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

The games are played and built with [Godot](https://godotengine.org), an open-source game engine.

## Trademarks

Godot and the other product names here are trademarks of their owners. Pagespool is not affiliated with or endorsed by the Godot Foundation or any of them.
