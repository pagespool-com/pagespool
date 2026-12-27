---
name: game-visual-effects-design
description: "Use when a game needs a shader, particles or a visual effect such as water, fire, smoke, glow, magic or an outline, in Godot, Unity or on the web, or when such an effect looks wrong."
---

Show it first: one plain WebGL page, the effect moving in a small game scene; below it, never beside, four to six sliders and a button copying the values. All in view at 1280x800 and 390x844.

Then the same for their engine, names and movement alike:

- Unity: say URP or Built-in; include the file of every function you call. Fire: Cone, not Circle.
- Godot Compatibility needs other depth: `#if CURRENT_RENDERER == RENDERER_COMPATIBILITY`, `vec3(uv, depth) * 2.0 - 1.0`.

With it, before any picture, write HOW-TO-USE.txt: where files go, what to click, values to set, not run in the engine.

Headless Chromium (`--enable-unsafe-swiftshader`) is slow: one full-size picture per size, others quarter-size. Over a minute: lighten the shader. Mend what looks flat.

Hand over everything together; end with those steps, short.

Broken effect: mend their code first. Pure code question: no page.
