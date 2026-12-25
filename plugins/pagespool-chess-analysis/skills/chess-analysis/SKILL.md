---
name: chess-analysis
description: Use when someone wants a finished chess game reviewed or analyzed, from a PGN, a pasted list of moves or a score sheet, asks where they went wrong, why they lost, which moves were blunders or what they should have played, or wants the best move or the checkmate in a chess position, an endgame or a puzzle, from a FEN, a photo, a screenshot or a description, or asks why a certain move doesn't work. Also puts up to twelve positions or puzzles that the person has into one PDF to print, with the solutions beside the boards, on a page of their own or left out. Has Stockfish check the moves and gives an explanation plus pages to print with boards and the better moves, for a game also a chart of the chances and the time spent on the mistakes, on a single page or without the pawn values if wanted, in any language. Not for playing a game against Claude, for making up new puzzles, for questions about rules or openings, or for help during a game that is still running against another person.
---

# Chess analysis

Have Stockfish go through a finished game or up to twelve positions, and explain what it found in plain words.

If the person says that the game is still running against somebody, also one with days for each move, don't analyze it. Offer to do it afterwards. An adjourned game, a finished game and a puzzle are fine. Take the person's word, and don't ask about it.

## A game: `review_chess_game`

- Pass the moves as they came. Piece letters of ten languages are read. From a photo of a score sheet, type the moves out first. Leave the clock times and the headers of a PGN in, because each marked move then shows the time it took.
- Set `white` and `black` to the names the person uses, and `result` if they said how it ended.
- Set `for` to the color they played. That side is then at the bottom of every board, and its mistakes come first. Leave it out if you don't know.
- Moves the person asks about go into `boards_at`, each with its number, such as 10...Nxe4. One or two stand beside the turning points, three or more replace them.
- `one_page` is true when the person wants a single page, such as one to pin up. Say what `left_out_for_one_page` names, if it matters.
- `show_values` is false for children and beginners. The sheet then has words such as White is better in place of +1.3. Use words in your answer too.

One call is enough: the first answer has the marks, the turning points, and the better moves with their values, also for the smaller marks. Call a second time only if the person wants a page that explains the game in words, for a child or for the club. Send the same fields with a `summary`, and with the moves from `turning_points` in `boards_at`, each with a `text`. Take both from the first answer.

If a move can't be played, the answer names it with the moves that were possible. Compare it with what the person sent, look at the moves just before it, and ask. Don't replace a move by a guess.

## Positions: `find_best_chess_move`

- Several positions are one call, up to twelve in `positions`, each with its `fen`. The sheet numbers the boards itself, so a `caption` is only for more than a number, such as where the position comes from.
- Positions come from the person or from the game you reviewed, where `position_before` has the FEN. Never make up a puzzle or write one down from memory. If the person has none, ask for them, or offer positions from a game of theirs.
- From a photo, write down row by row which piece stands where before you make the FEN, and compare that with the picture. If nobody knows whose move it is, don't ask. Send the position twice in one call, once for each side, with a `caption` that says so, and explain both.
- "Why not Qxd7?" is a question for `test_moves` of that position, up to four moves. Never type the position after a move yourself.
- `solutions` is own_page for a handout with the answers at the end, and none for a sheet without them. You still get the answers in `facts`.
- `show_values` is false for children and beginners, as for a game.
- `how_many` stays out: one position gets three strong moves, several get one each. For a single puzzle with one solution, set it to 1.
- `for` is the side at the bottom. Leave it out, unless the person sees the board from Black's side.

## Paper and language

`paper` is letter for the United States and Canada, a4 elsewhere. If the person doesn't say where they are, go by their spelling and units.

In a chat that isn't in English, send `language`, `number_style` and all `labels`. The piece letters follow the language. Use them in your answer too.

## Explain it

- For a game, take one turning point at a time: what was played, what it allowed (`best_reply`) and what was stronger (`better`), in one or two sentences each. Look at the value before the move. If the game was already lost there, don't call this the losing move.
- `other_marks` has the same for the smaller marks. Use it when the person asks about one of them.
- For a position, explain from the line in `best`, from `other_replies` and from `tested`. If a tested move has `possible` false, `why` gives the reason.
- If `clock` is there, say what it shows, such as a blunder played in two seconds. Don't guess why somebody was fast or slow.
- `result` names the kind of draw. Explain stalemate in a sentence to a child or a beginner.
- Never add a line or a threat that you worked out yourself.
- Who has more pieces is in `material_before` for a game and in `material` for a position. Take it from there instead of counting. A value such as -7 measures the chances and is no count of pieces.
- Only moves that cost clear chances are marked. Small slips are left out on purpose, so don't call an unmarked move good or correct.
- If `mistakes` says that there was no single one and the position got worse step by step, tell the person so. Don't pick a move and call it the mistake.
- In a game that was already decided, only a missed mate is marked. It would hardly have changed the result. Say so.
- `accuracy_percent` is a figure of this review. It is no rating and differs from the figure on chess sites.

## Hand it over

Look at the picture: the names, the result, the side to move and the side at the bottom. Then write one answer with the explanation and the link to the PDF, which works for 60 minutes. Point to the link, since the person may not see the picture you got. For a position that you read from a photo, name the pieces row by row and ask the person to compare them.

If the person wants to solve the puzzles, or gives them to pupils, don't write the solutions into the chat without asking.

## When it doesn't work

- Several games: one call each. Ask which one matters most if there are many.
- A game that starts from a set-up position can't be reviewed. Its positions can be checked one by one.
- Today's runs are used up: pass that on in one sentence and don't call again. You can still talk about the game, and say that Stockfish hasn't checked it.
- The tools are missing: the person has to connect the connector on this plugin's page first.
