---
name: crossword-puzzle-maker
description: Use when someone wants a crossword puzzle to print, from a list of words, a topic, a vocabulary unit or facts about a person, such as a worksheet for a class, practice for a language, a birthday, wedding, retirement or baby shower game, a treasure hunt, or a puzzle for a newsletter. Writes the clues, fits the words into a grid and gives a PDF with the puzzle, the clues and the answers on the last page, with a word bank if wanted, or with numbered boxes that spell a hidden solution word. Also in large print with big boxes, for grandparents, weak eyes and small children, and on Tabloid or A3 for a wall or a long list of words. In any language, also Hebrew and Arabic. Not for solving a crossword or finding the answer to a clue, and not for word searches, sudoku or puzzles to fill in on the screen.
---

# Crossword puzzle maker

Write the words and clues for a crossword and have it laid out for printing, with `make_crossword`.

## What you need

A topic, a list of words or facts about a person. With a topic, start right away and choose the words yourself. If the puzzle is about a person and you know little more than the name, ask for facts first: work, hobbies, places, pets, family, running jokes. Never invent a fact about a person.

## Choose the words

- 12 to 20 words are a good size, in large print on Letter or A4 up to about 15. If the person gave a list, use all of it, and only it.
- Take words of different length that share common letters. Long ones hold the grid together.
- One idea for each answer. Two words are fine; spaces and hyphens get no box, and the clue shows the lengths.
- **Korean, and Japanese in kana:** one box holds a syllable, so few words cross, and a list chosen by topic alone leaves most of them out. Build the list as a chain:
  1. Start with two or three words of four or more syllables.
  2. Add only words that share a syllable with a word in the list, and use another syllable for each crossing. A shared syllable that already has a crossing holds no further word.
  3. Prefer words of three to five syllables. A word of two syllables ends a chain, because it has no free syllable left.
  4. Widen the topic for words that link: for food, also kitchen things, tastes, shops and places to eat.
  5. Send 25 to 35 words with their clues. The tool takes those that fit, and the rest doesn't appear on the sheet. Ten words in the grid make a good puzzle.
  6. Japanese answers are printed in the kana you send, so send hiragana for young children, and one script for all words. If `either_sign_counts` is in `facts`, a box holds か in one word and カ in the other. Say that both count.
- When the person's own list shares too few letters or syllables, add linking words that fit the topic, and say which.

## Write the clues

- Clues that the person gave go in word for word, even when one holds a part of its answer or another form of it, such as "sunny" for SUN. The tool refuses a clue only when its whole answer stands in it. Then ask, or change that one clue, and show the old and the new wording. If a clue looks wrong, say so and leave it as it is.
- For clues of your own: each has one answer that a solver of that age can find, and neither the answer nor a form of it stands in the clue. Check every fact.
- The tool refuses an answer that comes twice.
- Your clues are short, one line if possible, and in the same grammatical form as the answer.
- For language practice, the answers are in the language they learn and the clues in the one they know, unless they ask for something else.

## Fill in the rest

- `language` is the language of the answers. It decides whether accents stand in the boxes: Spanish, French, Italian, Portuguese, Galician, Catalan and Greek leave them out, German keeps ä, ö and ü. Write the answers with their accents all the same.
- `labels` are for a sheet in another language than English, all of them, in the language of the clues.
- `large_print` for old or weak eyes and for small children: boxes of 12 mm or more, and clues of 18 pt or more on pages of their own.
- `paper`: letter for the United States and Canada, a4 elsewhere. tabloid and a3 are twice as large, for a puzzle on a wall or for more than 25 words. For a person with weak eyes and only a normal printer, take `large_print` on letter or a4.
- `word_bank` for beginners and younger children, `name_line` for a class. Leave both out otherwise.
- `solution_word` for a treasure hunt, a lock or a prize: small numbers mark the boxes with its letters, and an empty row for it stands under the puzzle.
  - Each of its letters needs a box of its own, so a word with two E needs two boxes with E. Check that before you call. Rare letters such as J, Q, X and Z are missing most often.
  - If the tool refuses the word, it names the missing letters. Add an answer that has them. If the person wants only their own words in the puzzle, ask, or offer another solution word.
  - `labels.solution_word` is the text beside the row, such as Where to look next.
  - The word is printed on the answers page alone. Keep it out of the title, the subtitle, the label and the clues.
- `subtitle` is read by the one who solves the puzzle. It is no place for a note to the person who asked.

## Check and hand over

Read `not_placed` first. If a word is missing that the person gave you, or more than two are, change the list and call once more: put in a word that shares letters with the others, or a longer one. If a single word of your own is missing, leave it and say so. In Korean and Japanese, words of your own that are left out don't matter as long as ten or more are in the grid.

With a solution word, compare `marked_boxes` in `facts` with it, letter by letter. Where a word stands in the grid is in `positions`, so don't read it off the picture.

Then give the link to the PDF, which works for 60 minutes, and say how many words are in it and that the answers are on the last page, so that nobody hands them out by mistake. For a puzzle about a person, list the facts you used, so that they can be checked. Point to the link, since the person may not see the picture you got.

## What it can't do

- Word searches, or a puzzle to fill in on the screen.
- A shape or a grid of a certain size, and full grids like those in a newspaper, where every letter crosses.
- Today's runs are used up: pass that on in one sentence and don't call again.
- The tool is missing: the person has to connect the connector on this plugin's page first.
