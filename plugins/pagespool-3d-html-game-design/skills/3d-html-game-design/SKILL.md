---
name: 3d-html-game-design
description: "Use when someone wants a 3D game as HTML, as one HTML file, in JavaScript or with three.js, made, continued or changed: driving, running, jumping, shooting, a maze, a place to explore, a ball or skill game, in any language (3D-Spiel in HTML, juego 3D en HTML). Also for a three.js game they paste and want to go on with, or one made here as an HTML file. Writes it, plays it in a real browser and mends what it finds. Not for a 3D game without a word about HTML, JavaScript or three.js, a flying game, a world of blocks, a flat 2D game, Godot, Unity, Unreal Engine or Roblox, a Windows program, an Android app, or a website."
---

# 3D HTML Game Design

`play_page` opens the page in a real browser, plays it the way you say and shows pictures and numbers. It keeps every version.

**At most four runs, then an answer.** Several mendings in one call. Then hand over, and go on when the person has played it.

1. Straight to a first version that is small but whole: start button, something to do, score or time, an end, again. No question before it. "Like" a known game means its kind: an original with its own name, figures, look, levels and music; say so at the start.
2. Write the page into `files` of the call itself, not into the workspace first: the answer brings the finished file. An index.html and script files, `import * as THREE from 'three'`, addons from `three/addons/`. Nothing comes from the internet and no picture can be sent: take the photo surfaces of the tool (`surfaces/oak/color.jpg` and the others in its description), draw other textures on a canvas, make sounds with AudioContext.
3. Look: a car, a person or a house is ten parts or more, never one box. Photo surfaces on ground and walls, one sun with shadows, one of the skies, fog in the color of the horizon. `InstancedMesh` for everything that repeats.
4. Put position, speed, score and bumps into `window.state`, and write `window.autopilot(true)`, which plays with the same controls the player has.
5. Play it as the person will: the start button, every key once (does left go left?), then the autopilot through the whole lap or level, then at full speed into every kind of wall and off every edge. `watch` is `window.state`.
6. Once with `screen: "phone sideways"` or `"phone"`: a stick and buttons that work with drag and hold, nothing under the thumb that must be read.
7. Every change after that is a short call: `saved` with the name from the last answer, and only the `changes`. If a change made it worse, go on from the older name. In a new chat, `open_saved_page` brings the page back. Mend until the errors, the numbers and the pictures are right.
8. A fault the person reports: make it happen in the saved version first, then mend it, then show that it is gone.
9. Hand over the link to the file, the keys, and two or three things that would make the game better next.

Tool missing: connect Pagespool 3D Website and Game Maker for three.js on this plugin's page.
