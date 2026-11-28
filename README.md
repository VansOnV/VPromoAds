<div align="center">

<img src="docs/banner.png" alt="Promo Studio: make GTA V style promo images right from your iPhone" width="100%">

# VPromoAds · Promo Studio

**Build GTA V style promo images for your mods, then export them as PNG or game-ready DDS.**
Made for the iPhone. Runs on anything with a modern browser.

[![Open the tool](https://img.shields.io/badge/Open_the_tool-0A84FF?style=for-the-badge&logo=safari&logoColor=white)](https://vansonv.github.io/VPromoAds/)

![Single file](https://img.shields.io/badge/single_file-index.html-black?style=flat-square)
![No dependencies](https://img.shields.io/badge/dependencies-none-black?style=flat-square)
![Works offline](https://img.shields.io/badge/works-offline-black?style=flat-square)
![DDS export](https://img.shields.io/badge/DDS-A8R8G8B8_·_DXT1_·_DXT5-black?style=flat-square)

</div>

---

## What it is

Promo Studio is a one-page editor for the dark-panel-plus-artwork promo cards you see on GTA V loading and info screens: a big title, a subtitle, a paragraph of body text, a faint watermark row, and a picture fading in on the right.

You pick a preset, type your text, drop in a picture, and export. The layout was measured against real promo samples, so the presets land within about a pixel of the originals (see [Accuracy](#accuracy)).

Everything runs in the browser. There is no server, no account, no upload, and no build step. Your pictures never leave your device.

## Examples

Every image below was exported from the tool itself. The artwork is original procedural art made for this repo.

<table>
  <tr>
    <td width="50%"><img src="examples/01_sunset_lite.png" alt="Lite · Hero preset with a sunset picture"><br><sub><b>Lite · Hero</b>: hard picture edge</sub></td>
    <td width="50%"><img src="examples/02_neon_band.png" alt="Lite · Band preset with a neon city picture"><br><sub><b>Lite · Band</b>: header band and soft fade</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="examples/03_desert_volume.png" alt="Volume 1 preset with a desert road picture"><br><sub><b>Volume 1</b>: wide blend, intro line and body</sub></td>
    <td width="50%"><img src="examples/04_panel_opacity_alpha.png" alt="Panel at 55% opacity showing real transparency"><br><sub><b>Panel opacity</b>: 55%, with real alpha in the file</sub></td>
  </tr>
</table>

The matching preset files are in [`examples/presets`](examples/presets). Import one to see exactly how it was built. There is also a ready-made DXT5 texture, [`ReVansV_Lite_1024x512_DXT5.dds`](examples/ReVansV_Lite_1024x512_DXT5.dds), with mipmaps.

## Features

### Design

- **Presets matched to real samples:** Lite · Hero, Lite · Band, Volume 1, ReVans V, and Blank.
- **Text layers:** add, duplicate, reorder and delete as many as you like. Each one has font, size, line height, letter spacing, colour, opacity, shadow, alignment, uppercase, and a wrapping box width.
- **GTA V typefaces built in:** Helvetica Neue Extended, Helvetica Neue Medium, Chalet London Sixty, Chalet Comprime Cologne and SignPainter House Script. Load any other TTF, OTF or WOFF file from your device too. The font picker previews every typeface using your own text, so you see exactly how it will look before you choose.
- **Picture control:** choose where the picture starts, how softly it fades into the panel, zoom, shift, opacity and flip. Or just drag it on the canvas.
- **Background:** any colour by picker or hex, a **0 to 100% opacity** control, or fully transparent.
- **Header band:** height, colour, opacity and the thin highlight line along the top edge.
- **Watermark rows:** a repeating mark behind the text, drawn over the band and under the picture, just like the originals. Set the rows, spacing, size, position and opacity. Ships with a V★ mark. Upload your own PNG or type a character instead.

### Precision

- **Type exact values.** Every slider has a number box next to it. Tap it and type, including decimals, negatives and values beyond the slider's range. Percent controls take plain percentages.
- **Exact canvas size.** Type any width and height from 16 to 8192 px, or pick a common size. Choose whether the content scales with the canvas or stays put.
- **Selection guides, drag to move and arrow-key nudging** (Shift for 10 px steps) when you want to go by eye.

### Presets and files

- **Save presets** on your device with a name, and reload them in one tap.
- **Export a preset** to a `.vpromo.json` file, with or without the picture and watermark embedded.
- **Import** a preset file, or a whole set exported with **Export all**. You can also drop a `.json` onto the canvas on desktop.

### Export

| Format | Pixel layout | Alpha | Typical use |
| --- | --- | --- | --- |
| **PNG** | lossless | full | sharing, posting, previews |
| **DDS · A8R8G8B8** | 32-bit BGRA, uncompressed | full | pixel-exact textures |
| **DDS · DXT1** | BC1, 4 bits per pixel | 1-bit | smallest file, opaque images |
| **DDS · DXT5** | BC3, 8 bits per pixel | full, smooth | compressed textures with transparency |

- Optional **mipmaps** for the DDS formats, 1× or 2× scale, and an estimated file size before you save.
- On iPhone, **Share** hands the file straight to Files, AirDrop or another app, when your browser supports it.
- 2× is capped automatically on very large canvases to stay inside the browser's canvas limit.

> [!NOTE]
> DDS files are standard, and the encoder output is checked by decoding it with Pillow. They have not been tested inside the game for every setup, so give a texture a quick in-game test before shipping it.

## Using it

1. Open **[the live tool](https://vansonv.github.io/VPromoAds/)**, or download `index.html` and open it. It works from a local file and offline.
2. **Layout** tab: set the background, pick a preset, set the canvas size, and save or import presets.
3. **Text** tab: choose a layer, edit it, and type exact numbers where you need them.
4. **Picture** tab: add your artwork and tune the fade.
5. **Style** tab: header band and watermark rows.
6. Tap **Export**, choose a format, and save.

### On iPhone

Open the page in Safari, then **Share → Add to Home Screen**. It then opens full screen like an app. The layout is built for the iPhone 17 Pro: a canvas on top, a draggable bottom sheet for controls, and a floating tab bar. Drag the sheet's handle for a taller panel, and tap the active tab to close it. The tab bar has a liquid glass pill: press and slide along it and the pill follows your finger, then release to switch tabs. On desktop it glides to whichever tab you hover. In landscape and on desktop the controls sit in a side panel. It follows your light or dark appearance setting.

## Preset file format

Preset files are plain JSON, so they are easy to edit, diff and share.

```jsonc
{
  "app": "VPromoAds", "v": 1, "name": "Neon Nights",
  "w": 1280, "h": 640,
  "bg": "#6a6868", "noBg": false, "bgOpacity": 1, "scaleContent": true,
  "img":  { "x": 836, "fade": 110, "zoom": 1.1, "ox": 0, "oy": 0, "flip": false, "opacity": 1 },
  "band": { "on": true, "h": 113, "color": "#464444", "opacity": 1, "line": true },
  "wm":   { "on": true, "x": 86, "y": 23, "size": 57, "gap": 82, "rows": 2, "rowGap": 74, "opacity": 0.1, "clip": false, "text": "", "font": "GTA Helvetica Extended" },
  "layers": [
    { "name": "Title", "text": "Neon Nights", "font": "GTA Helvetica Extended", "size": 69.6,
      "x": 38, "y": 21, "w": 740, "lh": 1.1, "ls": 0, "color": "#ffffff", "opacity": 1, "align": "left", "upper": false, "shadow": 0 }
  ],
  "images": { "picture": "data:image/jpeg;base64,…" }   // only when "Include pictures" was on
}
```

Values are range-checked on import, and unknown fonts fall back to Helvetica Neue Medium. A file with a `presets` array holds several named presets at once.

## Accuracy

The built-in presets were tuned against pixel measurements of real promo samples:

- panel colours, the header band's colour, height and top highlight line, and the picture's start edge
- title, subtitle and body size, position and line spacing, matched to about 1 px
- watermark size, 82 px pitch, the two-row spacing, and 10% opacity

Two things are approximate. The samples use a heavier body weight than Helvetica Neue Medium, so line widths differ by a few pixels. And fade widths are estimated, since the original artwork is not available without the fade baked in. Both are easy to adjust with the sliders or by typing values.

## Project layout

```
.
├── index.html                  the whole tool: markup, styles, code and fonts
├── README.md
├── docs/
│   ├── banner.png
│   └── screens/                iPhone screenshots used below
└── examples/
    ├── 01_sunset_lite.png …    example exports
    ├── ReVansV_Lite_1024x512_DXT5.dds
    └── presets/*.vpromo.json   importable preset files
```

## Screenshots

<table>
  <tr>
    <td><img src="docs/screens/01-layout.png" alt="Layout tab" width="100%"></td>
    <td><img src="docs/screens/02-my-presets.png" alt="My presets and preset files" width="100%"></td>
    <td><img src="docs/screens/04-typography-precise.png" alt="Sliders with typed number boxes" width="100%"></td>
    <td><img src="docs/screens/07-export.png" alt="Export sheet with DDS formats" width="100%"></td>
  </tr>
  <tr>
    <td align="center"><sub>Layout</sub></td>
    <td align="center"><sub>Presets</sub></td>
    <td align="center"><sub>Exact values</sub></td>
    <td align="center"><sub>Export</sub></td>
  </tr>
</table>

Also in [`docs/screens`](docs/screens): [text](docs/screens/03-text.png), [picture](docs/screens/05-picture.png), [style](docs/screens/06-style.png) and a [light mode](docs/screens/08-light-mode.png) view.

## Hosting your own copy

The tool is a static file, so any static host works. For GitHub Pages: **Settings → Pages → Deploy from a branch → `main` / `/ (root)`**. The page is then served at `https://<your-username>.github.io/VPromoAds/`.

## How it works

The canvas is drawn with plain 2D canvas code in one `paint()` pass, in this order: background, header band, watermark rows, picture with its eased edge fade, then text. Export draws the same scene at full size and writes the file:

- **PNG** uses the browser encoder.
- **A8R8G8B8** swizzles RGBA to BGRA behind a standard 128-byte DDS header.
- **DXT1 and DXT5** are encoded in JavaScript per 4×4 block: endpoints come from the block's colour bounding box, are packed to RGB565, and each pixel takes the nearest of the four palette colours. DXT5 adds an 8-value alpha block. DXT1 uses transparent-black mode for pixels with alpha under 50%.
- **Mipmaps** are built by repeated half-size downscaling.

The bounding-box encoder is fast and predictable, though a dedicated offline compressor can squeeze out slightly better quality on photographic gradients.

## Credits and disclaimer

Made by **Vans**, an independent PS4 GTA V modder, for the PS4 modding community.

VPromoAds is an unofficial fan tool. It is not affiliated with, endorsed by or sponsored by Rockstar Games or Take-Two Interactive. *Grand Theft Auto*, *GTA V* and related names, logos and typefaces are trademarks or property of their respective owners. The example artwork in this repo was generated for it and contains no game assets.
