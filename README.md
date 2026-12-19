# YugTools Galaxy

A 3D galaxy of YugTools: the YugTools logo sits at the centre, every department orbits it as a star
system, every tool is a planet around its department's star, and in-tool sections are moons.

Live: https://itsdolihemant.github.io/YugTools-Galaxy/

## What it does

- **Centre** - the real YugTools logo, rebuilt as pixel tiles. Every tile carries the YugTools wordmark,
  which becomes readable as you zoom in.
- **Star systems** - the eight departments, each a small spiral disc of pixels, orbiting slowly.
- **Planets** - one per live tool. Tap a planet to open the real tool page.
- **Moons** - sections that live inside one tool (for example the ten sections of YugLife OS).
- **Fly to a system** - tap a star system and the camera lands on it, with its tools listed at the bottom.
- **Search** - type a tool name and it flies straight there.
- **Controls** - pinch or the +/- buttons to zoom, drag to pan once zoomed, drag to turn the galaxy at
  zoom 1, double tap or the reset button to go back to the whole galaxy.

## Rules this page follows

- One self-contained HTML file. No CDN, no fonts, no analytics, no network requests at all: the logo is
  embedded as a data URI.
- Black background only. No grid, no dust, no glow.
- Full screen, no scroll, no margins, safe-area insets respected on phones.

## Adding a tool

Everything is data at the top of the script in `index.html`:

```js
var DEPTS = [
  { n:'PDF', c:'#ff8080', t:[
      { n:'Merge PDF', u:'/merge-pdf/' },
      { n:'YugPDF', u:'/yugpdf/', m:['Section one','Section two'] }   // m = moons
  ]},
];
```

`n` is the name shown, `u` is the path under `https://itsdolihemant.github.io/YugTools`, `c` is the
department colour and `m` is the optional list of in-tool sections.

## Status

Early build, hosted separately from the live YugTools site on purpose. Nothing here touches the
YugTools repository. When it is finished and approved it can replace the YugTools homepage.
