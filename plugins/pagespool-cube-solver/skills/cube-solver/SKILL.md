---
name: cube-solver
description: Use when someone has a mixed-up 3x3 puzzle cube, the toy with six colors that turns, and wants to get it solved, from photos of its sides, from the colors typed out, or from the turns that mixed it. Also for a cube that nobody gets solved because a corner is twisted or a piece was put back wrong, and for a solution sheet to print for a child, a class or a party, in large print if wanted. Finds a short way, with 20 turns or fewer for nearly every cube, and gives a sheet with every turn as a numbered picture with an arrow, words anyone understands and a box to tick, plus a check of the front after every five turns, in any language. Not for cubes of other sizes such as 2x2 or 4x4, for learning a method or speedcubing, or for writing a program that solves cubes.
---

# Cube solver

Turn a mixed 3x3 puzzle cube into a sheet that shows every turn until it is solved, with `solve_puzzle_cube`.

## Get the colors

You need all six sides, or the turns that mixed a solved cube. If neither is there, ask for them and say how:

1. Choose a front and keep it in front. Photograph or type the front, the right, the back and the left while you turn the whole cube around, always with the same side up.
2. For the top, tilt the cube so that the front is below it. For the bottom, tilt it so that the front is above it.
3. Each side is nine colors, row by row from the top left.

The middle sticker says which side it is, because it never moves. If the photos come in no order, sort them by their middle stickers.

## Before you call

- Write the six sides down as rows of three and compare them with the photos once more. Red against orange and white against yellow are the usual mistakes, mostly in warm light.
- Count the colors: each of the six comes nine times. If one is short, look for the sticker before you call.
- A cube with other colors is fine. Give its own colors, or the nearest ones that `faces` knows.
- For turns such as R U' F2, use `mixed_by` instead of `faces`. Don't work out the colors yourself.
- `paper` is letter for the United States and Canada, a4 elsewhere. If the person doesn't say where they are, go by their spelling and units.
- In a chat that isn't in English, fill in `color_names` for all six colors, all `labels`, and `language`. The labels for the sides and the directions stand on small cards, so translate each as a short phrase.
- Set `large_print` for small children and for people who see badly, without asking, when the request shows it. The sheet then has a page on how to begin, six large pictures a page and no turn letters, on about five pages for most cubes.
- Set `turn_letters` to false for a person who doesn't know letters such as R and U'. The cards then have words and arrows alone.

## When the colors are refused

`cannot_draw` means that no real cube looks like this, and it names the sticker or the side that was probably read wrongly. Look at that place in the photo again. If you still can't tell, ask the person about that one place. Don't change stickers until it fits: the sheet would then belong to another cube.

If all colors are right and the cube is still refused, it fell, was taken apart or had a sticker moved, and turning alone can't solve it. Say so, and that the person made no mistake in solving. The refusal says what is wrong:

- One corner is twisted. The refusal names the corner at the top, front and right, the way to twist it and the three stickers it has afterwards. Any one corner twisted that way will do, but the first picture shows this one, and so shows whether the repair is right. Call again with the same six sides and only these three stickers replaced.
- One edge is flipped, or two pieces have changed places. The refusal says which pieces to take out, how to put them back and which stickers change. Replace those and call again.
- Several faults at once: the refusal lists the repairs in their order. The person does them and then gives you all six sides again.

Write the repair as the first step in your answer, before the turns.

## Hand it over

Give the link to the PDF, which works for 60 minutes, and write:

1. How to hold the cube, from `hold`, and that it stays like this until the end.
2. That they compare the cube with the first picture before they start. If it looks different, they first check how they hold it. If it still differs, someone has turned it, and you need the six sides again.
3. That each picture shows the cube before its turn, and the arrow what to do next. Every turn has a box to tick, so that nobody loses the place.
4. How many turns it takes, and what the words on the cards mean. A card names the side to turn and says where its edge goes, as the person sees it while holding the cube: the front edge for left, right, top and bottom, the top edge for front and back. A half turn ends the same either way.
5. That the sheet shows the front after every five turns, which is `front_after` in `facts`. If the cube looks different there, the person stops and tells you the six sides as they are now, and you make a new sheet from there.

Write all turns from `turns_in_words` into your answer as a numbered list, which stays when the link is gone. Add the letters only for someone who asks for them or used them. `left_out` names words that were too long for a card. Point to the link, since the person may not see the picture you got.

## What it can't do

- Other sizes than 3x3, and other turning puzzles.
- Show the cube after a scramble, or after each move of one. If someone wants that, work it out and draw it yourself, and don't hand over this sheet beside it: its pictures show the cube before a turn, and two sheets with different rules confuse.
- Promise the shortest or quickest way. What it finds is a short one, and `how_short` in `facts` has the sentence for it. If someone asks for the shortest, hand over this one at once and say that a shorter one may exist. Don't write a program to search for it, which can take very long.
- Today's runs are used up: pass that on in one sentence and don't call again.
- The tool is missing: the person has to connect the connector on this plugin's page first.
