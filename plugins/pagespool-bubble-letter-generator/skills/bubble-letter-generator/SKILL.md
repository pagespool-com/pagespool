---
name: bubble-letter-generator
description: Use when someone wants a name, a list of names, a few words or the alphabet in bubble letters, balloon letters, puffy letters or graffiti letters, for a door sign, name tags, coat hooks, place cards, a sticker, a card, a poster, a birthday banner, a bulletin board, a classroom wall or a coloring page. Makes them round and colored, in graffiti style or as outlines to color in, together on one page, each name on a page of its own, or each letter apart to cut out in the size the person needs, on paper up to A3 or tabloid, with accents and in other alphabets. Many names at once can also share pages in one letter height, with lines to cut along. Gives a PDF to print and an SVG for a cutting machine such as a Cricut, and a picture of a single sign. Not for a logo, handwriting, words along a curve, a font file to install or a 3D file such as an STL.
---

# Bubble letter generator

Turn names, words or an alphabet into bubble letters to print, color in or cut out.

## Choose

- A door sign, a card, a sticker or a picture: `make_bubble_letters`, which puts the words of `text` together on one page.
- Several names, such as a class list, coat hooks, desks or place cards: `make_bubble_letters` with all of them in `signs`, each a sign of its own. The letters have one height on all signs, and dashed lines show where to cut.
- A page for each name, such as names to color in or a door sign for every child: `signs` with `layout` set to `one_per_page`. It is one PDF, and each name is as large as its page allows, so short names come out larger. It takes no `letter_height_cm`.
- A wall, a banner, a bulletin board or anything to cut out: `make_bubble_letters` with `layout` set to `cut_out`. Every letter stands on its own, over as many pages as needed.
- The alphabet, single letters or digits: `make_bubble_alphabet`, on one page, or with `letter_height_cm` over several pages to cut out. "Aa Bb Cc" makes pairs.

Ask only when the spelling is unclear or the words are missing. If the person gave no colors, choose them for the occasion and say so.

## Fill in the fields

- Spell the words exactly as the person wrote them, with accents and capitals.
- On a sign, put line breaks between words. About ten letters a line print large.
- `letter_height_cm` is the height of a capital letter. Leave it out for letters as large as the paper allows, which is 20 to 25 cm for letters to cut out on A4 or Letter paper. The most is 40 cm, on larger paper. Ask about the height only if the space is tight. One inch is 2.54 cm.
- `look` is glossy for color, graffiti for a leaning style with a dark shadow, and coloring for black outlines, also for letters printed on colored paper. Coloring takes no colors.
- Colors: if the person named colors, send exactly those as hex codes in `colors`. One code paints all letters alike. A `palette` is for a mood or a rainbow, and it mixes in neighboring shades: ocean also has green and violet letters.
- `shine` stays out. Signs have it, but not small ones to color in. Letters to cut out don't, because its loops would look like lines to cut. If the person wants plain outlines without the loops, set it to false.
- `background` stays out for stickers, shirts and cards, so that the PNG is see-through. tint suits a door sign. dark takes much ink, so only when asked.
- `outline` is the color of the line around the letters, or none. Leave it out unless the person wants a certain line. For a poster that is read from afar, take #000000 with `outline_width` set to thick.
- `sticker_edge` is true for a sticker. It adds a white edge with a dark line around it, and the cutting file follows that edge.
- `paper` is letter for the United States and Canada. For a poster take tabloid there and a3 elsewhere, if the person can print that size. The answer should say which paper it needs.
- Only ♥ and ★ can be drawn as symbols. Leave other emoji out and say so.

## Several names

- Send every name in one call, up to 30 names with 250 letters together, or 20 names in Arabic letters or Hindi. Names that differ only in an accent, such as Zoe and Zoë, are two names. Split a longer list. If the names share pages, give all calls the same `letter_height_cm`.
- For one color to a name, set `color_by` to sign and list `colors` in the order of the names.
- No name is drawn narrower than the others. If one is too long for the height, the call is refused, and the answer names it, its size and the height that fits all. Offer the person that height, or a line break in the long name where the answer names one. Don't choose for them without saying so.
- Count: `signs` in `facts` has to match the number of names on the list.

## Check and hand over

Look at the picture and spell the words back, letter by letter. In `facts` you find the number of pages and the height of a capital.

Give the file that suits the job: the PDF to print, the PNG of a single sign for a document or a photo, and the file that ends in `-cut.svg` for a cutting machine. The links work for 60 minutes. Tell the person to print at 100 percent when the size matters. Point to the link, since the person may not see the picture you got.

Pass these on when they are there:

- `openings_closed`: letters in which a small opening closed. Look at them in the picture, and say which ones they are and whether the word still reads. Don't replace the sheet with a Word file or another font.
- `in_several_parts`: letters such as ä or i come in pieces, and the dots are easy to lose when cutting.
- `drawn_narrower_to_fit`: letters that are slightly narrower than the others.
- `left_out`, in your own words.

## What it can't do

- One letter larger than a sheet of paper, or a poster put together from several sheets.
- Words along a curve, tilted, overlapping or mirrored, as for an iron-on print. Mirroring can often be switched on in the printer's settings.
- A width in centimeters. Only the height of the letters can be set.
- Pictures beside the letters or another kind of lettering.
- A shape around a name, such as a circle for a coat hook, or a 3D file such as an STL. The person can cut the shape by hand around the printed name.
- In Arabic and Hindi the letters of a word hang together, so a word has one color and is cut out as one piece.
- Today's runs are used up: pass that on in one sentence and don't call again.
- The tools are missing: the person has to connect the connector on this plugin's page first.
