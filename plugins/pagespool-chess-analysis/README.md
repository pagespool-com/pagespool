# Chess Analysis

Paste a finished chess game into the chat and find out where it turned, or put up to twelve positions into one PDF. The chess engine Stockfish checks every move, and Claude explains the mistakes and the stronger moves in plain words. You also get a page to print.

## What you can ask

- "Review this chess game. I had White against Dave and lost. Where did it go wrong? 1. e4 e5 2. Nf3 Nc6 3. Bc4 Nd4 4. Nxe5 Qg5 5. Nxf7 Qxg2 6. Rf1 Qxe4+ 7. Be2 Nf3#"
- "Tell me the best move for White in this position and why: 2r3k1/5ppp/p3p3/qp1bP3/3Q4/P6P/5PP1/2BR2K1 w - - 0 28"
- "Show me the checkmate in this chess puzzle, on a board that I can print. White is to move: 4kb1r/p2n1ppp/4q3/4p1B1/4P3/1Q6/PPP2PPP/2KR4 w k - 0 16"
- "Put these two positions into one PDF to print, with the solutions on a page of their own. White is to move in both: 6k1/5ppp/8/8/8/8/5PPP/3R2K1 w - - 0 1 and 4kb1r/p2n1ppp/4q3/4p1B1/4P3/1Q6/PPP2PPP/2KR4 w k - 0 16"

## What you get

- An explanation of up to three turning points: what was played, what it allowed and what was stronger
- A PDF page with a board for each of them, a chart of the chances and the list of moves, with a PNG of the same page
- For a single position, up to three strong moves, drawn as arrows on the board, and the answer to a move of your own
- The time spent on each marked move, if the PGN has clock times
- Everything on a single page, or a page without the pawn values for children, if you ask for it
- For several positions or puzzles, one PDF with the solutions beside the boards, on a page of their own or left out
- The page in the language of your chat, with that language's letters for the pieces

## What it can't do

It doesn't play against you or make up puzzles, and Claude won't use it for a game that is still running against another person. The accuracy figure comes from this review alone. It is no rating and differs from the figure on chess sites. When Claude reads a position from a photo, compare the board on the page with your photo.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. A game takes one run, and so does a PDF of up to twelve positions. A page with written explanations takes a second one, because Claude writes them from the first result. A game can have up to 150 moves a side, and a run gets 40 seconds. A call that fails uses none. Plans are on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the moves or the position, and the names and texts for the page, to api.pagespool.com. They stay in memory for the call and are gone when it ends. The finished files wait in memory for 60 minutes behind download links and are deleted then. Anyone who has a link can download the file during that time. Usage records say which tool was called, when and how the call ended. They don't contain the moves or names.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

Moves are checked by [Stockfish](https://stockfishchess.org/), a free chess engine. Pagespool is not affiliated with the Stockfish project.
