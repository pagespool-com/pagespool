# 3D HTML Game Design

Describe a 3D game, and Claude writes it with three.js, plays it in a real browser and gives you one .html file. It opens with a double click, and you can send it to friends or put it on your website.

## What you can ask

- "Make a 3D driving game as one HTML file, around a harbor, with keys and touch buttons."
- "A three.js game where I run through a maze and have to find three lamps."
- "Here is my three.js game (paste the code). Add a second level and a high score."

## What you get

- The game as one .html file, with three.js and all surfaces inside
- Pictures of the running game in the chat
- Keys for the computer and buttons for the phone
- The code in plain text, if you want to go on with it yourself

A big idea starts as one level that can be played to its end. Say what should come next, also in a new chat, and Claude adds it to the same game.

## What it can't do

The game is made with three.js and nothing else: no React and no physics library. Pictures, sounds and 3D models can't be sent to the connector yet. Shapes and sounds are made in code, and there are 30 ready-made surfaces, such as asphalt, brick and evening skies. It doesn't look like a game of a big studio.

You get a web page. Pagespool's plugins for Godot make Windows programs and Android apps, and flying games and worlds of blocks are made there too. Online play against others needs a server and is not part of it. A high score is kept in the browser that you play in.

The connector's browser has no graphics card. It estimates from the number of triangles whether a game runs smoothly, so try the file on your own device.

A driving game was made with this connector. It was driven with keys on a computer screen and with touch buttons on a phone screen. The finished file was then opened from the disk in Chromium without a network, in the width of a computer and of a phone, without an error. It has not been opened on a real phone.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. Each time Claude plays the page is one run, and so is a comparison of two versions. A page that fails before its first step uses none, and neither does a call that is refused. Claude often plays a page two to four times before it answers. A page has up to 30 text files and 2 MB. What Pro includes is on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the text files of the page, its title and the steps to play to api.pagespool.com. Pagespool plays the page in a browser without a network, whose copy is deleted when the call ends. It saves the text and the title in your account, with up to 10 versions, so that you can go on later: for 7 days after the page was last played, or, with Pro, for as long as you have the plan and 30 days after it ends. Ask Claude to delete a page and it is deleted at once. The finished .html file waits on the server for 60 minutes behind its download link and is deleted within ten minutes after that. Anyone who has the link can download the file during that time. Usage records say which tool was called, when and how the call ended, and roughly how large the page was. They don't contain its title, its text or its pictures.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

The pages are made with [three.js](https://threejs.org/) (MIT), whose license text is in the finished file, and played in [Chromium](https://www.chromium.org/). The surfaces come from [Poly Haven](https://polyhaven.com/) and [ambientCG](https://ambientcg.com/) (CC0) and, for the planets, from public pictures by NASA and others, which the finished file credits.

## Trademarks

Pagespool is an independent service and not affiliated with the three.js project. The other product names here are trademarks of their owners, and Pagespool is not affiliated with any of them.
