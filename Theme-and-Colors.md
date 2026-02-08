# Theme and Colors

PutOut lets you choose one accent color that brands your entire site. Dark mode is controlled by your readers, not by you.

## Accent Colors

Set `theme` in `src/_data/site.js` to one of these 8 options:

```js
// src/_data/site.js
theme: "indigo",
```

| Theme | Feel |
|-------|------|
| `emerald` | Fresh, natural — great for health, nature, or lifestyle topics |
| `indigo` | Professional, modern — good default for technical or business books |
| `rose` | Warm, creative — suits personal stories, design, or arts |
| `amber` | Energetic, inviting — works well for cooking, self-help, or motivational content |
| `blue` | Calm, trustworthy — classic choice for educational or reference material |
| `violet` | Bold, imaginative — fits creative writing, fantasy, or innovation topics |
| `teal` | Balanced, refreshing — nice for wellness, travel, or science |
| `orange` | Friendly, enthusiastic — great for beginner guides or community-focused books |

## How Colors Apply

Your chosen color appears across the entire site:

- Buttons and links
- The reading progress bar at the top of chapter pages
- Focus outlines when navigating with the keyboard
- Chapter labels ("Chapter 3 of 10")
- Homepage call-to-action buttons
- Hover effects and active states
- The accent border on chapter headings

In dark mode, lighter shades of your accent color are automatically used for text and interactive elements to maintain readability on dark backgrounds.

## Changing Your Color

Just change the `theme` value in `site.js` and restart the dev server:

```js
theme: "rose",
```

That's it — the entire site updates to your new color.

## Adding a Custom Color

If none of the 8 built-in colors fit your brand, you can add your own:

1. Open `src/_data/accentColors.js`
2. Copy one of the existing color blocks (e.g. `emerald`)
3. Change the name and update the RGB values for each shade (50 through 950)
4. Use your new name in `site.js`:

   ```js
   theme: "coral",
   ```

Each shade number represents a lightness level — 50 is the lightest, 950 is the darkest. You need values for: 50, 100, 200, 300, 400, 500, 600, 700, 800, 900, and 950.

To generate a palette from a single color, try the [Tailwind CSS Color Generator](https://uicolors.app/create) — paste in your brand color and it'll give you a full range of shades.

## Dark Mode

Dark mode is **reader-controlled** — there's nothing to configure in `site.js`. Your readers toggle between three modes using the button in the footer:

- **Light** — White background, dark text
- **Dark** — Dark background, light text
- **Auto** — Follows the reader's operating system preference

The reader's choice is saved and remembered between visits.

Your accent color works in both modes. In dark mode, PutOut automatically uses lighter shades for text elements and darker shades for backgrounds, so your brand color stays consistent without you having to think about it.

## Global Focus Styles

When readers navigate your site with the keyboard, focused elements show a visible outline in your accent color. This is important for [[Accessibility]] and works automatically with whatever color you choose.

## Related

- [[Configuration]] — Setting the theme in `site.js`
- [[Customization]] — Changing fonts and other visual settings
