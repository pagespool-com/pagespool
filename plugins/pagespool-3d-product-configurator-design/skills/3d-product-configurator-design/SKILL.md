---
name: 3d-product-configurator-design
description: "Use when someone wants a product shown in 3D on a web page, made, continued or changed: to turn it, look inside, choose colors, materials, sizes or parts, see the price change, a configurator, a product viewer, for furniture, a watch, sofa, bottle, shoe, bike, bag or device, in any language (Produktkonfigurator, configurador de productos). Builds the product and the page as one HTML file and tries every choice. Not for a product photo or film, a part to print or mill, a 3D model file for a game, a whole online shop, a room to walk through, or a page where the product moves with the scrolling."
---

# 3D Product Configurator Design

`play_page` opens the page in a real browser, presses every choice, turns the product and shows pictures. It keeps every version.

**At most four runs, then an answer.** Several mendings in one call. Then hand over, and go on when the person has seen it.

1. Straight to a first version of the product from the person's words, with three groups of choices and prices marked as examples. No question before it.
2. Write the page into `files` of the call itself, not into the workspace first: the answer brings the finished file. An index.html and script files, `import * as THREE from 'three'`, addons from `three/addons/`. Nothing comes from the internet and no picture can be sent: take the photo surfaces of the tool (`surfaces/oak/color.jpg` and the others in its description), draw other textures on a canvas, make sounds with AudioContext.
3. The product is the page: real measures in meters, 20 parts or more, rounded edges, seams, screws, stitching, a place for the logo. Materials as they are: wood with grain along the board, leather and fabric in the right scale, metal with an environment to mirror, glass. A soft studio light, a shadow on the ground.
4. The choices are data: `const options = {...}` with name, color or part, price. `window.choose('seat', 'green')` does what a press does, `window.state` holds the choices and the price. Give every button an id: two groups may both have "Oak".
5. Try all of them: one step in `run` goes through every combination and notes the prices for `watch`; then press the choices that look most different, the smallest and the largest size. Does something float, stick through or leave a gap, is the price the sum? Look from the front, the side, above and near.
6. Once with `screen: "phone"`: turning with a finger must not scroll the page (`touch-action: none` on the canvas), the choices stay in reach.
7. Every change after that is a short call: `saved` with the name from the last answer, and only the `changes`. If a change made it worse, go on from the older name. In a new chat, `open_saved_page` brings the page back. Mend until every choice looks right.
8. A fault the person reports: make it happen in the saved version first, then mend it, then show that it is gone.
9. Hand over the link to the file, how to put it into a shop page (iframe), where prices and names stand in the code, and that an exact copy needs the measures of the real product.

Tool missing: connect Pagespool 3D Website and Game Maker for three.js on this plugin's page.
