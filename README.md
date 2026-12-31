# Portfolio site: how to edit and put it online

## Adding photos
Drop images into the `images/` folder using the exact file names shown on the grey striped
boxes on the site (e.g. `images/motor-1.jpg`). They appear automatically. No code needed.

Visitors can click any photo inside a project to open it full screen, then flick through
the other photos from that same section with the arrows (or swipe on a phone).

Inside each project, photos are packed into rows that fill the width exactly: every photo keeps
its own shape (nothing stretched, no black bars) and photos in the same row share one height.
Any number and any mix of shapes works. Only very thin or very wide shots get trimmed a little,
around their most detailed part. Click any photo to see it whole.

To add more anywhere, find that section in `index.html`, copy one `<figure ...>` line,
and change the file name in both places on that line. Empty slots are hidden on the live site.
To see every slot with its file name, open the site with `?slots` on the end
(e.g. `dhyeysojitra.com/?slots#p/rockets`).

Graphs and line drawings on white paper (thrust curves, the schematic, the nozzle drawing) are shown
in dark mode so they sit in the page. To do that to another image, add `ink` to its class
(`class="media ink"`). For a normal photo with a bright white background use `paper` instead,
which just tones it down.

## Adding videos
Any photo slot can show a video instead. Name the video the same as the slot but ending in `.mp4`
(e.g. `motor-3.mp4` instead of `motor-3.jpg`) and put it in `images/`. If a slot has no `.jpg`,
it shows the `.mp4` as a still frame with a play button, and visitors click it to watch full screen with sound.
Videos only play inside projects. The homepage tiles (`cover-...`) are photo-only.
Keep clips short (5 to 20 s) and under about 10 MB. iPhone `.MOV` files need converting to `.mp4` first.
To choose which moment shows as the still before it plays, add `data-t="6"` (seconds) to that slot's `<figure>`.

## Motors page
The first three static fires each have a tall video slot (`motor-1.mp4`, `motor-2.mp4`, `motor-3.mp4`)
and a thrust curve slot under the text (`thrust-1.jpg`, `thrust-2.jpg`, `thrust-3.jpg`). Any photo slot accepts
`.jpg` or `.png`.

## How the site is laid out
- The top screen has the launch-pad rocket. It lifts off as visitors scroll.
- Below it is the project grid. Each tile opens its own project page.
- Each project page has its own link you can send directly, e.g. `yoursite.com/#p/motors`
  (`#p/rockets`, `#p/motors`, `#p/rc`, `#p/cubesat`, `#p/vanguard`, `#p/cad`, `#p/tedx`).
- The Design page (`#p/cad`) has three product cards (`product-1.jpg` to `product-3.jpg`, each with a name and
  description to fill in) and a grid of nine CAD / practice / 3D print photos (`design-1.jpg` to `design-9.jpg`).
- Project content lives near the bottom of `index.html` inside `<template id="t-...">` blocks.

## Channel (@8bitengineering)
The full-width tile at the end of the grid and its page (`#p/channel`) show the follower, subscriber and view
counts in big pixel numbers that count up when they scroll into view. To update them, search `index.html` for
`data-to=` and change the numbers (e.g. `data-to="300000"` shows 300K+, `data-to="70000000"` shows 70M+).
They appear on both the tile and the page.
Its photos all start with `ch-` (logo `ch-logo.png`, stills from posted videos like `ch-rotary.jpg`, games `ch-game-1` to
`ch-game-3`, the website `ch-web.jpg`), and the playable reel is `ch-radial.mp4`.
Only use videos that are already posted. No brand names and no analytics screenshots. The tile's picture is `cover-channel.jpg`.

## Tile cover photos
Each tile on the grid uses a cover image: `cover-rockets.jpg`, `cover-motors.jpg`, `cover-rc.jpg`,
`cover-cubesat.jpg`, `cover-vanguard.jpg`, `cover-cad.jpg`, `cover-tedx.jpg`. Any shape works: the tile reads
the photo's size and lays itself out to show as much of it as possible (wide and square photos across the
top, tall photos down the side), fading the photo into the text. Nothing is stretched; if a little has to be
trimmed, it keeps the most detailed part of the photo in frame. Use photos at least 1200 px wide so they stay sharp.
There is also `profile.jpg` (a square headshot for the profile at the top) and `me.jpg` for the About section.

## Editing text
Open `index.html` in any text editor (VS Code is free). Search for `EDIT` to find every
spot that needs your real info:
- Motors 2 and 3: what you changed each time
- First rocket and RC plane attempt one: what went wrong
- TEDx talk: title, event, summary, YouTube link
- Product Designs: the three product names and descriptions
- About section: tweak the wording so it sounds like you
- Contact section: your real email, LinkedIn, GitHub and CV link

## Putting it online (GitHub Pages, free)
1. Make a free account at github.com
2. Click **New repository**, name it `portfolio`, set it to **Public**, create it
3. Click **uploading an existing file**, drag in `index.html` and the `images` folder, click **Commit changes**
4. Go to **Settings > Pages**. Under Source pick **Deploy from a branch**, branch `main`, folder `/ (root)`, Save
5. After a minute it's live at `https://YOUR-USERNAME.github.io/portfolio`

## Custom domain (Cloudflare)
1. Buy the domain on Cloudflare (Domain Registration)
2. In GitHub: **Settings > Pages > Custom domain**, type your domain, Save
3. In Cloudflare: **DNS > Records**, add these:
   - Four `A` records, name `@`, values: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - One `CNAME` record, name `www`, value `YOUR-USERNAME.github.io`
   - Set the proxy toggle to **DNS only** (grey cloud) for all of them
4. Wait 10 to 30 minutes, then tick **Enforce HTTPS** in GitHub Pages settings

## Updating later
Upload the changed file to the same GitHub repo. The site updates within a minute.
