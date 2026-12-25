# Graphing Calculator

Type a formula and see its graph, with the zeros, the high and low points and the crossings marked.

## What you can ask

- "Graph y = x^2 - 4x + 3 and y = x - 1 and mark where they cross."
- "Graph the height of a ball, h(t) = 1.8 + 14t - 4.9t^2, with t in seconds and h in meters. Show me when it is highest and when it lands."
- "Draw the surface z = sin(sqrt(x^2 + y^2)) in 3D, with x and y from -10 to 10."
- "I need a worksheet for grade 11 with y = sin(x) and y = cos(x) from 0 to 2 pi, the axis marked in steps of pi/4. The second page should have no solutions on it."
- "A bike rental costs $12 plus $3 an hour in one shop and $6 an hour in the other. Show me from when the first one is cheaper."

## What you get

- A graph with up to eight formulas as PDF, PNG and SVG
- The coordinates of zeros, high and low points and crossings, calculated and marked, on a surface also the saddles
- Equations such as a circle, inequalities with their shaded side, polar and parametric curves, and surfaces in 3D
- Names in words at the curves and points, and a shaded area between two curves
- Axes with names and units, marks in parts of pi, and a table of values if you want one
- The answer or the steps in words under the graph, if you want them
- A second page without the solutions, for pupils

## What it can't do

It draws no tables of measured data and fits no curve to them. Letters without a value, such as a and b in ax + b, need a number first. The graph shows the result. For the way there, ask Claude to explain it in the chat.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account has two runs a day on this connector. A graph takes one run, and so does a surface. A call that fails uses none. Plans are on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the formulas and the texts on the sheet to api.pagespool.com. They stay in memory for the call and are gone when it ends. The finished files wait in memory for 60 minutes behind download links and are deleted then. Anyone who has a link can download the file during that time. Usage records say which tool was called, when and how the call ended. They don't contain the formulas or the texts.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

Graphs are drawn with [gnuplot](http://www.gnuplot.info/), a free plotting program. Pagespool is not affiliated with the gnuplot project.
