# Theme and Colors

PutOut uses a CSS custom property system for theming. You pick one accent color in `site.js`, and it flows through the entire site. Dark mode is controlled by readers, not by the site owner.

## Accent Colors

Set `theme` in `src/_data/site.js` to one of these 8 options:

| Theme | Primary shade |
|-------|-------------|
| `emerald` | Green tones |
| `indigo` | Blue-purple tones |
| `rose` | Pink-red tones |
| `amber` | Warm yellow tones |
| `blue` | Pure blue tones |
| `violet` | Purple tones |
| `teal` | Blue-green tones |
| `orange` | Orange tones |

```js
// src/_data/site.js
theme: "indigo",
```

This single setting changes buttons, links, highlights, the progress bar, focus rings, and all other branded elements across the site.

## How It Works

1. **`src/_data/accentColors.js`** defines 8 color palettes, each mapping shade numbers (50–950) to RGB triplets.
2. **`base.njk`** reads the selected palette and injects CSS custom properties (`--accent-50` through `--accent-950`) into a `<style>` tag.
3. **`tailwind.config.js`** defines `accent-*` color utilities that reference these CSS variables.
4. **Templates** use Tailwind classes like `bg-accent-600`, `text-accent-400`, `ring-accent-500`, etc.

This means accent colors are never hardcoded as Tailwind color names in templates — they always go through CSS custom properties, so changing the theme in `site.js` updates everything.

## Dark Mode

Dark mode is **reader-controlled**, not configured in `site.js`. Readers toggle between three modes using the button in the footer:

- **Light** — Forces light theme
- **Dark** — Forces dark theme
- **Auto** — Follows the operating system's `prefers-color-scheme` setting

### How Dark Mode Works

1. **Tailwind config**: `darkMode: 'class'` in `tailwind.config.js`
2. **Anti-FOUC script**: A blocking `<script>` in `<head>` (inside `base.njk`) reads `localStorage` before the page paints and applies the `dark` class to `<html>`, preventing a flash of wrong colors.
3. **localStorage**: The key `darkMode` stores `"light"`, `"dark"`, or `"auto"`.
4. **Toggle**: The footer button cycles light → dark → auto and updates both `localStorage` and the `<html>` class.
5. **Styling**: Templates use Tailwind's `dark:` variant for dark-mode styles (e.g. `bg-white dark:bg-gray-900`).

### For Template Authors

When adding new components or modifying templates, use Tailwind's `dark:` variant directly:

```html
<div class="bg-white dark:bg-gray-900 text-gray-900 dark:text-gray-100">
  Content here
</div>
```

No separate theme objects or JavaScript toggles are needed — just add `dark:` variants alongside your light-mode classes.

## Global Focus Styles

Focus-visible styles use the accent color and are defined in `src/styles/tailwind.css` under `@layer base`. This ensures consistent keyboard navigation styling that matches the selected theme.
