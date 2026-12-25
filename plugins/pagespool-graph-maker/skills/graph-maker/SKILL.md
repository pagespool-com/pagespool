---
name: graph-maker
description: Use when someone has numbers and wants to see them as a graph or a chart, such as a line graph of temperatures, running times, savings, sales, visitors, prices or the growth of a puppy, a bar chart that compares amounts, such as the answers to a survey, sales by month or this year beside last year, or stacked bars that show how a total is made up, year after year. Takes numbers from the chat, a list or a table. Draws dates that are not evenly spaced at their true distance, leaves missing readings as gaps, sorts bars by size, works out percentages and totals, and adds a goal line, a normal range, notes at a date, a second scale for a second unit, or large letters for a projector. Changes no number. Gives PDF, PNG and SVG, in any language. Not for the graph of a formula such as y = 2x + 1, for pie charts, or for flows from one thing to another.
---

# Graph maker

Draw numbers over time, compare amounts, or show the parts of a total, with `make_graph`.

## Which kind

- line for readings over time or along another scale. area fills the line down to 0.
- bars for amounts that are compared: answers in a survey, sales by month, two years side by side. Plain bars are one entry in `lines` with all their amounts. Two years side by side are two entries.
- stacked_bars for a total and its parts at each place, such as loans by kind of book, year after year. Each part is one entry in `lines`. stacked shows the same as areas, for many places in time, and needs a number at every place.
- If someone asks for a pie chart, say that this tool draws none, and make bars with `shares`, which show the same percentages.

## The numbers

- Copy every number as it was given. Never invent, estimate, round or continue one.
- A missing reading is null and never 0. The line then has a gap there. Say in your answer which readings are missing.
- A number that can't be right, such as 215 between 21.4 and 21.7 or a lake at 81.4 °C, goes in as null, so that a gap is there. Put a note at its place that says so with the number, and ask the person what it should be. A number that is only unusual is drawn, and you point it out.
- A duration goes in as the text it is, and never as a decimal such as 32.17. 32:10 or 1:12.4 is minutes and seconds, 2:04 is hours and minutes, and 1:58:30 has all three. Less than a minute is 0:59.8. If one time in a line has all three parts, write the others with three too, such as 2:04:00.
- A line holds either durations or plain numbers. A goal for a line of durations is a duration as well.
- Don't work out percentages or totals yourself, and don't type them into names or notes. `shares` adds the percentages. The totals of stacked bars are printed on top, and with more than 15 places only if `totals` is true.
- With `shares`, 100 percent is the sum of the bars. If people could tick several answers, set `whole` to the number of people, and say in `subtitle` how many were asked. If you can't tell whether they could, ask.
- Work out averages or changes only when the person asks for them, and say that a line is calculated.

## The dates

- All entries of `x` take one form: 2026-03-09 for a date, 2026-03 for a month, 14:30 for a time, 2026-03-09 14:30 for both.
- If the person gave no year, write --03-09 and add none of your own.
- Don't add days without a reading to fill the space. Dates stand at their true distance anyway.
- A line that was measured on other days than the rest gets its own `x`.
- Names such as Friends, Week 1 or January stand evenly.

## Fill in the rest

- `title` says what the graph shows. A name for each line, as the person says it.
- `goals` for a goal, a limit or a normal range, and `notes` for what happened when. A note with `line` puts a ring around one value of that line, such as a record or the latest one. Don't repeat the number in it. Take only what the person told you. If they ask for a normal range without its numbers, ask for them, or name the source you take them from.
- Two units: give each line its `unit`. If there are three, make two graphs. Bars have room for one unit.
- From about five lines on, put the one or two that matter in `highlight`. If you can't tell which, ask, or make several graphs.
- `sort` is largest_first for answers or places without an order of their own. Months, ages and grades keep theirs. To have an answer such as Don't know at the end, sort `x` yourself, leave `sort` out, and make that bar grey in `colors`.
- `horizontal` stays out. Long names and sorted bars lie down by themselves.
- `text_size` is large for older readers, a projector or a wall.
- `dashed` is true for numbers that are planned or expected.
- `paper` is letter for the United States and Canada, a4 elsewhere. If the person doesn't say where they are, go by their spelling and units.
- In a chat that isn't in English, set `language` and the `number_style` of that language. The names of the months follow from it.

## Check and hand over

Compare each line's highest and lowest value in `facts` with the numbers you were given, along time also its first and last, and for bars its `sum`. Compare `missing_at` with the gaps you know of. Take totals and percentages for your answer from `totals` and `shares`. If `not_printed` names numbers that found no room, put them in your answer when they matter. If something differs, correct it and call once more.

Then give the link to the PDF, which works for 60 minutes, and the PNG or SVG for a report or slides. Say in one or two sentences what the graph shows, with values from `facts`. If the scale doesn't start at 0, which `y_axis_starts_at` tells you, and small changes look large because of it, say so. Don't explain why the numbers changed unless the person told you. Point to the link, since the person may not see the picture you got.

## What it can't do

- Pie charts, formulas and flows.
- A trend line, a forecast or a smoothed curve.
- Today's runs are used up: pass that on in one sentence and don't call again.
- The tool is missing: the person has to connect the connector on this plugin's page first.
