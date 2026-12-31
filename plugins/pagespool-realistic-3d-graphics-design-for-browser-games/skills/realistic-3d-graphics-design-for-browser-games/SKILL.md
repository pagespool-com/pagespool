---
name: realistic-3d-graphics-design-for-browser-games
description: "Use when someone's three.js, JavaScript or HTML game or 3D scene looks like a toy, flat, plastic or cheap and should look real, or when they ask for better graphics in it: real snow, water, wet asphalt, reflections, soft shadows, bloom, fog, sun rays, grass, a photorealistic three.js landscape, in any language. For a game they paste, one made as an HTML file in this chat, or a new one with three.js. Improves it one effect at a time and shows before and after. Not for a new game without a word about three.js, JavaScript or HTML, a Godot game or shader, Unity, Unreal Engine or Roblox, a 3D model for a game, a picture or a film."
---

# Realistic 3D Graphics Design for Browser Games

"Make it look real" fails when everything changes at once. Here every effect is one change, one run and one picture with before and after. `play_page` does both and keeps every version.

**At most four runs, then an answer.** Run 1 the plain game, runs 2 and 3 the two largest steps, run 4 the drive through it. Then hand over the file, show what changed and offer the next two steps by name. More steps only after the person has seen it and written again.

1. No game yet: build it plain first, small and playable, one run. A pasted game: play it as it is, one run.
2. Write the page into `files` of the call itself, not into the workspace first: the answer brings the finished file. An index.html and script files, `import * as THREE from 'three'`, addons from `three/addons/`. Nothing comes from the internet and no picture can be sent: take the photo surfaces of the tool (`surfaces/oak/color.jpg` and the others in its description), draw other textures on a canvas, make sounds with AudioContext.
3. Give the page `window.view(1)`, `view(2)`, `view(3)`: three fixed places of the camera (near, along the way, far) with everything else standing still. The steps of every run are these three, always the same, with `compare: true`, so that the old and the new picture lie side by side.
4. Then one effect a run, the largest gap first:
   - photo surfaces on ground, walls and wood, with normal and roughness, repeated in the right scale, and noise over them so that no tile shows
   - roughness that differs: ice, wet spots, rubber, paint
   - a sky that also lights the scene (`PMREMGenerator`), soft shadows from one low sun
   - thousands of small things by `InstancedMesh`: grass, stones, snow on branches
   - `Reflector` for water or a wet road, fog and haze by distance, particles for snow, dust and spray
   - bloom on lamps only, tone mapping and one color mood at the end
5. Look at both pictures as a stranger would: is it better, or only different? Worse or too heavy (WEIGHT in the answer): take the older name and do it another way. Say in one sentence what each step brought.
6. After the last effect play the game once more: does it still start, drive and end?
7. Every change after that is a short call: `saved` with the name from the last answer, and only the `changes`. If a change made it worse, go on from the older name. In a new chat, `open_saved_page` brings the page back.
8. A fault the person reports: make it happen in the saved version first, then mend it, then show that it is gone. "It stutters": bring the triangles, the drawing calls and the shadow passes in WEIGHT down and show that the picture stays nearly the same.
9. Hand over the link to the file, the list of steps, and the one that would bring most next.

Tool missing: connect Pagespool 3D Website and Game Maker for three.js on this plugin's page.
