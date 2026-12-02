# skimbots

**Live demo: https://satiyap.github.io/skimbots/**

Two small robots parachute onto your page and start reading it before your visitors can. They walk
along the tops of the letters and scan the text with a red light. Scanned words dissolve or go blurry
for a few seconds, then come back. They'll stand on your pictures and charts as well. You can pick a
bot up and throw it. After about half a minute each one decides it has learned enough, says a Star
Trek line and flies into a small black hole in the margin.

## What it is for

Nothing useful. It doesn't collect anything and it doesn't send anything anywhere. I made it to wind
up whoever wanders onto your site, by having a small robot eat the sentence they were in the middle of.

One file, no dependencies, no build step.

## Use

Add one line to your page:

```html
<script src="https://cdn.jsdelivr.net/gh/satiyap/skimbots@v0.2.0/skimbots.js" defer></script>
```

Or copy `skimbots.js` next to your page and use `src="skimbots.js"`.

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
| `data-look="saucer"` | which bot you get (see Looks). Default: two different ones at random |

On any element in your page:

| Attribute | Effect |
|---|---|
| `data-cb-ledge` | bots may stand on its top edge (a chart bar, a card) |
| `data-cb-dissolve` | a scan may dissolve it like a word |
| `data-cb-skip` | bots leave it, and everything in it, alone |

In the URL: `#nobots` switches them off, `#debug` draws where they can walk, `#warp=120` changes how
long they stay, and a look name such as `#saucer` picks the bots for that visit.

## Looks

There are eight bots. Each visit gets two different ones at random unless you pick.

| Name | What turns up |
|---|---|
| `slim` | a thin humanoid with a blank black faceplate |
| `boxy` | a square-headed robot with an antenna and a smile |
| `roller` | a capsule with one big eye, balanced on one wheel |
| `crab` | a low pod on four spindly legs |
| `sparkle` | the four-pointed AI sparkle with legs. The little star beside it does the scanning |
| `saucer` | a flying saucer that hovers over the text and reads from underneath |
| `brain` | a brain in a jar, on legs. It has eyes |
| `cursor` | the mouse pointer, with arms and legs |

Try one on the demo: https://satiyap.github.io/skimbots/#brain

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
