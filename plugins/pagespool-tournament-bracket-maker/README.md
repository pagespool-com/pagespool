# Tournament Bracket Maker

Give Claude the names of your teams or players and get a sheet that shows who plays whom, to print or to send around. It works for a sports club, a pub league or a game night at the office.

## What you can ask

- "Make a tournament bracket for eight cornhole teams: Bag Daddies, Corn Stars, Hole Patrol, The Tossers, Sack Attack, Cornfused, Toss Bosses and Dirty Baggers. Quarterfinals on Saturday at 10:00, 10:30, 11:00 and 11:30, semifinals at 1:00 and 1:30, final at 3:00."
- "Make the plan for our company soccer day, with two groups of four, the first two of each group in the semifinals and a game for third place. Group A: Foxes, Hawks, Lions, Bears. Group B: Sharks, Eagles, Wolves, Tigers. There is one field, we start at 9:00, and each game takes 15 minutes."
- "Update our darts bracket with these results. The draw was Mia, Tom, Raj, Ella, Sam, Zoe, Leo, Ida, first against second and so on. Mia beat Tom 3-1, Ella beat Raj 3-2, Sam beat Zoe 3-0 and Ida beat Leo 3-2. In the first semifinal Ella beat Mia 3-1."

## What you get

- A bracket with numbered games and boxes for the scores, as a PDF
- A PNG and an SVG as well when everything fits on one page
- A group stage with the games and a table for each group, if you want one before the knockout
- Letter or A4 for a normal printer, Tabloid or A3 for a sheet on the wall
- Times, courts, byes, seeds and a game for third place, as you ask for them
- A new sheet when results come in, with the winners moved on

## What it can't do

It doesn't draw double elimination, Swiss rounds or a league that ends without a knockout. Pagespool keeps no bracket, so keep the chat, or paste the names and results again for an update.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. Each sheet takes one run, and so does each update. A knockout holds 2 to 64 names, a group stage up to 12 groups of 2 to 8. A call that fails uses none. Plans are on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the names, times and results to api.pagespool.com. They stay in memory for the call and are gone when it ends. The finished files wait in memory for 60 minutes behind download links and are deleted then. Anyone who has a link can download the file during that time. Usage records say which tool was called, when and how the call ended. They don't contain the names or results.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

Brackets are drawn with [Graphviz](https://graphviz.org/), free software for drawing graphs. Pagespool is not affiliated with the Graphviz project.
