# Configuration

All site settings live in a single file: **`src/_data/site.js`**. This file is available as `site` in every template.

## Full Reference

```js
module.exports = {
  // Book details
  title: "The Art of Baking",                                   // Short title (header & browser tab)
  longTitle: "The Ultimate Guide to Becoming a Baking Master",  // Full title (homepage hero)
  author: "Chef Baker",
  description: "A comprehensive journey from novice to expert.",
  url: "https://example.com",                                    // Your site URL (no trailing slash)
  coverImage: "/assets/cover.png",                              // Cover image — remove to hide

  // Appearance
  theme: "emerald",        // See Theme and Colors page for all options

  // Fonts — any Google Fonts family name
  fonts: {
    heading: "Inter",      // Headings, nav, buttons
    body: "Inter",         // Body/prose text
  },

  // Format generation
  formats: {
    pdf: true,
    epub: true,
  },

  // Footer branding
  showBranding: true,      // Show "Built with PutOut" in footer

  // Social links
  socialLinks: [
    { platform: "twitter", url: "https://twitter.com/yourusername" },
    { platform: "github", url: "https://github.com/yourusername" },
    // { platform: "linkedin", url: "https://linkedin.com/in/yourusername" },
    // { platform: "website", url: "https://yourwebsite.com/" },
  ],
};
```

## Key Settings

### `title` / `longTitle`

- `title` appears in the header, browser tab, and meta tags.
- `longTitle` is shown on the homepage hero section. If omitted, `title` is used.

### `theme`

Selects the accent/brand color for the entire site. See [[Theme and Colors]] for the full list.

### `fonts`

Set `heading` and `body` to any [Google Fonts](https://fonts.google.com/) family name. Both `fonts.js` (builds the Google Fonts URL) and `tailwind.config.js` (sets the font-family stacks) read from `site.js`, so this is the only place you need to change fonts.

**Restart the dev server after changing fonts.**

### `coverImage`

Path to the cover image shown on the homepage. Remove or comment out this line to hide the cover image entirely.

### `formats`

Toggle PDF and/or EPUB generation. Set to `false` to skip either format during `npm run build`. See [[PDF and EPUB]] for details.

### `socialLinks`

Array of `{ platform, url }` objects. Supported platforms: `twitter`, `github`, `linkedin`, `website`. Uncomment or add lines as needed. Icons appear on the homepage.

### `showBranding`

When `true`, displays "Built with PutOut" in the footer. Set to `false` to remove it.
