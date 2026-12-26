# Deprecated: pdfjs-dist-viewer-min

**This package is no longer maintained and will not receive any further
updates, including security fixes. Please use Mozilla's
[PDF.js](https://github.com/mozilla/pdf.js) directly.**

The last version published here, 3.11.174, and those before it are builds of
PDF.js releases affected by
[CVE-2024-4367](https://github.com/advisories/GHSA-wgrm-67xf-hhpq), which lets a
malicious PDF run arbitrary JavaScript. `npm audit` does not report this,
because the advisory only names `pdfjs-dist`.

## Migrating

Use PDF.js **6.2.108 or later**. Some releases between 4.2.67, which fixed the
CVE above, and 6.2.108 are affected by a similar issue,
[CVE-2026-16633](https://github.com/advisories/GHSA-hq66-cqwq-w95j). The examples
below use 6.5.438; check for a newer
[release](https://github.com/mozilla/pdf.js/releases) first.

### Rendering PDFs, or building your own viewer

```sh
npm install pdfjs-dist
```

The package includes minified core files (`build/pdf.min.mjs` and
`build/pdf.worker.min.mjs`) and viewer components (`web/pdf_viewer.mjs` and
`web/pdf_viewer.css`). It does not include `viewer.html`.

### Using the full viewer (`viewer.html`)

Download `pdfjs-<version>-dist.zip` from the
[PDF.js releases](https://github.com/mozilla/pdf.js/releases), and serve its
`build/` and `web/` directories side by side. These files are not minified.

### Minifying the full viewer

This package was built with `gulp minified`, but that command no longer outputs
the viewer. Instead, combine the release zip with the minified files from
`pdfjs-dist`:

```sh
VERSION=6.5.438

curl -LO "https://github.com/mozilla/pdf.js/releases/download/v$VERSION/pdfjs-$VERSION-dist.zip"
unzip "pdfjs-$VERSION-dist.zip" -d pdfjs

npm pack "pdfjs-dist@$VERSION"
tar xzf "pdfjs-dist-$VERSION.tgz"

# Keep the original file names, because the viewer loads them by name.
for name in pdf pdf.worker pdf.sandbox pdf.renderer; do
  cp "package/build/$name.min.mjs" "pdfjs/build/$name.mjs"
done

npx terser pdfjs/web/viewer.mjs --module --compress sequences=false --mangle \
  --keep-classnames --keep-fnames -o pdfjs/web/viewer.mjs

# Optional: the source maps no longer match the minified files.
find pdfjs -name '*.map' -delete
```

### Changes to expect when upgrading from 3.x

- The files are JavaScript modules (`.mjs`), so load them with
  `<script type="module">` or `import`.
- Your server must send `.mjs` files with a JavaScript MIME type, such as
  `text/javascript`.
- For older browsers, use the `legacy/` directory in `pdfjs-dist`, or the
  `pdfjs-<version>-legacy-dist.zip` release.

## License

PDF.js is developed by Mozilla and contributors, and is available under the
[Apache 2.0 license](LICENSE).
