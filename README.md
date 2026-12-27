# Sankardas Roy — Academic Website (Astro)

A traditional academic website with a navy-and-white visual system, built with Astro and plain CSS.

## Requirements

- Node.js 20.3.0 or newer (Node 22 LTS recommended)
- npm

## Run locally

```bash
npm install
npm run dev
```

Open the local URL printed by Astro (normally http://localhost:4321).

## Build and preview

```bash
npm run build
npm run preview
```

The generated static site is written to `dist/`.

## Deploy to GitHub Pages

1. Push this project to the `main` branch of `sankardasroy/sankardasroy.github.io`.
2. In GitHub, open **Settings → Pages**.
3. Set **Build and deployment → Source** to **GitHub Actions**.
4. The workflow in `.github/workflows/deploy.yml` builds Astro and deploys `dist/`.

The `site` setting in `astro.config.mjs` is already configured for the existing GitHub Pages address.

## Where to edit content

- `src/data/site.ts` — name, role, university, contact information, research interests, external profiles
- `src/data/publications.ts` — publication records
- `src/pages/` — page content
- `public/` — static assets such as profile photo and CV PDF
- `src/styles/global.css` — site-wide styles
