# Realistic 3D Graphics Design for Browser Games

Paste a three.js game that looks like a toy, or describe a new one, and Claude makes it look real one step at a time. For each step you see one picture with before and after.

## What you can ask

- "My three.js game looks like a toy. Can you make it look realistic? (paste the code)"
- "Make a snow rally in the browser with three.js, and make the snow look real."
- "The road in my browser game should look wet at night, with the lamps mirrored in it."

## What you get

- The game as one .html file, with three.js and all surfaces inside
- A picture with before and after for the steps that were compared
- What each step brought, and which one would bring most next
- How many triangles and drawing calls a picture takes, with an estimate for phones

Every version is saved. If you liked an earlier one better, say so, and Claude goes on from there, also in another chat.

## What it can't do

It works on games and scenes in HTML and JavaScript with three.js. It opens no project of Godot, Unity or Unreal Engine and takes no React code.

Pictures, sounds and 3D models can't be sent to the connector yet. Claude has 30 ready-made surfaces, such as asphalt, snow, bark, brick and evening skies, and builds shapes in code. It gets closer to a photo, and it is not the look of a big studio.

The connector's browser has no graphics card. It counts what has to be drawn and estimates from that whether a game runs smoothly, so try the finished file on your own device.

A driving game was made with this connector and changed with before and after in one picture. The finished file was then opened from the disk in Chromium without a network, in the width of a computer and of a phone, without an error. It has not been opened on a real phone.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. Each time Claude plays the page is one run, and so is a comparison of two versions. A page that fails before its first step uses none, and neither does a call that is refused. Claude often plays a page two to four times before it answers. A page has up to 30 text files and 2 MB. What Pro includes is on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the text files of the page, its title and the steps to play to api.pagespool.com. Pagespool plays the page in a browser without a network, whose copy is deleted when the call ends. It saves the text and the title in your account, with up to 10 versions, so that you can go on later: for 7 days after the page was last played, or, with Pro, for as long as you have the plan and 30 days after it ends. Ask Claude to delete a page and it is deleted at once. The finished .html file waits on the server for 60 minutes behind its download link and is deleted within ten minutes after that. Anyone who has the link can download the file during that time. Usage records say which tool was called, when and how the call ended, and roughly how large the page was. They don't contain its title, its text or its pictures.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

The pages are made with [three.js](https://threejs.org/) (MIT), whose license text is in the finished file, and played in [Chromium](https://www.chromium.org/). The surfaces come from [Poly Haven](https://polyhaven.com/) and [ambientCG](https://ambientcg.com/) (CC0) and, for the planets, from public pictures by NASA and others, which the finished file credits.

## Trademarks

Pagespool is an independent service and not affiliated with the three.js project. The other product names here are trademarks of their owners, and Pagespool is not affiliated with any of them.
