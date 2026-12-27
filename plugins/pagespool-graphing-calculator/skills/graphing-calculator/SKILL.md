---
name: graphing-calculator
description: Use when someone wants the graph of a formula, such as a line, a parabola, a sine curve, a circle, an inequality, a polar or parametric curve or a surface in 3D, for a task from physics, engineering or business such as the path of a ball, two offers compared or a break-even point. Calculates and marks zeros, high and low points, saddles, asymptotes and the points where graphs cross. Writes names in words at curves and points, shades the area between two curves, such as the profit, marks the axis in parts of pi, and adds a table of values, the steps or the answer in words under the graph, or a second page without the solutions. Gives PDF, PNG and SVG, also for printing in black and white, in any language. Not for charts of measured data or tables, for fitting a curve to data, or for calculations that need no picture.
---

# Graphing calculator

Draw formulas and their important points with `graph_formulas`, and a formula in x and y as a surface with `graph_surface`.

## The formula

- Send it as the person wrote it, one entry for each formula. x^2, sqrt(x), |x|, sin(x), pi and decimal commas are understood.
- Letters such as a, b or m need a number. Use the ones the person gave. If there are none, ask, or offer an example and call it an example.
- Leave the range out, unless the task has one: time starts at 0, a price isn't negative, sine is often wanted from 0 to 2π. A piece of a function takes its range behind the formula: `x^2 for x < 1`.
- `angle` is degrees only when the person calculates in degrees.
- A closed shape such as a ball is no single surface. Draw its upper half, and say so.

## A task from daily life

Work out the formula first and state it in your answer. Then make the sheet readable for someone who reads no formulas:

- `names` gives each formula a name in words, such as "What it costs me" and "What I take in".
- `x_title` and `y_title` say what the axes show, with the unit.
- `points` names single points, such as "You start making money here". Without `y` the point lies on the curve. The text stands alone; `coordinates` set to true prints the numbers after it. `mark_names` gives one text to all points of a kind.
- `shade` fills the area between two curves, such as the profit or the months in which one offer is cheaper.
- `text_below` prints what the reader needs in words right under the drawing: the answer in a sentence, or the steps to it. The page without solutions leaves it out. Up to about six short lines, and nothing that the picture already says. Leave it out when nobody needs it.
- `warning` is one sentence nobody may miss, in a red frame. Take it when the answer is that something is dangerous or doesn't work, such as a ball that doesn't clear the fence. Leave it out otherwise.
- `helper_lines` lists the formulas, by their number, that are only a wall, an edge or a level to see the graph against. They become thin gray lines without a name or marked points.
- These three belong to `graph_formulas`. A surface has no text below it, so put the words into your answer.

## Axis, scale and print

- `x_step` sets the marks on the axis, as a number or as a part of pi such as pi/4.
- `same_scale` is true when a circle has to look round or a slope has to be measured.
- `pupil_page` adds a second page with the same axes and curves, without the marked points and with an empty table of values. Take it when somebody wants to find the points on their own.
- `mark_on` limits the marked zeros, high and low points to some of the formulas, by their number.
- `look` is print for a black and white printer or copier. Each curve then has a line pattern of its own.

## Fill in the rest

- `mark`: leave it out for zeros, high and low points and crossings. An empty list marks nothing.
- `decimals` when the task asks for a certain precision. Left out, there are two.
- `values_at` for a table of values, with the places the person wants.
- `title` in a few words, or leave it out for a single formula.
- For a surface, leave out `turn` and `tilt`, so that the marked points are in sight. `heights` is land for hills and valleys, look for everything else.
- `paper` is letter for the United States and Canada, a4 elsewhere. If the person doesn't say where they are, go by their spelling and units.
- In a chat that isn't in English, fill in all `labels`, `language` and the `number_style` of that language.

## Check and explain

Look at the picture: is the interesting part in view? If not, set the range and call once more.

Give the positions of the marked points in your answer too. Take every coordinate from `facts`. They are rounded, so give an exact value such as 2 + √3 only if you worked it out yourself and it agrees with `facts`. If `facts` says that two curves don't cross in the shown range, say it with the range. If the lowest or highest place lies on the edge of the range, say so, because the curve or surface may go on beyond it.

If the person wants to know the way, explain how to get to the points in a few steps, since the graph shows the result and not the way. Then give the link to the PDF, which works for 60 minutes, or to the PNG or SVG for a document. Point to the link, since the person may not see the picture you got.

## What it can't do

- Solve or transform an equation step by step. You can do that in the chat; the graph helps to check it.
- Charts of measured data, or a curve fitted to them.
- Today's runs are used up: pass that on in one sentence and don't call again.
- The tools are missing: the person has to connect the connector on this plugin's page first.
