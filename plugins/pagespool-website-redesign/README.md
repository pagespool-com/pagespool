# Website Redesign & Landing Page Design

Give Claude the address of your website and get a new version of it as a finished page. Claude looks at your page in a real browser, tells you the three things that hurt most, and builds the new design with your own photos, prices and colors.

No website yet? Link a page you like and say what you do. Claude builds you a landing page in its style.

## What you can ask

- "Make a landing page for a neighborhood bike repair shop in the style of https://pagespool.com/ and give me the finished page."
- "My website looks dated. Redesign the homepage and keep my photos, prices and colors. I'll paste the address."
- "What puts visitors off on the homepage of my online shop? Build me a better one, with a section file for Shopify. I'll paste the address."

The first one works without a website of your own. The page has to be public: a page behind a login shows its login screen.

## What you get

- The new page as one HTML file, for computers and phones, with links to your real pages
- For a Shopify shop, a section file (.liquid) of the same page and the steps to try it in a copy of your theme
- The three things that hurt most on the page you have now, and what the new one does about each
- A short list of what to check, such as a gap Claude left or a line it reworded

## What to know

- Nothing on your live site changes. You get files to try out.
- Your photos load from your own website. In Claude's viewer they can stay empty; open the file in a normal browser to see them.
- Prices and products in the files are the ones Claude read that day. They don't update when you change them in your shop.
- The new page doesn't show what is sold out. Check that every product on it can still be bought.
- The Shopify file hasn't been in your shop before you add it. Try it in a copy of your theme, never in the live one.
- Claude sees the top of your page as a picture and reads the rest as text. Reviews and other parts that load late can be missing, so compare the new page with your old one.
- Some websites refuse automated visitors. Attach a screenshot then, and Claude works from that.
- A page in the style of another one takes over its mood. It leaves out that page's logo, texts and photos.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day, and one picture is one run. A redesign takes one, or two when Claude also looks at a second page, such as a product page. A call that fails uses none. A page gets 45 seconds to load. Plans are on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the page's address and the window size to api.pagespool.com, where a browser opens the page. The picture waits in memory for 60 minutes behind a download link and is deleted then. Anyone who has the link can open the picture during that time. Usage records say which tool was called, when and how the call ended, with the picture's format and a range of its size. They don't contain the address or the picture. Claude reads the text of the page with its own web fetch.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

Screenshots are taken with Chromium, run by [Gotenberg](https://gotenberg.dev/). Shopify is a trademark of Shopify Inc. Pagespool is not affiliated with Gotenberg, Shopify or Anthropic.
