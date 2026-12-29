# Sankey Diagram Maker

Give Claude the numbers and see where they come from and where they go, in bands as wide as the amounts.

## What you can ask

- "Make a Sankey diagram of our monthly budget. We earn $7,100 and spend 2,050 on rent, 400 on power and water, 1,180 on food, 610 on the car, 760 on the kids and 1,300 on taxes. The rest is savings."
- "Show my job search as a Sankey diagram. I sent 60 applications: 38 had no answer, 14 were turned down, and 8 led to an interview. The interviews ended in 2 offers and 6 rejections."
- "Make a Sankey diagram of the electricity in our home. 2,900 kWh a year come from the grid and 2,100 from our solar panels. The car takes 2,180, cooking 620, and everything else 2,200."

## What you get

- A Sankey diagram as PDF, PNG and SVG
- Several steps in a row, with the amount and its unit at each name
- The share of a total, such as your income
- Long lists and long names on one page, upright or sideways, also for a slide or a projector
- A few lines under the diagram for the point of the picture, if you want them
- The sheet in the language of your chat, with its way of writing numbers, from right to left in Arabic, Hebrew, Persian and Urdu

## What it can't do

It draws no flows in a circle and no other kinds of charts. Your numbers aren't evened out: if they don't add up, the difference is drawn as a dashed band with its amount, and Claude asks you about it.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. A diagram takes one run, and so does a changed one. It holds up to 80 flows between 50 names. A call that fails uses none. Plans are on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the names, the amounts and the title to api.pagespool.com. They stay in memory for the call and are gone when it ends. The finished files wait in memory for 60 minutes behind download links and are deleted then. Anyone who has a link can download the file during that time. Usage records say which tool was called, when and how the call ended. They don't contain the names, the amounts or the title.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

The layout is worked out with [D3](https://d3js.org/), a free library. Pagespool is not affiliated with the D3 project.
