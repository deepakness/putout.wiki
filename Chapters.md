# Chapters

Chapters are Markdown files in `src/chapters/`. Each file becomes a page on your site.

## Creating a Chapter

1. Copy the template:

   ```bash
   cp src/chapters/_chapter-template.md src/chapters/04-my-chapter.md
   ```

2. Edit the frontmatter and content:

   ```markdown
   ---
   title: "My Chapter Title"
   description: "A brief description of what this chapter covers."
   permalink: "/my-chapter/"
   ---

   Write your chapter content here using Markdown.

   ## Section Heading

   Regular paragraph text. You can use **bold**, *italic*, and [links](https://example.com).
   ```

## Frontmatter Fields

| Field | Required | Purpose |
|-------|----------|---------|
| `title` | Yes | Chapter title (shown in nav, cards, and page heading) |
| `description` | Yes | Brief summary (used in meta tags and chapter cards) |
| `permalink` | Yes | URL path for this chapter (e.g. `/my-chapter/`) |

## File Naming & Sort Order

Chapters **must** use a numbered prefix for correct ordering:

```
01-introduction.md
02-getting-started.md
03-advanced-topics.md
04-conclusion.md
```

Eleventy sorts the `chapters` collection numerically by the leading number in the filename. The number prefix determines the order in navigation, the homepage chapter list, and the prev/next links.

## Excluding Files

Files starting with `_` in `src/chapters/` are excluded from the build. The `_chapter-template.md` file uses this convention — it serves as a starter but doesn't appear on the site.

## Permalink

Each chapter uses Eleventy's native `permalink` frontmatter field. The value should be a URL path with leading and trailing slashes:

```yaml
permalink: "/introduction/"
```

This controls the URL directly — no computed permalink logic is involved.

## Layout

All chapters automatically use the `chapter.njk` layout (set via `src/chapters/chapters.json` directory data file). You don't need to specify `layout` in each chapter's frontmatter.

The chapter layout provides:
- Chapter label and title heading
- Prose-styled content area
- Previous/next chapter card navigation
- Mobile bottom nav bar with prev/next links and TOC button

## Supported Markdown

Chapters support all standard Markdown features:

- Headings (`## H2`, `### H3`, etc.)
- Bold, italic, strikethrough
- Links and images
- Ordered and unordered lists
- Blockquotes
- Code blocks (fenced with triple backticks)
- Tables
- Horizontal rules

## Tips

- Keep descriptions concise (1-2 sentences) — they appear on chapter cards on the homepage.
- Use descriptive permalinks that match the chapter topic.
- The chapter template (`_chapter-template.md`) is a good reference for the expected format.
