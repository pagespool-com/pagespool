# Cube Solver

Show Claude the six sides of your mixed-up 3x3 puzzle cube and get a sheet that leads you back, one turn at a time.

## What you can ask

- "Solve my 3x3 cube. White is the middle on top and green the middle in front. Top: yellow white green, green white red, blue green red. Front: white yellow blue, red green green, yellow orange orange. Right: white white yellow, orange red blue, yellow white white. Back: red green blue, white blue orange, red red green. Left: red red orange, blue orange yellow, orange yellow green. Bottom: orange yellow blue, blue yellow orange, white blue green."
- "Show me how to solve my cube step by step. I started from a solved cube and mixed it with R U R' U' F2 D L' B U2 R2."
- "Mix a 3x3 cube with ten random turns, tell me the turns so that I can mix ours the same way, and make a solution sheet that I can print for my kids."
- "Here are photos of all six sides of my cube. How do I solve it?"

## What you get

- A sheet to print, with every turn as a numbered picture with an arrow and a box to tick, usually a PDF of two pages
- All turns in words in the chat too
- Large print for small children and weak eyes, if you want it
- A check after every five turns, which shows how the front has to look by then
- How to hold the cube, and the turns in the usual letters if you know them
- The sheet in the language of your chat

## What it can't do

It solves cubes of the size 3x3 and no others, and it teaches no method. Nearly every cube takes 20 turns or fewer. That is a short way, and a shorter one may exist.

Claude reads the colors from your photos. Take them in daylight, because red and orange look alike in warm light. If the colors belong to no real cube, nothing is drawn and Claude asks about the sticker that was probably read wrongly. If a corner is twisted or a piece was put back wrong, Claude tells you how to repair it by hand first.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. A cube takes one run. Turns that mixed a cube can be given up to a length of 200. A call that fails uses none. Plans are on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the colors of your cube, or the turns that mixed it, and the title of the sheet to api.pagespool.com. They stay in memory for the call and are gone when it ends. The finished files wait in memory for 60 minutes behind download links and are deleted then. Anyone who has a link can download the file during that time. Usage records say which tool was called, when and how the call ended. They don't contain the colors or the title.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

The turns are worked out by Dikcube, a free program by Dik T. Winter that is kept in the [Sage project's packages](https://github.com/sagemath/sage-package). Pagespool is not affiliated with the Sage project.
