---
name: electrical-wiring-diagram-design
description: "Use when someone wants electrical wiring drawn or shown as a diagram: a panel, breaker or disconnect, an outlet, a light switched from two or more places (3-way, two-way or changeover switches), a three-phase motor with contactor and overload relay, a pump, a control cabinet, a PLC input, a 24 V or 2-10 V sensor, a valve actuator, a thermostat, a solar or trailer wiring. In any language. Not for a battery with an LED, an Arduino or other electronics, a floor plan, circuit boards, or finding out why something at home fails."
---

# Electrical wiring diagram

Draw it at once with `draw_circuit_diagram`, never as SVG. Take usual values where some are missing.

- Panels, disconnects, motors, PLCs, sensors and actuators are `module` boxes with their real terminal names (L1, U1, BN), incoming pins left, outgoing right, at most four in a row.
- Breaker poles and contactor contacts are parts ON the wire (`switch`), named with their terminals (K1 1-2), never boxes.
- Neutral ends at `label:N`. If exactly two loads end there, or two start at the same `label:L`, use a `module` box with a pin for each: two equal labels are drawn as one wire without the name, so the loads would stand in a row. Protective earth is a wire like the others: call its pins PE (US: G), never GND, or join them by `label:PE`. GND and `ground` become a loose earth sign, for a DC minus only; then write on the sheet that it means 0 V.
- A wire that passes through boxes (neutral, earth) gets a pin IN and a pin OUT on each, so the boxes form one chain.
- Motor starter: breaker, overload relay and motor as boxes, the contactor's contacts on the wires between, fed from `label:L1` to `L3`. Control circuit apart from it: `supply` ("L 230 V"), fuse, overload 95-96 and stop (push_button_closed), `label:X1`, start beside the holding contact, `label:X2`, coil, `label:N`.
- Lights from two places: `two_way`, lamps in `parallel`. From three or more, or with every wire shown: each switch a `module` box, never the type changeover_switch (its wires can miss the pins).
- No name twice on a sheet.
- `text_below`: that country's wire colors and usual sizes, "to be confirmed".
- Mains voltage: `mains` true, no steps for the work. US: `letter`, `us`; elsewhere `a4`, `iec`.

Compare `facts` with your plan. Hand over the PDF link, a table of the connections, assumptions, and that it is an unchecked sketch and work on mains voltage is for an electrician. No tool: connect Pagespool for Schemdraw on this plugin's page.
