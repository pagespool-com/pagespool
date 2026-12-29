# Crossword Puzzle Maker

Ask Claude for a crossword about a topic, a list of words or a person you want to surprise, and print it.

## What you can ask

- "Make a crossword about the solar system for my class of ten-year-olds, with a word bank and a line for the name."
- "Make a crossword for my grandmother Rose, who turns 80. She grew up on a farm in Vermont, was a nurse, dances tango, bakes apple pie, has a dog called Biscuit and six grandchildren: Anna, Leo, Mia, Jack, Nora and Theo."
- "Make a crossword to practice Spanish food words, with Spanish answers and English clues, 16 words."
- "My grandfather doesn't see well anymore. Make him a crossword about sailing in large print, twelve words."
- "Make a crossword about the forest for a treasure hunt. The solution word is LANTERN, because the next clue is hidden there."

## What you get

- A PDF with the puzzle, the clues across and down, and the answers on the last page
- A PNG of the puzzle alone
- A word bank and a line for name and date, if you want them
- A solution word, if you want one: numbered boxes give its letters, and the word itself is only on the answers page
- Large print with big boxes, for grandparents, weak eyes and small children
- Letter or A4 for a normal printer, Tabloid or A3 for a wall or a long list of words
- Words from any alphabet that is written letter by letter, and also Hebrew and Arabic from right to left

## What it can't do

It makes no word searches, and you fill the puzzle in on paper. Not every letter crosses another word as in a newspaper. If a word finds no place, Claude tells you which one.

Claude writes the clues, so read them once before you hand the puzzle out, above all those about a person.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. A puzzle takes one run, and so does a changed one. It holds 3 to 40 words. A call that fails uses none. Plans are on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the words, the clues and the title to api.pagespool.com. They stay in memory for the call and are gone when it ends. The finished files wait in memory for 60 minutes behind download links and are deleted then. Anyone who has a link can download the file during that time. Usage records say which tool was called, when and how the call ended. They don't contain the words, the clues or the title.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

The words are fitted together by [genxword](https://github.com/riverrun/genxword), a free program. Pagespool is not affiliated with the genxword project.
