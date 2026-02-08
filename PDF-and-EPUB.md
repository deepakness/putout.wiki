# PDF and EPUB

PutOut can automatically generate downloadable PDF and EPUB files from your Markdown chapters.

## Enabling/Disabling

Toggle format generation in `src/_data/site.js`:

```js
formats: {
  pdf: true,    // Set to false to skip PDF generation
  epub: true,   // Set to false to skip EPUB generation
},
```

## How It Works

The generation script (`scripts/generate-formats.js`) runs as part of `npm run build`:

1. Reads all Markdown files in `src/chapters/` (excluding files starting with `_`)
2. Sorts them numerically by filename prefix
3. Strips frontmatter and converts Markdown to HTML via `markdown-it`
4. Generates PDF and/or EPUB from the HTML

The script reads Markdown source directly — not the built HTML — so format output is independent of Eleventy's rendering.

### PDF Generation

- Uses **Puppeteer** to render a styled HTML document and print to PDF
- Includes a table of contents page
- Uses your configured fonts (`site.fonts.heading` and `site.fonts.body`)
- A4 format with 2.5cm margins
- Page numbers in the footer
- Output: `dist/book.pdf`

### EPUB Generation

- Uses **epub-gen-memory** to create the EPUB in memory, then writes it to disk
- Includes your cover image (if `site.coverImage` is set and the file exists)
- Uses your configured body font
- Output: `dist/book.epub`

## Requirements

### For PDF

Puppeteer requires a Chromium browser. On first run, `npm install` downloads it automatically. If you're running in a CI/CD environment, you may need to install system dependencies:

```bash
# Debian/Ubuntu
apt-get install -y chromium-browser

# Or use Puppeteer's bundled Chromium (default)
```

**Note:** PDF generation requires network access on first build to load Google Fonts.

### For EPUB

No special system requirements. The `epub-gen-memory` package handles everything in Node.js.

## Build Commands

```bash
# Generate only PDF and EPUB (skips Eleventy and Tailwind)
npm run build:formats

# Full build including formats
npm run build
```

## Troubleshooting

- **Puppeteer errors on CI**: Make sure Chromium dependencies are installed. Check [Puppeteer's troubleshooting guide](https://pptr.dev/troubleshooting).
- **Missing cover image warning**: The EPUB generator warns if `site.coverImage` doesn't point to an existing file. The EPUB will still be generated without a cover.
- **Fonts not rendering in PDF**: The PDF generator loads Google Fonts via URL. Ensure network access is available during build.
