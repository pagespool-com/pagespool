# Board Game Insert Design for 3D Printing

Name your board game or measure its box, and get the insert for your 3D printer: trays for tokens and cards that fill the box and still let the lid close. Claude plans the whole box first and then designs each tray.

## What you can ask

- "I want to print an insert for my board game with one expansion, everything sleeved, so it sets up faster. The box is 286 x 286 x 73 mm inside."
- "Make a card tray for 250 cards in 65 x 91 mm sleeves."
- "Make a dice tower that folds flat."

## What you get

- A picture of the whole box with every tray in its place
- An STL file for each tray, open side up, the way it prints
- A list of which tray holds what, where it lies and how to pack the box
- The sizes Claude assumed, marked where you have to measure
- The OpenSCAD code, with the sizes to change

When one size changes, such as that of your sleeves, Claude works out the whole box again and makes the trays that change.

## What it can't do

Claude looks up the size of the box and the list of the parts on the web. Such figures are sometimes wrong or missing. Measure the inside of your box, a sleeved card and the stack of boards and rules before you print.

The trays carry no logo and no picture of a game. Each tray fits on a bed of 220 x 220 mm.

One box was tried while this plugin was written: seven different trays for a game with an expansion and sleeved cards. All of them were made again when the cards turned out larger, and one got a lid. They were checked as files and pictures. None of them has been printed yet, so print the smallest tray first and try it. A dice tower has not been made yet.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. Each picture takes one run and so does each file, so a tray usually takes two and a whole box several; code with an error uses none. A run gets 40 seconds, and a model can be up to 25 MB. Plans are on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the OpenSCAD code of your part to api.pagespool.com. The code stays in memory for the call and is gone when it ends. The picture and the model file wait in memory for 60 minutes behind a download link and are deleted then. Anyone who has the link can download the file during that time. Usage records say which tool was called, when and how the call ended. They don't contain your code.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

Models are made by [OpenSCAD](https://openscad.org/), with the libraries BOSL2 and MCAD. Pagespool is not affiliated with or endorsed by the OpenSCAD project.
