# Graph Maker

Give Claude your numbers and see them as a graph: lines over time with your goal and notes, bars that compare amounts, or a total and what it is made of.

## What you can ask

- "Graph my half-marathon times. I ran 2:04 in 2022, 1:58 in 2023, none in 2024 and 1:51 in 2025."
- "Make a graph of our puppy's weight. June 6 5.6 lb, June 13 7.2, June 20 8.9, July 4 12.4, July 18 16 and August 1 19.9. Shade 24 to 36 lb as the normal range when he is grown, and note that he got new food on July 10."
- "Make sorted bars with percentages. We asked 200 members how they found our climbing gym: friends 74, internet search 46, social media 31, poster 22, passing by 9, don't remember 18."
- "Show what our library lends, year by year, as stacked bars with the total on top. 2023: novels 8,200, children's books 6,900, films 3,100. 2024: 8,450, 7,600 and 2,300. 2025: 8,300, 8,400 and 1,600."
- "Here is a table with the temperature in my greenhouse and the rain of each day. Show both in one graph."

## What you get

- A graph with up to twelve lines, with filled areas, or with bars side by side or stacked, as PDF, PNG and SVG
- Bars in your order or sorted by size, with percentages worked out, and the total on top of stacked bars
- Durations such as 32:10 or 1:58:30, drawn as they are
- Dates, times and numbers at their true distance, also when the readings are unevenly spaced
- Goals, normal ranges and notes at a date
- A second scale when the numbers have two units
- Large letters for a projector or for people who see badly
- The highest and lowest value of each line, the totals and the percentages, for Claude's answer

## What it can't do

It draws no pie charts, no formulas and no flows. Bars with percentages show the same as a pie. Lines have room for two units in one graph, and bars for one.

Your numbers are drawn as they are. A missing reading stays a gap, and nothing is estimated, smoothed or continued into the future. If a number can't be right, its place stays empty with a note, and Claude asks you about it.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. A graph takes one run, and so does a changed one. It holds up to 400 readings on each line. A call that fails uses none. Plans are on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the numbers, their dates and the texts on the sheet to api.pagespool.com. They stay in memory for the call and are gone when it ends. The finished files wait in memory for 60 minutes behind download links and are deleted then. Anyone who has a link can download the file during that time. Usage records say which tool was called, when and how the call ended. They don't contain the numbers, the dates or the texts.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

Graphs are drawn with [Chart.js](https://www.chartjs.org/), a free library. Pagespool is not affiliated with the Chart.js project.
