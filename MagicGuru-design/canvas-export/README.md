# The MagicGuru: designs ready for Figma

Every board from the design canvas, as standalone HTML files that import into Figma as **editable layers** (frames, text, images), plus a JPEG preview of each.

- Each `.html` file is self-contained: images are embedded, so it works on its own.
- Each `.preview.jpg` shows what the file looks like, so you can browse here on GitHub before importing.
- Desktop files are 1440 px wide, phone files 390 px.
- Font: **Plus Jakarta Sans** (a free Google font that Figma already has).

## Import into Figma

1. In Figma, open the plugin **html.to.design** (Figma menu › Plugins › search "html.to.design" › Run).
2. Open its **File** tab and drop in an `.html` file from this folder, or click the drop zone to browse.
3. Set the width to match the file: **1440** for desktop, **390** for phone.
4. Import. The page arrives as a Figma frame with editable text, shapes and images.

To bring in several pages at once, zip the `.html` files you want and drop the `.zip` into the same File tab.

If any text shows a fallback font, select it and set it to Plus Jakarta Sans.

## What's here

### `latest/`: the current three landing-page options

| File | What it is |
|---|---|
| `option-a-desktop.html`, `option-a-mobile.html` | **Option A**: centred headline and search, bento category grid, "Sell something today" panel |
| `option-b-desktop.html`, `option-b-mobile.html` | **Option B**: map-led, local-first. Big type on an aerial photo of London with distance rings; search bar with What, Where and Within |
| `option-c-desktop.html`, `option-c-mobile.html` | **Option C**: dark premium. Dark hero with an orange glow and floating product cut-outs |

### `final-light/`: the finalized landing page (client-approved)

| File | What it is |
|---|---|
| `desktop.html` | The finalized landing page, 1440 px |
| `mobile.html` | The finalized landing page, phone, 390 px |

This is the design to build from. It has a slim header (logo, Saved, Log in, Post an ad) and the two-line headline with "found nearby." in orange. Below the hero come 12 listings and orange "Post an ad" buttons with white text, then the services panel, the selling band, the trust points, popular searches, the FAQ and the footer.

### `final-dark/`: the finalized landing page, dark theme

| File | What it is |
|---|---|
| `desktop.html` | Dark theme of the finalized landing page, 1440 px |
| `mobile.html` | Dark theme of the finalized landing page, phone, 390 px |

It follows the client-approved light design: a slim header (logo, Saved, Log in, Post an ad), the two-line headline with "found nearby." in orange, 12 listings, and orange "Post an ad" buttons. The page is near-black (#111214) with dark-grey cards and tiles (#1a1b1e, #1f2024), light text (#f2efeb) and the same orange accent (#fb751a).

### `page-1/`: everything on the canvas's Page 1 (earlier rounds and saved copies)

| Folder | What it is |
|---|---|
| `wireframes/` | First round: landing page with design notes, reference sites by strength, search results (cars), ad detail |
| `high-fidelity-v1/` | First high-fidelity landing page: two desktop versions and the phone version |
| `option-a/` | Option A: current desktop and phone, plus earlier versions |
| `option-b-full-photo/` | Option B, first version: full-width photo with a search card |
| `option-b-editorial/` | Option B, second version: editorial, photo-led |
| `option-b-map/` | Option B, third version: drawn neighbourhood map (before the aerial photo) |
| `option-c-bold/` | Option C, first version: bold, app-like |

Exact duplicates on Page 1 were exported once, and its empty "Artboard 1" was left out.

## Notes

- Listings, prices, seller names, ratings and area counts are sample content for the mockups.
- Photos are from Unsplash (free to use under the Unsplash licence).
- Logo: The MagicGuru.
