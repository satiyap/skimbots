# skimbots

AI crawlers that read your page before people do. Two small robots parachute onto the text, walk along
the tops of the letters, and skim words off the page with a red light from the palm. Words dissolve or
blur for a few seconds; pictures and charts get stood on and blurred. Grab a bot and throw it. After
half a minute each one announces it has learned everything, quotes Star Trek, and flies into a small
black hole in the margin.

## What it is for

Nothing. It does not scrape, index, track or phone home. Its only purpose is to troll the humans who
stumbled onto your site, by making them watch a robot eat the sentence they were halfway through.

One file, no dependencies, no build step.

## Use

Add one line to your page:

```html
<script src="https://cdn.jsdelivr.net/gh/satiyap/skimbots@v0.1.0/skimbots.js" defer></script>
```

Or copy `skimbots.js` next to your page and use `src="skimbots.js"`.

Demo: https://satiyap.github.io/skimbots/

It finds the main content by itself (`<main>`, else the only `<article>`, else `<body>`), takes its
colours from the page, leaves navigation, footers, sidebars, forms and code alone, and removes
everything it added once both bots have gone.

## Options

On the script tag:

| Attribute | Effect |
|---|---|
| `data-root="article"` | CSS selector for the content the bots should read |
| `data-stay="30"` | seconds each bot stays before it leaves |
| `data-accent="#e11d48"` | colour of the scanning light |

On any element in your page:

| Attribute | Effect |
|---|---|
| `data-cb-ledge` | bots may stand on its top edge (a chart bar, a card) |
| `data-cb-dissolve` | a scan may dissolve it like a word |
| `data-cb-skip` | bots leave it, and everything in it, alone |

In the URL: `#nobots` switches them off, `#debug` draws where they can walk, `#warp=120` changes how
long they stay.

## How it works

A fixed, click-through canvas sits over the page. The walkable surfaces are the real tops of the
letters: each line is redrawn off screen in its own font and scanned column by column for the first
inked pixel. Words are wrapped in spans only while a bot is reading them and unwrapped afterwards, so
layout, copy, find-in-page and screen readers see the page as it was. Motion is reduced when the
visitor asks for reduced motion.

## Status

Exercised in headless Chromium on a handful of pages. Not yet tried on real phones, desktop Safari, or
sites that re-render their text on the client.

## Licence

MIT. See [LICENSE](LICENSE).
