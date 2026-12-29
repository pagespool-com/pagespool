# Real City Map Design for Minecraft

Name a real town, and Claude makes its streets, houses and hills into a world you can walk through, one block for one meter. It copies places that exist and invents none.

NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.

## What you can ask

- "Make a Minecraft world of Hallstatt in winter for my tablet and plan a walk past its sights."
- "I want the old town of Rothenburg ob der Tauber in Minecraft Java with zombies at night. Give me a goal for each night."
- "Put the streets around Shibuya Crossing into Minecraft Java with furnished rooms, and suggest what I could build there."

## What you get

- The world as a download: a zip for the Java Edition, an .mcworld file for the Bedrock Edition
- The steps to open it on your device
- A picture of the place from above
- The start, the sights and the streets with their block coordinates, and commands that take you there
- Something to do in it, made from the real streets and sights: a walk, goals for surviving or a building project

You can also ask for a town in ruins, flat ground without the hills, or streets without houses to build on. In the Java Edition a world can have five nights of zombie waves with a boss, disasters, or city life with moving cars, trains and people.

You can dig, too: the ground is solid down to the bedrock, with stone and ores and no caves. In flat towns it is often only 10 to 30 blocks deep. If you ask for flat ground, it is two blocks deep and has no ores.

## What it can't do

One world is a square of at most 1,000 meters a side, so a big city comes one quarter at a time. The outlines and heights of the houses are real, but their fronts are plain, because the map doesn't say what the walls look like. Rooms are empty unless you ask for furniture. A famous ruin or tower can be missing when the map has its name but not its walls, and high mountains can come out lower than they are. A place that nobody has mapped gives no world.

It doesn't invent towns, plan single houses or change a world you already have. Claude can't open the world in the game, so walk through it once before you share it.

The Java Edition has to be 1.21.6 or newer, the Bedrock Edition 1.21.120 or newer. A console can't open the file: import it on a phone, a tablet or a Windows PC, upload it to a Realm there, and open the Realm on the console. We have not tried the way through a Realm ourselves.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. One world takes one run, and a changed one takes another. A call that gives no world takes none. Plans are on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the name of the place, its coordinates and your choices for the world to api.pagespool.com. They are used for the one call and not kept. The finished world waits on the server for 60 minutes behind a download link and is deleted within ten minutes after that. Anyone who has the link can download it during that time. The map and the heights are read from public servers, which see the area and nothing about you. Usage records say which tool was called, when and how the call ended, for which edition the world was and roughly how large the file was, without the place.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Map sources

The streets and houses come from OpenStreetMap (© OpenStreetMap contributors) and other open sources. Every world has their texts in the file `sources.txt`. They have to go along when you pass the world on or publish it.

## Engine

The worlds are built with [Arnis](https://github.com/louis-e/arnis), an open-source program by Louis Erbkamm. Pagespool is an independent service that runs Arnis on its own servers. It is not part of the Arnis project, and the project neither runs nor endorses it.

## Trademarks

Arnis and Minecraft are trademarks of their owners. Pagespool is not affiliated with any of them.
