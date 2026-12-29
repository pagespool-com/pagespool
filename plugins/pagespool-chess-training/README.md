# Chess Training

Paste one of your chess games, and Claude trains you on the moves you got wrong. The chess engine Stockfish checks every move.

## What you can ask

- "Be my chess coach. I had White in this game and lost, what should I practice? 1. e4 e5 2. Nf3 Nc6 3. Bc4 Nd4 4. Nxe5 Qg5 5. Nxf7 Qxg2 6. Rf1 Qxe4+ 7. Be2 Nf3#"
- "Make chess puzzles from my own mistakes."
- "Train me. I'm at about 1100 Elo and I keep losing pieces."

## What you get

- What the mistakes in your game have in common, and one habit against it
- Exercises from your own game, one at a time: the board before the mistake, a hint, and your turn
- An answer to every move you suggest, checked by the engine
- At the end a sheet with all positions and the solutions on a page of their own, as a PDF, and the full review of the game

No game at hand? Claude starts with a famous one until you bring your own.

## What it can't do

It doesn't play a game against you, and Claude won't use it for a game that is still running against another person. It makes up no puzzles: every position comes from a real game. It doesn't fetch games from chess sites, so paste the moves or the PGN. Pagespool doesn't keep your games, so paste them again in a new chat.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. A game takes one run, and so does a PDF of up to twelve positions. Checking a move of yours that the review doesn't cover takes one too. A game can have up to 150 moves a side, and a run gets 40 seconds. A call that fails uses none. Plans are on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the moves or the position, and the names and texts for the page, to api.pagespool.com. They stay in memory for the call and are gone when it ends. The finished files wait in memory for 60 minutes behind download links and are deleted then. Anyone who has a link can download the file during that time. Usage records say which tool was called, when and how the call ended. They don't contain the moves or names.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

Moves are checked by [Stockfish](https://stockfishchess.org/), a free chess engine. Pagespool is not affiliated with the Stockfish project.
