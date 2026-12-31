# 3D Product Configurator Design

Describe your product, and Claude builds it in 3D on a page of its own. Visitors turn it, choose colors, materials and sizes, and see the price change. You get one .html file for your website.

## What you can ask

- "Make a 3D configurator for my wooden desks. Customers choose size, wood and legs and see the price."
- "Show our water bottle in 3D with six colors and a place for the customer's name."
- "A page for a leather bag that you can turn, with three leathers and two kinds of buckle."

## What you get

- The page as one .html file, with three.js and all surfaces inside
- Your choices with names and prices in one place in the code, easy to change
- Pictures of the product with different choices, on a computer and a phone screen
- How to put the page into a shop page

To change something, say so in the chat: another wood, a drawer that opens, a darker room. The page stays saved, so you can go on in another chat.

## What it can't do

Photos, logos and 3D files of your product can't be sent to the connector yet. Claude builds the product from your words and measures, so it resembles yours and is no exact copy. Check colors and materials against the real product before you sell with it.

It is one page and no shop. It has no cart and takes no orders or payments, but Claude can add a button that opens a link of yours. Prices in the first version are examples.

A configurator for a small table was made with this connector. All 18 combinations of its choices were set, and each showed the right price. It was turned with a finger on a phone screen without the page scrolling. It has not been opened on a real phone.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. Each time Claude plays the page is one run, and so is a comparison of two versions. A page that fails before its first step uses none, and neither does a call that is refused. Claude often plays a page two to four times before it answers. A page has up to 30 text files and 2 MB. What Pro includes is on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the text files of the page, its title and the steps to play to api.pagespool.com. Pagespool plays the page in a browser without a network, whose copy is deleted when the call ends. It saves the text and the title in your account, with up to 10 versions, so that you can go on later: for 7 days after the page was last played, or, with Pro, for as long as you have the plan and 30 days after it ends. Ask Claude to delete a page and it is deleted at once. The finished .html file waits on the server for 60 minutes behind its download link and is deleted within ten minutes after that. Anyone who has the link can download the file during that time. Usage records say which tool was called, when and how the call ended, and roughly how large the page was. They don't contain its title, its text or its pictures.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

The pages are made with [three.js](https://threejs.org/) (MIT), whose license text is in the finished file, and played in [Chromium](https://www.chromium.org/). The surfaces come from [Poly Haven](https://polyhaven.com/) and [ambientCG](https://ambientcg.com/) (CC0) and, for the planets, from public pictures by NASA and others, which the finished file credits.

## Trademarks

Pagespool is an independent service and not affiliated with the three.js project. The other product names here are trademarks of their owners, and Pagespool is not affiliated with any of them.
