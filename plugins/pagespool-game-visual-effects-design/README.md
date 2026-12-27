# Game Visual Effects Design

Describe an effect for your game, such as water, fire, a glow or a magic hit. Claude builds a small page where you watch it move and tune it with sliders, then writes the effect for Godot, Unity or the web.

## What you can ask

- "I'm making a brick breaker in Godot 4. Give the power-up bricks a soft halo that slowly pulsates, so that they look as if they glow."
- "Write a shader for Unity URP: a clear cube with a swirling magical glow in its center."
- "Make a campfire for my browser game in WebGL, with sliders for the wind, the height of the flames and the color."

## What you get

- A preview page for your browser that shows the effect moving. Below the picture are sliders and a button that copies their values. In the last five previews from our tests everything fit on a phone screen and in a window of 1280 x 800 pixels.
- The effect for your engine: a shader and, where it needs one, a script
- A short text file that says where each file goes and what to click
- An answer in the language of your chat

You can also paste an effect of your own that looks wrong and ask Claude to repair it. That was not part of our last tests.

## What it doesn't do

- Unreal Engine is not covered.
- Claude can't run Unity, so it writes the Unity code without trying it. We opened two Unity effects from our tests in Unity by hand, a glowing cube and a rainbow button, and both worked. They were made with an earlier wording of these instructions. A third, a lava shader, lacked an include line, so Unity would show an error. With the current instructions we made one more, a glowing gem. We checked it against the source code of Unity's URP and found nothing missing, but didn't open it in Unity. Paste any error into the chat, and Claude can correct the code.
- Sometimes the answer is only code in the chat, without a preview or files, as in one of our tests. If that happens, ask for the preview.
- Colors and brightness in the engine can differ from the preview, and so can the direction of a swirl in Unity. Rocks, sparks or light around the effect in the preview may be missing from the engine's files.
- Most test answers took one to four minutes. One took almost ten, and one was stopped after 15 minutes without a result.

The five Godot effects from our tests ran without errors in Godot 4.7.2, in the Forward+ and the Compatibility renderer. Four looked like their previews. The fifth, rust on metal, showed less rust than its preview at the same setting. An explosion for three.js ran in a browser. Other engines were not tried.

## Account and data

You need no Pagespool account and no connector. The plugin is a set of instructions for Claude and sends nothing to Pagespool. Your descriptions and files stay in your chat with Claude.

## Trademarks

Unity, Unreal Engine and Godot are trademarks of their owners. Pagespool is not affiliated with them.
