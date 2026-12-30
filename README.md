# reccaflames.github.io

Paweł Jóźwik’s personal site: experience, projects, and engineering notes. Built with
[Astro](https://astro.build) and live at https://reccaflames.github.io.

## Development

```sh
npm ci
npm run dev      # local dev server
npm run build    # production build in ./dist
```

Pages live in `src/pages`, and the shared layout is `src/layouts/SiteLayout.astro`.
Pushing to `main` deploys the site to GitHub Pages.
