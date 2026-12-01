# imtiazraqib.com

Personal website for Imtiaz Raqib: software developer and runner in Edmonton.
A single static page styled like a trail lodge journal, built with Astro and
Tailwind CSS, deployed on Netlify.

## Commands

| Command           | Action                                     |
| :---------------- | :----------------------------------------- |
| `npm install`     | Install dependencies                       |
| `npm run dev`     | Start the dev server at `localhost:4321`   |
| `npm run build`   | Build the static site to `dist/`           |
| `npm run preview` | Preview the production build locally       |

## Layout

- `src/pages/` — `index.astro` and `404.astro`
- `src/layouts/Base.astro` — head, SEO, fonts, shared chrome
- `src/components/` — one component per section
- `src/styles/global.css` — Tailwind v4 `@theme` design tokens
- `docs/handoff.md` — project context, conventions, status

Deploys to Netlify: build `npm run build`, publish `dist` (see `netlify.toml`).
