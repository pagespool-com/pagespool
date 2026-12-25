---
name: color-palette-generator
description: Use when someone asks which colors go together or what color something should be, such as what goes with a green sofa or with navy blue at a wedding, what color to paint the walls, the front door, the shutters or the front of a house, colors for a party, an outfit, a logo, a shop, a flyer, a website or an app, or colors that can be told apart on a map, a plan or a label, also in a black-and-white print or with color blindness. Starts from one color, several hex codes, something the person owns or only a mood, finds up to eight colors, and shows them side by side and in use, on a house, in a living room or a bedroom, on a website, a brand sheet or an invitation, with names, hex codes and what each one is for. Leaves out colors the person doesn't want and checks whether text can be read. Gives a sheet as PDF, PNG and SVG, for a website also a CSS file. It doesn't look up the numbers of paint brands, RAL or Pantone, and doesn't recolor the person's own photo or page.
---

# Color palette generator

Find up to eight colors that fit together, say what each one is for, and show them in use, with `make_color_palette`.

## Choose the start

- If the person has a color, take it as the first entry in `colors`, exactly as given. A hex code stays as it is.
- If they name a color in words, such as sage or terracotta, or you see it in a photo, choose a hex code for it. Say in your answer that this one is your estimate.
- If they give only an idea or a mood, choose the main color yourself, because the tool needs one hex code. Pick one that suits the matter and isn't the first that comes to mind, and say that you picked it.
- An entry without `hex` is a color that the tool finds. You can also choose any of the others yourself when the wish calls for it.

Don't ask before you start, unless you can't tell what the palette is for.

## Say what each color is for

- As many colors as the person has uses for. Without a `count` the tool fills up to five. If the person gave all their colors, set `count` to that number, because the tool otherwise adds one of its own.
- `use` says in the person's own words what the color is for, such as Buttons and links, or Curtains and two cushions. The sheet goes to people who don't see this chat, so what goes where has to stand on it.
- `share` in percent suits a room, an outfit or a party. The shares add up to 100. For a website, leave them out unless the person asks.
- `on` says what has the color in the picture. In a room or on a house, give it to every color with a `use`, or the color isn't drawn. A room has walls, floor, sofa or bedspread, curtains, cushions, rug and wood, a house has walls, base, shutters, door, windows and roof. If sofa and walls both have their color already, enter both. If only the sofa is fixed, the walls stay neutral. For a suggestion, add an entry without `hex` and with `on` set to walls.
- `avoid` takes every color the person doesn't want, also when they say it in passing, such as "nothing pink". Write it as an English color word or a hex code.
- `name` for every color you give, in the person's language.

## Fill in the rest

- `setting` is what the colors are shown on: website, also for an app or a newsletter; brand for a logo, a shop or a club; wedding; living_room; bedroom; house for the front of a house. For another room, take the nearer of the two and say so. none shows the colors alone, for a map, an outfit, a party or a craft project.
- `mood` decides how the missing colors are chosen. Take it from the person's own words.
- `words` makes the example theirs. Fill it in for every website, brand and wedding, because without it the picture shows bars in place of text. Use the names, the line and the date they gave you. For a website, write a short headline, a button and three menu entries that fit what they told you, or neutral ones such as Welcome, Contact and About. For a wedding, `headline` is the couple and `name` the small line above. Invent no names, dates or places.
- `shades` is false for someone who wants few colors.
- `cmyk` is true when a print shop gets the sheet. The values are calculated from the hex codes, so advise a proof.
- `gray` is true when the sheet, the map or the flyer gets printed or copied in black and white. It shows which colors look alike there.
- `color_blindness` is false when the sheet is for others to see, such as a town hall, and a note about it would only confuse. You still get the pairs in `facts`.
- `paper` is letter for the United States and Canada, a4 elsewhere. If the person doesn't say where they are, go by their spelling and units.
- In a chat that isn't in English, fill in the `labels` that the setting needs, and `language`. With the setting none, that includes `look_alike`.

## Check the result

Look at the picture as the person would: do the colors suit the wish, and is none of the unwanted ones there? Then read `facts` and `left_out`:

- If text can't be read on its background, say where and what helps, such as a darker text color.
- `look_alike_to_everybody`, `look_alike_with_color_blindness` and `look_alike_in_black_and_white` name pairs that are hard to tell apart. Name the ones that matter for the job, and suggest a label, a pattern or a lighter tone beside the color.
- If the colors have to be told apart, on a map or in a black-and-white print, and one of these lists names a pair, make one of the two clearly lighter or darker and call once more. If a pair is left, say so.
- If a color doesn't suit the wish at all, set it yourself in `colors` and call once more. Don't call again for a matter of taste. Offer it instead.

## Hand it over

Give the colors with name, hex code and use in a short list, then the link to the PDF. For a website, add the link to the file that ends in `.css`. The links work for 60 minutes. For a room or a house, say that colors on a screen and on a wall differ, and that a sample on the wall shows it.

Point to the link, since the person may not see the picture you got.

## What it can't do

- Look up a RAL, Pantone, paint or thread number. A number that the person gives can stand in `name` or `use`, with a hex code that you say is your estimate. A paint shop can match a hex code.
- Show the person's own house, room, logo or page in the new colors.
- More than eight colors on one sheet.
- Today's runs are used up: pass that on in one sentence and don't call again.
- The tool is missing: the person has to connect the connector on this plugin's page first.
