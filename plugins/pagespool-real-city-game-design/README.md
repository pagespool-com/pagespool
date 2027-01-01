# Real City Game Design

Name a real town, square or landmark, and Claude makes a 3D game that is set there. The streets, houses, rivers and parks come from the real map. You get the finished game as a file you can play and send to friends.

## What you can ask

- "Make a taxi game in the old town of Tallinn, from the town hall to the station."
- "I want to drive through my own town. It's Cefalù in Sicily, start at the cathedral."
- "Make a game where I deliver bread by bike around the Plaza de España in Seville, at night."

## What you get

- A web version in one .html file, a Windows program (.exe in a ZIP) or an Android app (.apk). If you don't say which, you get the web version, which opens in a browser with a double click.
- The Godot project as a ZIP. It opens in the Godot editor, so you can go on with it yourself.
- A picture of the map, so you see whether it is the right place, and pictures of the running game.

A game covers a square of 400 to 2,000 meters a side. Say what should come next, also in a new chat, and Claude adds it to the same game: other cars, a new mission, snow, the next quarter of the town.

## What it can't do

The ground is flat, so a town on a hill has no hills here. The outlines of the houses are real, but their fronts are plain. In many towns the map lacks the height of most houses, and those heights are guesses. Shops, firms and house numbers are not named. A famous tower looks like its outline until Claude gives it a shape of its own. A place that nobody has mapped gives no game.

Please name a public place, such as a square or a station, and not somebody's home address.

The engine here runs Godot 4 projects made of text. It takes no C#, no add-ons and no picture or sound files, so cars and people are built from simple shapes and sounds are made in code.

Games for the web and Android can't go online, so they have no online high scores and no online multiplayer. There are no iPhone apps.

The Windows program is not signed. Windows warns when it is started for the first time: choose "More info", then "Run anyway". The Android app is signed for testing and can't go on Google Play. A newer version installs over the old one and keeps the scores and progress saved in it, as long as Claude goes on with the same saved game.

One test game was made with this plugin's instructions: a taxi in the old town of Tallinn, with three fares between named places. It was opened in Chromium, with keys on a desktop size and by touch at the size of a phone. A test program then drove all three fares in the browser, from the town hall past Kaarli church and the Estonia theater to the Baltic Station. No Windows program or Android app of such a game has been started on a PC or a phone yet. A 3D game needs a graphics chip: on a computer without one it runs slowly.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. Getting the map of a place takes no run. A finished game takes one run, and so does a test of a script. A game that doesn't start takes none. Plans are on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the name of the place, its coordinates and the size of the square to api.pagespool.com. The map is read from public servers, which see the area and nothing about you. Pagespool keeps a copy of the map for up to 60 days, without your account, so that the same place need not be read twice.

It also sends the files of the game, its title and the test's key presses. Pagespool saves the project with its map and its title, so that you can go on with the game in another chat: for 7 days after its last run on the free plan, with Pro as long as you have the plan and 30 days longer. One earlier version of each game is saved with it. Ask Claude to delete a game and it is deleted. The finished game and a ZIP of its project wait on the server for 60 minutes behind download links and are deleted within ten minutes after that. Anyone who has a link can download the file during that time. A game for the browser is also saved with the project, so that you can play it on pagespool.com or download it again, and it is deleted together with the project. Usage records say which tool was called, when and how the call ended, how large the files were, which system the game was for, whether it was saved already and roughly how much of its text was sent, without the place, the title or a word of the project.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Map sources

Map data © OpenStreetMap contributors, Overture Maps Foundation. The map is available under the [Open Database License](https://www.openstreetmap.org/copyright). Every game shows this line. Claude's answer has the license texts of all sources of your place, which go along when you publish the game.

## Engine

The games are played and built with [Godot](https://godotengine.org), an open-source game engine.

## Trademarks

Godot and the other product names here are trademarks of their owners. Pagespool is not affiliated with or endorsed by the Godot Foundation, OpenStreetMap, the Overture Maps Foundation or any of them.
