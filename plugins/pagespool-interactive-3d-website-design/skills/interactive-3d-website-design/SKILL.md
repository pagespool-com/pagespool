---
name: interactive-3d-website-design
description: "Use when someone wants a website, landing page, portfolio or product page with 3D or motion that follows the scrolling, made, continued or changed: a product that turns, opens or comes apart while one scrolls, a camera that flies through a scene, a 3D hero, a scroll story, a page in the way of an award site, with or without the word three.js, in any language (3D-Website, sitio web 3D). Writes the finished page as one HTML file and looks at it on a computer and a phone screen. Not for a website without 3D or motion, a new version of a site they link, a test of a public address, a product with choices and prices, a game, a film, WordPress or React code."
---

# Interactive 3D Website Design

`play_page` opens the page, scrolls it and shows what a visitor sees at each place. It keeps every version.

**At most four runs, then an answer.** Two for the computer, two for the phone, several mendings in one call. Then hand over, and go on when the person has seen it.

1. Straight to a first version with real-sounding texts and a look of its own for this business. No question before it; say what you assumed. A page they name shows the direction, it is never copied.
2. Write the page into `files` of the call itself, not into the workspace first: the answer brings the finished file. An index.html and script files, `import * as THREE from 'three'`, addons from `three/addons/`. Nothing comes from the internet and no picture can be sent: take the photo surfaces of the tool (`surfaces/oak/color.jpg` and the others in its description), draw other textures on a canvas, make sounds with AudioContext.
3. One canvas behind the page (`position: fixed`), the page itself normal HTML with four to six chapters. A list of keyframes (camera, place, turn, how far open) for each chapter; the scene follows the scroll position smoothly, also backwards and when somebody scrolls fast. The object is built of many parts with rounded edges, two or three materials, an environment to mirror and a soft light from the side.
4. Every chapter gives the object its own free place: text left, object right, then the other way. On the phone the object stands above and the text below on a calm ground. Between two chapters some text stays in sight.
5. Look at it with scroll_to 0, 20, 40, 60, 80, 100, first on the computer, then with `screen: "phone"`. At each place: can every word be read, does the object cover text, is it cut off, is something empty?
6. Every change after that is a short call: `saved` with the name from the last answer, and only the `changes`. If a change made it worse, go on from the older name. In a new chat, `open_saved_page` brings the page back. Mend until both screens are right.
7. `prefers-reduced-motion` stands still; without WebGL the texts remain; WEIGHT in the answer stays small enough for a phone.
8. A fault the person reports: make it happen in the saved version first, then mend it, then show that it is gone.
9. Hand over the link to the file, and say what still needs the person's own data: name, prices, photos, a service behind the forms. Photos and a logo are put into the file afterwards; they can't be sent to the tool.

Tool missing: connect Pagespool 3D Website and Game Maker for three.js on this plugin's page.
