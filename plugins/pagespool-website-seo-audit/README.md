# Website SEO Audit

Give Claude the address of your website and find out what keeps its pages from showing up well on Google. The check reads the site page by page, as a search robot does. Claude then tells you the one thing to fix first and writes new titles and descriptions for your most important pages, ready to paste in.

## What you can ask

- "Do an SEO audit of https://pagespool.com and tell me what to fix first."
- "Why does my website not show up on Google? Check it and tell me what is in the way."
- "Write better titles and descriptions for the pages of my website that need them most."

The first one works as it is. For the other two, Claude asks for your address, or you add it to the question.

## What you get

- The one thing to fix first, in plain words
- The other findings in order, each with the number of pages, some of their addresses and the repair
- New titles and descriptions for the pages that matter most, made from what those pages say
- What is fine already, and how many pages were read of how many known addresses
- If you ask why Google doesn't show your site: what the check rules out, and where to look for the rest
- A report on one page, as PDF and PNG, in English

The check finds pages closed to Google, missing, repeated and long titles and descriptions, missing main headings, links to pages that don't exist and links that lead through an old address.

## What it can't do

- It doesn't know your place in Google, search volumes, your visitor numbers or the links from other websites, and nobody can promise you a better place. Google Search Console shows you your own numbers free of charge.
- It runs no JavaScript. If a script writes your titles or texts, they are missing from the result.
- It doesn't reach pages behind a login, and it stays away from pages that your robots.txt closes to it.
- It changes nothing on your website. You paste the texts in yourself.
- Links to other websites are not tested. The Broken Link Checker plugin does that.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day, and each check is one run. A failed check uses none.

A check reads for up to 38 seconds at no more than 3 requests a second, which comes to about 100 pages, and fewer on a slow website. If your site has more, the answer says so, and you can have one section checked by giving its address, such as `https://example.com/blog/`. One check of a website runs at a time. Plans are on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the address of your website to api.pagespool.com, which opens the pages as a visitor without an account would. In your server's log the robot is called `Pagespool-SiteCheck`. The address and the pages are deleted when the check ends. The report waits in memory for 60 minutes behind its download links and is deleted then. Anyone who has a link can download the file during that time. Usage records say which tool was called, when and how the call ended. They don't contain the address. To write new texts, Claude also opens some of your pages with its own web fetch. If you ask why your site isn't on Google, it also searches the web for your site's name and for what you offer.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

The pages are read with [SiteOne Crawler](https://github.com/janreges/siteone-crawler) by Ján Regeš. SiteOne Crawler and Google are trademarks of their owners. Pagespool is not affiliated with either.
