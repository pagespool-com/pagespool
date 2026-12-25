---
name: tournament-bracket-maker
description: Use when someone organizes a tournament, cup, playoff or game night and wants the bracket, the knockout or elimination draw, or the plan of who plays whom, for 2 to 64 teams or players in any sport or game. Covers a plain knockout and a group stage with tables followed by a knockout, with seeds, byes, times, courts and a game for third place, empty to fill in by hand or with the results so far, and in any language. Prints as large as the sheet allows, on Letter or A4, or on Tabloid or A3 as a poster for the wall of a gym, a club or a pub. Also for updating a bracket with new results. Gives a PDF to print, usually with PNG and SVG. Not for double elimination, Swiss rounds, or a league that ends without a knockout.
---

# Tournament bracket maker

Turn a list of teams or players into a sheet that shows who plays whom, with `make_tournament_bracket`.

## Before you call

You need the names, or at least how many there are. Ask only if both are missing. Without names, use neutral ones in the person's language, such as Team 1 to Team 8, and say so. For a sheet to fill in by hand, plain numbers such as 1. to 16. leave the most room to write.

- **Knockout alone:** put the names in `teams`. If the draw is fixed, keep its order: the first name meets the second, the third the fourth. If the person ranked the names, list the strongest first and set `seeded` to true.
- **Groups first:** use `groups` with the names of each group, and `advance` for how many go on. If the person gave a list and no groups, make groups of equal size in the order of the list, and say so.
- **A random draw:** shuffle with a program, not in your head, and show the order in your answer.
- **A number that is not 2, 4, 8, 16, 32 or 64:** some names have a bye. If the order is drawn or given, set `seeded` to false. The list then stays as it is from top to bottom, and the byes are spread evenly. Without it the list is read as a ranking, and the first names get the byes. `free_rounds` in `facts` names who has one, so say it.

## Fill in the rest

- `schedule` takes a time or a court by the number of the game. Games are numbered round by round from top to bottom, the group games first. Byes have no number: 8 names play games 1 to 7. The final always has the last number, and the game for third place the one before it, so with that game the final of 8 names is number 8.
- When the person gives a start time, a length and a number of courts, work out every time yourself. Give nobody two games at once, and let a game start only after the games that decide who plays in it. Leave a break for a player who has two games in a row, if there is time.
- Group games are numbered round by round, group after group: with two groups of four, 1 and 2 are the first round of group A, 3 and 4 that of group B, 5 and 6 the second round of group A, and so on up to 12. Hand out the times in the order of the numbers and send them with the first call. No trial call is needed.
- `results` takes the knockout games, `group_results` those of the groups. Winners move on by themselves. The tool keeps nothing between calls, so an update needs all names, all results and all times again.
- In a chat that isn't in English, fill in `labels`, all of them, and `language`. Do the same in English when the group tables are for a sport without goals, and write Sets or Score there in place of Goals.
- `paper`: letter for the United States and Canada, a4 elsewhere. For a sheet that hangs on a wall, for old eyes, or from about 17 names on, take tabloid or a3, which are twice as large. With 32 names, only these leave enough room to write the winners in by hand. If the person has only a normal printer, say that a copy shop prints the large sheet, and offer the small one.
- `third_place` only when the person wants that game. A `subtitle` or `note` only with something the person said: no slogan, no date of your own.

## Check and hand over

Compare `list_of_games` with the request: every name once in the first round or in its group, each time at the right game. Look at the picture for the title and the free places. If a time stands at the wrong game, correct it and call once more. Don't call again for a matter of taste.

Then write one answer:

1. The link to the PDF, which works for 60 minutes, and the other formats in `files` if they help.
2. Who plays first and when, who has a bye, and what you assumed. Take games and times from `list_of_games`.
3. What is in `left_out`.
4. If `larger_print` or `too_small_to_read` is in `facts`, what is small on this sheet, and the larger paper that helps.

Point to the link, since the person may not see the picture you got.

## What it can't draw

- **Double elimination:** say so, and offer a knockout with a game for third place or groups before a knockout, which also give more than one game. If the person needs double elimination, make it without this tool.
- **A league without a knockout, or Swiss rounds:** make a table in the chat instead.
- **More than 64 names:** suggest a qualifying round, or groups with up to 32 going on.
- Today's runs are used up: pass that on in one sentence, don't call again, and give the list of games in the chat.
- The tool is missing: the person has to connect the connector on this plugin's page first.
