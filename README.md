JS9 (reborn): astronomical image display in the browser
=======================================================

`@onekiloparsec/js9` is a modernised fork of [JS9](https://github.com/ericmandel/js9),
the astronomical image display by Eric Mandel and Alexey Vikhlinin (see
[Credits](#credits)). Upstream JS9 was archived in December 2024 at v3.9; this
fork continues it as a library for web applications:

- built with Vite, typed with TypeScript, loaded as an ES module;
- browser only: no server helper, no CGI, no Node back end;
- FITS **and XISF** read by [`fixi-js`](https://github.com/onekiloparsec/fixi-js),
  a Rust core compiled to WebAssembly that runs in a Web Worker, in place of
  CFITSIO;
- raw colour frames debayered, RGB images shown as one colour image;
- every WCSLIB projection, binary tables filtered and sorted, `.Z` files.

Where is it used?
-----------------

This fork is the image display behind:

- **[Astro-Frames](https://astro-frames.io)**: a FITS and XISF viewer and
  header editor that runs in the browser, with nothing to install and the
  files staying on your computer. It adds to JS9 raw colour frames
  (debayered), XISF, star metrics (HFR, FWHM), region analysis, catalogue
  overlays (Gaia, SIMBAD and others), archive images, reprojection by WCS,
  RGB composites, image arithmetic, export to TIFF and PDF, SAMP with
  TOPCAT, Aladin and DS9, and a scripting API (`window.AstroFrames`). Its
  "Compare with JS9 & DS9" panel sets it against JS9 and DS9, feature by
  feature.
- **[Arcsecond.io](https://www.arcsecond.io)**: the data viewer for the
  FITS files of datasets and observing nights, both in the cloud and in
  local (self-hosted) installations.
- **[Focale](https://focale.space)**: frames shown, and their headers read,
  in the observing memory it builds across nights.

What does it do?
----------------

- display FITS and XISF images, binary tables, data cubes and
  multi-extension files, compressed or not (`.fz`, `.gz`, `.Z`)
- colormaps, scales, pan, zoom, binning, blending, contours
- regions: create, edit, import and export
- sky coordinates through the WCS, with every WCSLIB projection
- raw colour frames (Bayer) debayered, RGB images in colour
- runs in any modern browser, desktop or mobile, with WebAssembly

Using it in an application
--------------------------

The package is published to GitHub Packages. Point the `@onekiloparsec`
scope at it in the project's `.npmrc`:

    @onekiloparsec:registry=https://npm.pkg.github.com

(installing needs a GitHub token with `read:packages`, kept in your own
`~/.npmrc`), then:

    npm install @onekiloparsec/js9

The library is a small loader; the viewer itself is a runtime bundle
(`runtime.js`, `worker.js`, `fixi.js`, `fixi_core.wasm`, `prefs.js`, CSS,
fonts and images) shipped in `dist/library/runtime/`. Serve that folder
with your application, for instance with `vite-plugin-static-copy`, and load
it once:

```ts
import { loadJS9Runtime } from '@onekiloparsec/js9'

// Fetches <baseUrl>/<runtimePath>/runtime.js and its siblings, installs window.JS9.
const JS9 = await loadJS9Runtime({ baseUrl: '/', runtimePath: 'js9/runtime' })
JS9.Load('/data/m42.fits', { scale: 'log', colormap: 'viridis' })
```

`loadJS9Runtime` takes `styles`, `scripts`, `includePlugins`,
`pluginScripts` and an `onProgress` callback (see `src/lib/types.ts`). The
runtime installs one global `window.JS9`: load it once per page and share it
between displays.

[`examples/consumer/`](examples/consumer/) is a complete Vue application
using the published package: a view that fits its parent, a toolbar, and a
3-D pixel inspector. It is the starting point to copy.

### FITS and XISF through `fixi-js`

The runtime reads files with `fixi-js` (`@onekiloparsec/fixi-js`, a
dependency of this package). The same core parses XISF (PixInsight): the
adapter recognises the file from its first bytes, so `JS9.Load("foo.xisf")`
works as for FITS. CFITSIO is not loaded.

- `JS9.globalOpts.fitsCompliance = "strict"` (default) enforces the core
  FITS HDU constraints; `"compat"` accepts files that bend them.

Raw colour frames (one-shot-colour cameras: a 2D image with `BAYERPAT`, or
an XISF `ColorFilterArray`) are debayered and shown as one colour image:

- `JS9.globalOpts.debayer = "bilinear"` (default, full resolution),
  `"superpixel"` (one RGB pixel per 2 x 2 cell, half resolution) or
  `"none"` (the raw mosaic, in grey); `JS9.Load(file, {debayer: ...})`
  overrides it per load
- the three planes are drawn as R, G and B; each channel gets its own
  zscale / zmax / dataminmax limits (an automatic colour balance), user
  limits apply to all three; with `colorbalance: "neutral"` (default image
  option, `"none"` to turn it off) zscale / zmax limits are rebuilt around
  each channel's sky level and noise, so the background comes out grey;
  scale functions and contrast / bias apply,
  colormaps do not (a colour image stays on `grey`)
- RGB XISF images are shown the same way, as one colour image rather than
  one image per channel: `JS9.globalOpts.combineRgb = true` (default),
  `false` (or `JS9.Load(file, {combineRgb: false})`) for the separate
  channels
- the pixel readout (`valpos`) gives R, G and B; `im.raw.color` is
  `"rgb"`, `im.raw.cfa` describes the colour filter array (also for
  frames loaded with `debayer: "none"`); the header carries `FIXI_CFA`
  and `FIXI_DEBAYER`, the cards stay those of the file

Details: [`docs/fixi-fits-compliance.md`](docs/fixi-fits-compliance.md) and
[`docs/fits-adapter-interface.md`](docs/fits-adapter-interface.md).

Working on the fork
-------------------

    npm install
    npm run dev          # the Vue demo on the source tree, http://localhost:5177

Builds:

    npm run build:lib    # the library and its runtime, in dist/library
    npm run build:demo   # the demo, in dist/demo
    npm run test:vitest

Plugin-inclusive builds: `npm run build:lib:plugins`, `npm run dev:demo:plugins`.

Sources are under `src/` (`src/lib/` is the loader, `src/viewer.ts` and
`src/worker.ts` the runtime) and `demo-vue/`; `dist/` and `generated/` are
built, not edited. [`MIGRATION.md`](MIGRATION.md) and `docs/migration/`
describe how the original code base is being moved over.

### Two demos, two purposes

| Path                 | Source of the `JS9` runtime                  | What it checks                                       |
| -------------------- | -------------------------------------------- | ---------------------------------------------------- |
| `demo-vue/`          | The source tree (manifests and `generated/`) | Your edits, live                                     |
| `examples/consumer/` | The published `@onekiloparsec/js9`           | The package installs and works for an application   |

    npm run dev:demo                                        # demo-vue
    cd examples/consumer && npm install && npm run dev      # consumer, from the registry

The runtime's static assets (`prefs.js`, `support.css`, `viewer.css`,
context-menu fonts) live under `demo-vue/public/` and are put into the
package by `manifests/runtime-core.json`: move them only with that manifest.

Releases
--------

Versions 4.x are this fork's; each release commit says what changed
(`git log`), and versions are tagged. Applications follow them through
`@onekiloparsec/js9` and `@onekiloparsec/fixi-js`.

License
-------

MIT, as the original JS9 (see [`LICENSE`](LICENSE)).

Credits
-------

This project is based on the original JS9 by **Eric Mandel** and **Alexey
Vikhlinin**, developed at the Center for Astrophysics | Harvard &
Smithsonian ([github.com/ericmandel/js9](https://github.com/ericmandel/js9),
archived; last release v3.9.0, 13 December 2024; all its releases are on
Zenodo, [doi:10.5281/zenodo.596052](https://doi.org/10.5281/zenodo.596052)). Please
cite the original JS9 when it serves your research.

For this fork, attribution is gathered here rather than repeated in the
header of each file.
