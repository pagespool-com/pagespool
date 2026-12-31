# Engine & Machine Simulation Design

Name a machine, and Claude builds it in 3D so that you can watch it run, slow it down, cut it open and take it apart. You get one .html file that opens with a double click, for a talk, a training or your own curiosity.

## What you can ask

- "Show me how a V8 engine works in 3D. I want to take it apart."
- "Make an interactive 3D cutaway of a centrifugal pump for our operator training."
- "How does a mechanical clock keep time? Build me one that I can slow down."

## What you get

- The machine as one .html file, with three.js and all surfaces inside
- Controls to run, stop, slow down, cut open and take apart
- The name of each part and what it does
- Pictures of it closed, open and apart, in the chat
- A check in numbers that rods keep their length and gears turn by their teeth

To change something, say so in the chat: larger labels, a dark background, the valves too. The page stays saved, so you can go on in another chat.

## What it can't do

It is a model for understanding. The measures are typical ones unless you give your own, and strength, heat, flow and wear are not calculated. Don't repair, build or operate a machine by it.

It can't open a CAD file, a photo or a manual of your machine. You describe it in words. The parts are for looking at: there is no STEP file and none for a 3D printer. The Pagespool connectors for FreeCAD and OpenSCAD make those.

A four-cylinder engine with crankshaft, camshaft and valves was made with this connector. The length of its rods was measured at the positions shown and stayed the same. The finished file was then opened from the disk in Chromium without a network, in the width of a computer and of a phone, without an error. It has not been opened on a real phone.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. Each time Claude plays the page is one run, and so is a comparison of two versions. A page that fails before its first step uses none, and neither does a call that is refused. Claude often plays a page two to four times before it answers. A page has up to 30 text files and 2 MB. What Pro includes is on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the text files of the page, its title and the steps to play to api.pagespool.com. Pagespool plays the page in a browser without a network, whose copy is deleted when the call ends. It saves the text and the title in your account, with up to 10 versions, so that you can go on later: for 7 days after the page was last played, or, with Pro, for as long as you have the plan and 30 days after it ends. Ask Claude to delete a page and it is deleted at once. The finished .html file waits on the server for 60 minutes behind its download link and is deleted within ten minutes after that. Anyone who has the link can download the file during that time. Usage records say which tool was called, when and how the call ended, and roughly how large the page was. They don't contain its title, its text or its pictures.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

The pages are made with [three.js](https://threejs.org/) (MIT), whose license text is in the finished file, and played in [Chromium](https://www.chromium.org/). The surfaces come from [Poly Haven](https://polyhaven.com/) and [ambientCG](https://ambientcg.com/) (CC0) and, for the planets, from public pictures by NASA and others, which the finished file credits.

## Trademarks

Pagespool is an independent service and not affiliated with the three.js project. The other product names here are trademarks of their owners, and Pagespool is not affiliated with any of them.
