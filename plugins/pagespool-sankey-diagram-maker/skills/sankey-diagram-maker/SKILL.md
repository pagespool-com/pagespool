---
name: sankey-diagram-maker
description: Use when someone wants to see where something comes from and where it goes, as a Sankey diagram or a flow chart of amounts, such as a household budget from income to spending, the income and expenses of a club or a company, a job search from applications to offers, energy, water, material, votes, donations or website visitors. Draws bands as wide as their amounts, with several steps in a row, units and shares, from numbers in the chat, a list or a table. Long lists and long names stay whole and readable on one page, upright or sideways, for a report, a slide or a projector. If the numbers don't add up, the difference is shown with its amount. Gives PDF, PNG and SVG, in any language. Not for flowcharts of a process without amounts, for bar, line or pie charts, or for flows that run in a circle.
---

# Sankey diagram maker

Show where amounts come from and where they go, with `make_sankey_diagram`.

## Turn the numbers into flows

Each flow has a start, an end and an amount. A name that is the end of one flow and the start of another becomes a step in between, such as Income between two salaries and the spending.

- Take every number as given. Never invent an amount, and never make up a rest so that it adds up.
- If the person says that the rest is something, such as savings, work it out with care and make it a flow of its own.
- If they gave a total and parts that don't reach it, draw the parts. The sheet draws the difference by itself, as a pale red band with a dashed edge and its amount. Never add it as a flow. That works by itself for a step in the middle. If the person gave a whole for a name at the start or the end, such as 108 households with flows of 98, put it into `totals`.
- Every flow goes from its source to its goal, in every language. Sheets in Arabic, Hebrew, Persian and Urdu run from right to left by themselves, so never turn a flow round for them.
- All amounts need the same unit and the same period. Convert a yearly bill in a monthly budget, and say so.
- Keep every name as the person wrote it, in full, and the same way in every flow. Long names go on several lines.
- Leave no entry out and lump none together, however long the list is. You can add a step in between if it makes sense, such as Home before Rent and Power, because the small amounts stay visible behind it.

Ask only if amounts are missing or if you can't tell what goes where.

## Fill in the rest

- `title` says what the diagram shows, in the person's language.
- `unit` such as $ or kWh, and the `number_style` of the person's language.
- `show_percent_of` for a budget or a job search: the name that counts as 100 percent, such as Income.
- `orientation` is landscape for a projector or a slide, and portrait when the person wants the page upright. Otherwise leave it out.
- `colors` only when the person asked for some.
- `band_amounts` stays out. True puts the amount on every band, false on none.
- `text_below` prints what the reader needs in words right under the drawing: the answer, or the point of the picture for a slide or a notice board. Up to about six short lines, and nothing that the picture already says. Leave it out when nobody needs it.
- `warning` is one sentence nobody may miss, in a red frame. Leave it out otherwise.
- `source` only if they named one.
- `paper` is letter for the United States and Canada, a4 elsewhere. If the person doesn't say where they are, go by their spelling and units.
- In a chat that isn't in English, fill in both `labels` with {amount} kept, and `language`. Translate them as they are: "unaccounted for" isn't the same as "left over", as long as the person hasn't said so.

## Check the result

Compare the amounts in `facts` with the numbers you were given. Then read `not_balanced`: it lists every step where more goes in than comes out, or the other way round. A difference that you caused is an error, so correct it and call once more. A difference in the person's own numbers stays.

## Hand it over

Give the link to the PDF, which works for 60 minutes, and the PNG or SVG for slides or a document. Say in one or two sentences what stands out, such as the largest share. Name each difference from `not_balanced` first, with its amount, and ask what it is. Say what you converted or grouped, and what is in `left_out`.

Point to the link, since the person may not see the picture you got.

## What it can't do

- Flows in a circle, such as A to B and back to A. Offer two diagrams, or the difference between the two directions.
- Other charts, or a diagram that moves.
- Today's runs are used up: pass that on in one sentence and don't call again.
- The tool is missing: the person has to connect the connector on this plugin's page first.
