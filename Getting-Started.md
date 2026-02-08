# Getting Started

## Prerequisites

- **Node.js 18** or later

## Installation

1. **Create your repository** — Click "Use this template" on the [PutOut repo](https://github.com/deepakness/putout), or fork it.

2. **Clone it locally:**

   ```bash
   git clone https://github.com/<username>/<repository>.git
   cd <repository>
   ```

3. **Install dependencies:**

   ```bash
   npm install
   ```

## Development Server

Start the dev server with live reload (Eleventy watch + Tailwind watch):

```bash
npm run start
```

This opens a local server at `http://localhost:8080/`. Changes to templates, styles, and content trigger automatic rebuilds.

## Production Build

Generate the full static site (HTML + CSS + PDF/EPUB):

```bash
npm run build
```

Output goes to `dist/`.

## Build Commands

| Command | What it does |
|---------|-------------|
| `npm run start` | Dev server with live reload |
| `npm run build` | Full production build (Eleventy + Tailwind + PDF/EPUB) |
| `npm run build:eleventy` | Build only the Eleventy site |
| `npm run build:tailwind` | Build only the Tailwind CSS (minified) |
| `npm run build:formats` | Generate PDF and EPUB files only |

## Project Structure

```
src/
├── _data/
│   ├── site.js            # Central configuration
│   ├── accentColors.js    # 8 color palettes
│   └── fonts.js           # Google Fonts URL builder
├── _includes/
│   ├── base.njk           # Root HTML layout
│   ├── homepage.njk       # Homepage layout
│   ├── chapter.njk        # Chapter page layout
│   └── chapterCard.njk    # Chapter card component
├── chapters/
│   ├── 01-chapter-one.md
│   ├── 02-chapter-two.md
│   └── _chapter-template.md  # Starter template (excluded from build)
├── scripts/
│   └── navigation.js      # Client-side JS (sidebar, progress, dark mode)
├── styles/
│   └── tailwind.css        # Tailwind entry point
├── index.njk              # Homepage
├── 404.njk                # Custom error page
├── robots.njk             # robots.txt template
└── sitemap.njk            # XML sitemap template
scripts/
└── generate-formats.js    # PDF/EPUB generation script
.eleventy.js               # Eleventy configuration
tailwind.config.js         # Tailwind configuration
netlify.toml               # Netlify deployment config
```

## Next Steps

- [[Configuration]] — Customize your site title, author, theme, and fonts
- [[Chapters]] — Add your own chapters
