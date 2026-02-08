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

## What the PDF Looks Like

The generated PDF includes:

- **Title page** with your book title, author name, and description
- **Table of contents** listing all chapters
- **Chapter content** with page breaks between each chapter
- **Page numbers** in the footer of each page
- **Your chosen fonts** (heading and body fonts from `site.js`)

The PDF uses A4 page size with comfortable margins. It's designed to look like a proper book document, not just a printout of the website.

Output: `dist/book.pdf`

## What the EPUB Looks Like

The generated EPUB includes:

- **Cover image** (if you've set `coverImage` in `site.js`)
- **Chapters as sections**, in the same order as your website

The EPUB uses your configured body font, though note that not all e-readers support custom fonts — some may substitute their own.

Output: `dist/book.epub`

## Testing Locally

To generate the files without doing a full site build:

```bash
npm run build:formats
```

Find the files in the `dist/` folder:

- Open `dist/book.pdf` in any PDF viewer (Preview on Mac, your browser, Adobe Reader)
- Open `dist/book.epub` in Apple Books, [Calibre](https://calibre-ebook.com/), or any EPUB reader

Run a full build to generate everything together:

```bash
npm run build
```

## Limitations

- **Images** may not appear correctly in generated formats, especially large or complex images. The format generator reads your Markdown directly and converts it separately from the website
- **Tables** and **code blocks** may render differently in PDF/EPUB than on the website
- **Custom styling** from Tailwind classes in your Markdown won't carry over to generated formats
- **EPUB fonts** — Custom fonts may not display in all e-readers; some devices substitute their own fonts

If your book relies heavily on images or complex formatting, test the generated files and consider simplifying where needed.

## Requirements

### For PDF

PDF generation uses Puppeteer, which needs a Chromium browser. When you run `npm install`, it downloads Chromium automatically. No extra setup is needed for local development.

For CI/CD environments (like GitHub Actions), you may need to install system dependencies:

```bash
# Debian/Ubuntu
apt-get install -y chromium-browser
```

**Note:** The first PDF build needs internet access to load Google Fonts.

### For EPUB

No special requirements. EPUB generation works entirely in Node.js.

## Build Commands

```bash
# Generate only PDF and EPUB (skips site pages and CSS)
npm run build:formats

# Full build including formats
npm run build
```

## Troubleshooting

### Build hangs or times out

PDF generation launches a browser behind the scenes. If the build hangs, it's usually because Chromium can't start. This is most common on CI servers — make sure Chromium's system dependencies are installed. Check [Puppeteer's troubleshooting guide](https://pptr.dev/troubleshooting) for your platform.

### Large or slow PDFs

If your book has many large images, the PDF build can be slow or produce very large files. Consider optimizing images before adding them to your book.

### Missing cover image warning

If `coverImage` in `site.js` points to a file that doesn't exist, you'll see a warning during EPUB generation. The EPUB will still be created — just without a cover.

### Fonts not rendering in PDF

The PDF generator loads Google Fonts from the internet. Make sure you have network access during the build. If fonts still don't appear, restart the build — sometimes the first attempt times out.

### Running on CI servers

For GitHub Actions, add Chromium dependencies to your workflow. See [[Deployment]] for a complete GitHub Actions example.

## Related

- [[Configuration]] — Enable/disable format generation in `site.js`
- [[Chapters]] — Images and content that affect generated formats
- [[Deployment]] — CI setup for PDF generation
