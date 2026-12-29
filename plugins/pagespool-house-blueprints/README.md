# House Blueprints for Minecraft

Tell Claude what you want to build in Minecraft and get a plan that you can follow block by block.

NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.

## What you can ask

- "Make a blueprint for a small cottage with a chimney and a flower bed that I can build in Minecraft."
- "Plan a castle for Minecraft with four round towers, a gate and a courtyard, and give me the schematic for Litematica and the list of blocks."
- "Design a lighthouse on a small island for my Minecraft world, with a way up on the inside, so that I can build it layer by layer."
- "We are four groups in a coding club and want to build a tower in Minecraft, one floor for each group. Plan it and give every group its own sheet."

## What you get

- A PDF with the building from the front and from behind, a page with its four sides, the list of blocks, and a numbered plan of every layer
- Names for the floors and rooms, and a sheet with its own block list for each floor, if several people build
- A .litematic file for the Litematica mod or a .schem file for WorldEdit, both for the Java edition
- A PNG picture of the building
- The plan in the language of your chat, with the names that the game uses there and the English ones small below them

## What it can't do

It plans no redstone, no mobs and no signs with text. The pictures show the building from the outside. The inside is in the plans of the layers, and in the picture of each floor when every floor has its own sheet. On other editions than Java you build by hand from the layers, and some blocks can have another name there.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. A plan takes one run, and a changed plan takes another one. A building can have up to 60,000 blocks and 128 blocks in one direction. A call that fails uses none. Plans are on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the parts of the building and the title of the plan to api.pagespool.com. They stay in memory for the call and are gone when it ends. The finished files wait in memory for 60 minutes behind download links and are deleted then. Anyone who has a link can download the file during that time. Usage records say which tool was called, when and how the call ended. They don't contain the parts or the title.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

Schematics are written with [Litemapy](https://github.com/SmylerMC/litemapy), a free program. The names of the blocks come from [minecraft-data](https://github.com/PrismarineJS/minecraft-data). Pagespool is not affiliated with either project.
