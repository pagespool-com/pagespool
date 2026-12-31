# WP Theme Design

Say what your website is for, and Claude designs a theme for WordPress, switches it on on a test site, looks at its pages on a computer and a phone, and gives you the ZIP to upload.

## What you can ask

- "Make a WordPress theme for my fish restaurant by the harbor, with today's dishes, opening hours and a phone number to book."
- "I need a calm WordPress theme for a magazine about old houses, with a large photo on each article."
- "Make a child theme of Twenty Twenty-Five in dark green and cream, with a serif for the headlines."

## What you get

- The theme as a ZIP for Appearance, Themes, Add New Theme, Upload Theme
- Pictures of its pages on a computer and a phone, so that you see it before it goes near your website
- A theme whose texts, colors and fonts you change in the Site Editor. Every block is checked, and one that the editor would call invalid is named, so that Claude can correct it
- Fonts with their license texts, and sample photos until you put in your own. Claude tells you which ones to replace

Go on in the chat: another color, a page for events, a wider menu. You can also paste the code of a theme that ends in a critical error.

## What it can't do

Nothing is put online, and your website isn't opened or changed. You upload the ZIP yourself. If you have a copy of your website, try the theme there first. The sample pages and the name on the test site are not in the ZIP: your website keeps its own name, pages and posts, and you add the pages that are missing in WordPress.

It makes themes and no plugins, and it makes no shop: WooCommerce is not on the test site.

You can't send pictures or a ZIP to the connector. Your logo and photos go into WordPress, and an old theme's code goes into the chat as text.

The Site Editor itself is not in the pictures. The test site runs WordPress 7.2 with PHP 8.4 and no other plugins. On your website, another version or a plugin can change how the theme looks.

## Something else?

- Another color, font or size on a website that is online: Website Customization & CSS Design
- A new version of one page from a link, as HTML: Website Redesign & Landing Page Design
- A page that moves while visitors scroll, without WordPress: Animated Website Design

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. Each theme that comes out on the test site is one run, and so is each new version of it. A theme with an error that keeps it from working uses none. Up to 80 text files with 1.5 MB together fit into one theme, and up to 12 sample pages onto its test site. Opening or deleting a saved theme uses no run. What Pro includes is on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends the theme's title, its files as text, the sample pages and the setup of the test site to api.pagespool.com. There the theme runs on a test site without a network, which is deleted when the call ends. A mail that the theme tries to send there is not sent. Pagespool saves the theme with its title and sample pages in your account, with up to 10 versions, so that you can go on later: for 7 days after you last used it, or, with Pro, for as long as you have the plan and 30 days after it ends. Ask Claude to delete a theme and it is deleted at once. There is room for 50 themes, and then a new one takes the place of the one you used longest ago. The ZIP waits on the server for 60 minutes behind its download link and is deleted within ten minutes after that. Anyone who has the link can download the file during that time. Usage records say which tool was called, when and how the call ended, and roughly how large the theme was. They don't contain its title, its files or its pictures.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

The test site runs [WordPress](https://wordpress.org/), and its pages are opened in [Chromium](https://www.chromium.org/). The sample photos come from the [WordPress Photo Directory](https://wordpress.org/photos/) (CC0 1.0), and the fonts are under the SIL Open Font License.

## Trademarks

WordPress is a trademark of the WordPress Foundation, and WooCommerce is a trademark of its owner. Pagespool is an independent service and not affiliated with or endorsed by WordPress or the WordPress Foundation.
