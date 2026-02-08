# Deployment

PutOut generates a static site in the `dist/` directory. It can be hosted on any static hosting platform.

## Netlify (Recommended)

### One-Click Deploy

[![Deploy to Netlify](https://www.netlify.com/img/deploy/button.svg)](https://app.netlify.com/start/deploy?repository=https://github.com/deepakness/putout)

This creates a new repo in your GitHub account, connects it to Netlify, and deploys automatically.

### Manual Setup

1. Push your project to GitHub.
2. Create a new site on [Netlify](https://www.netlify.com/) and connect your GitHub repository.
3. Build settings are pre-configured in `netlify.toml`:

   ```toml
   [build]
     publish = "dist"
     command = "npm run build"
   ```

4. Netlify will automatically build and deploy on every push.

### What's Pre-Configured

The included `netlify.toml` sets up:
- **Build command**: `npm run build` (Eleventy + Tailwind + PDF/EPUB)
- **Publish directory**: `dist/`
- **404 handling**: Redirects unknown routes to `/404.html` with a 404 status

## Other Hosting Options

Since PutOut outputs a plain static site, it works anywhere that serves HTML files.

### Vercel

1. Import your GitHub repo on [Vercel](https://vercel.com/).
2. Set the build command to `npm run build` and output directory to `dist`.

### GitHub Pages

1. Add a GitHub Actions workflow to build and deploy:
   - Build command: `npm run build`
   - Deploy the `dist/` folder
2. Note: PDF generation requires Puppeteer/Chromium, which needs extra setup in GitHub Actions.

### Cloudflare Pages

1. Connect your repo on [Cloudflare Pages](https://pages.cloudflare.com/).
2. Set build command to `npm run build` and output directory to `dist`.

### Self-Hosting

Build locally and upload the `dist/` folder to any web server:

```bash
npm run build
# Upload dist/ to your server
```

## Updating the Template

If you created your site using the "Use this template" button, you can pull updates from the original repo:

```bash
# Add the template as a remote (once)
git remote add template https://github.com/deepakness/putout.git

# Fetch and merge updates
git fetch template
git merge template/main --allow-unrelated-histories

# Resolve any conflicts, then push
git add .
git commit -m "Merged updates from template"
git push origin main
```
