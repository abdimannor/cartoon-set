# Cartoon Set

Gallery: https://abdimannor.github.io/cartoon-set/

Three flat characters drawn in Adobe Illustrator, and a gallery page that opens the original `.ai` files instead of a flattened picture of them. Illustrator saves `.ai` with a PDF inside, so pdf.js can draw the real vector paths in the browser: you can zoom in up to 12x while the paths are redrawn at each new size, recolour a character ink by ink, and see which colours the three drawings share.

| Cartoon 1 | Cartoon 2 | Cartoon 3 |
|---|---|---|
| ![Cartoon 1: smiling man in a red sleeveless top carrying a blue case](previews/cartoon1.png) | ![Cartoon 2: smiling man with braided hair in an all-black outfit](previews/cartoon2.png) | ![Cartoon 3: round red and black robot-like figure with arms spread](previews/cartoon3.png) |

- `Cartoon1.ai`: a standing man with dark curly hair and a wide open smile, in a red sleeveless top, black trousers and red shoes, holding a blue case.
- `Cartoon2.ai`: a man with braided hair and the same smile, in black from top to shoes, arms at his sides.
- `Cartoon3.ai`: a rounder, robot-like figure with a black helmet and visor, a red body with a round green lens on the chest, and arms spread wide.

All three use simple geometric shapes, no outlines and a small set of inks: red, near-black, blue and skin tones on white.

## The gallery

The prints hang on a dark teal wall in black frames. Each one has a wall label with its palette, and clicking the print opens the lightbox.

### Lightbox

The PNG preview shows first. pdf.js then renders the `.ai` file onto a canvas and replaces it, and renders it again each time you stop zooming, at the new scale and the screen's pixel ratio. Edges stay sharp until the render reaches 16 megapixels; past that cap the canvas is scaled up instead, which keeps a deep zoom on a phone from running out of memory. Wheel, pinch, drag, the buttons and the keys (`+`, `-`, arrows, `0` to fit, Page Up and Page Down to change print) all work. If the vector file fails to load, the PNG stays.

### Remix

The lightbox gives each colour in the file a colour picker, most used first, up to twelve. A change redraws the vectors with the new colour instead of tinting pixels: the script gives the canvas context its own `fillStyle` and `strokeStyle` setters, and when pdf.js sets a mapped colour the replacement goes in instead, so edges keep their anti-aliasing. A compare switch renders the original beside the remix behind a split slider, and Download as PNG renders the current version at about 8 megapixels. The remix matches exact hex values, so a near-black that differs by one step from another is a separate picker. Cartoon 3 uses 15 exact colours, so its three least used cannot be remixed.

### Palettes and the colour story

The palettes are read from the files themselves. pdf.js's operator list contains every fill and stroke colour, already converted to `#rrggbb`, and the script counts how many operations set each one. The files are full of near-identical blacks (`#0d0e0e`, `#0e0e0f`, `#0e0d0d` and others), so the page merges colours whose CIEDE2000 difference is below 4, about two just noticeable differences. Cartoon 1 goes from 9 colours to 8, Cartoon 2 from 12 to 7, Cartoon 3 from 15 to 11.

An Exact colours button shows the raw list. Click a swatch to copy its hex value. Each palette can also be copied whole or downloaded as CSS custom properties, a GIMP `.gpl` file or JSON, all built in the browser. The colour story at the bottom pools the three palettes, so an ink used in all three drawings lines up in one row, grouped as in all three, in two, or in only one. Its intro text is still marked as draft copy in `index.html`.

### Gallery light

A warm spot follows the mouse across the wall. Touch input is ignored. Motion is on by default, also when the system asks for reduced motion, and the pause button in the header turns it off and remembers the choice. A small script in `<head>` sets the motion state before first paint, so the button's state never makes the layout jump. With motion off the light stays above the middle print.

## How it is built

No framework and no build step. pdf.js 6.5.438 is vendored in `vendor/pdfjs` so the site needs no CDN, and it is loaded only when you hover or focus a print, never with the page. The swatches on the wall read `previews/palettes.json`, which holds the same counts the lightbox computes live; that way the page shows palettes without loading pdf.js at all.

- `index.html`, `style.css`: the page.
- `lightbox.js`: pdf.js rendering, zoom and pan, remix, palette extraction (`paletteOf`).
- `previews/palette.js`: CIELAB conversion, CIEDE2000, clustering, downloads and the colour story.
- `light.js`: the gallery light and the motion button.
- `scripts/palettes.mjs`: regenerates `palettes.json` by running `paletteOf` in a headless browser.
- `scripts/palette-test.mjs`: checks the CIEDE2000 code against six of the published test pairs from Sharma, Wu and Dalal (2005), and checks that clustering never adds colours and that shares sum to 1.

## Running it

```sh
python3 -m http.server 8000
```

Then open `http://localhost:8000`. The lightbox fetches the `.ai` files, so it does not work from `file://`.

Checks and tests:

```sh
node scripts/palette-test.mjs
npm ci
npx playwright install chromium firefox webkit
npm run validate
npm test
```

`npm test` runs Playwright in Chromium, Firefox and WebKit: no console errors or failed requests, no axe-core violations, no sideways scroll at phone width, and the motion button works and is remembered across a reload. GitHub Actions runs html-validate and the Playwright suite on pull requests and pushes to `master`, and each push to `master` deploys the page, the previews, the vendored pdf.js and the three `.ai` files to GitHub Pages.

To regenerate the palette data, start `python3 -m http.server 8760` and run `node scripts/palettes.mjs`. The script imports the `playwright` package, or the path you pass as its first argument.

## Editing the drawings

Open a `CartoonN.ai` file in Illustrator; the layers and paths are editable. Without Illustrator, Preview or a browser can display the files, and Inkscape or Affinity Designer can import them, though Illustrator-specific features may not survive.

To re-render a preview on macOS:

```sh
cp Cartoon1.ai /tmp/cartoon1.pdf
qlmanage -t -s 1600 -o /tmp /tmp/cartoon1.pdf
sips -s format png -Z 1600 /tmp/cartoon1.pdf.png --out previews/cartoon1.png
```

## License

MIT. See [LICENSE](LICENSE). pdf.js is Apache-2.0, see `vendor/pdfjs/LICENSE`.
