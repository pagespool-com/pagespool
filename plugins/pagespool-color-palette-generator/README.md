# Color Palette Generator

Start from one color, or only from an idea, and see up to eight colors that go together on the thing you need them for.

## What you can ask

- "Make a color palette for the website of my pottery studio Kiln & Clay. Our logo is #2F6F73, and it should feel natural."
- "Make a color palette for our autumn wedding, starting from terracotta and sage green, on an invitation for Clara and Tom, October 9 in Vermont."
- "Find colors for our living room that go with a mustard yellow sofa. The wood is oak, and the walls should stay light."
- "What color should we paint the shutters and the front door? The house is cream, and the roof is dark gray."
- "I need six colors for the routes on our trail map that can still be told apart in a black-and-white copy."

## What you get

- A sheet with up to eight colors, their names and hex codes, as PDF, PNG and SVG
- What each color is for and how much of it to use, without the colors you don't want
- The colors in use on a website, a brand sheet, a wedding invitation, a living room, a bedroom or the front of a house
- For a website or a brand, lighter and darker shades, the contrast of the letters, and a view with three kinds of color blindness
- For a website, a CSS file with all colors
- The colors as a black-and-white print has them, with those that look alike there, if you ask for it
- For a print shop, CMYK values calculated from the hex codes

## What it can't do

It doesn't look up RAL, Pantone, paint or thread numbers. A paint shop can match a hex code, and a sample on the wall shows how the color looks there. If Claude takes a color from a photo or from a word such as sage, the hex code is an estimate. The house, the room and the website in the picture are examples and not your own.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. A palette takes one run, and so does a changed one. A call that fails uses none. Plans are on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the colors, and the names and texts for the example, to api.pagespool.com. They stay in memory for the call and are gone when it ends. The finished files wait in memory for 60 minutes behind download links and are deleted then. Anyone who has a link can download the file during that time. Usage records say which tool was called, when and how the call ended. They don't contain the colors, names or texts.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

The colors are worked out with [pastel](https://github.com/sharkdp/pastel), a free color tool by David Peter. The view with color blindness follows Machado, Oliveira and Fernandes (2009). RAL and Pantone are trademarks of their owners. Pagespool is not affiliated with any of them.
