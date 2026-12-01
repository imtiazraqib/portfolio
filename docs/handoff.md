# Handoff: imtiazraqib.com

Personal site for Imtiaz Raqib: software developer and runner in Edmonton. One anchored page plus a 404. Rebuilt Dec 2026 from Next.js (scrapped; old code lives in git history) to a fully static Astro site on Netlify.

## Stack and versions

- Astro 7.4.x, TypeScript strict, `output: static` (default)
- Tailwind CSS 4 via `@tailwindcss/vite` (no config file; tokens in CSS `@theme`)
- `@astrojs/sitemap` (`site: https://imtiazraqib.com` in `astro.config.mjs`)
- No JS frameworks, no animation libraries. Vanilla JS only: Edmonton clock, IntersectionObserver reveals, elevation line draw.
- Deploy: `netlify.toml` -> `npm run build`, publish `dist`

## Commands

- `npm run dev` / `npm run build` / `npm run preview`
- `astro dev --background` for a persistent dev server (see AGENTS.md)

## Structure

- `src/layouts/Base.astro`: head, SEO/OG, fonts, TopBar + Footer chrome, reveal observer
- `src/pages/index.astro`, `src/pages/404.astro`
- `src/components/`: TopBar, Hero, TopoPattern, ElevationDivider, SectionHead, About, Running, Places, Now, Built, Footer
- `src/styles/global.css`: tokens + component classes
- `src/assets/portrait.jpg`: About photo. `import.meta.glob` falls back to "IR" monogram if absent.
- `public/`: favicon.svg, robots.txt, og.png (hand-made 1200x630)

## Design tokens

- paper `#FAF6EE`, ink `#1C211A`, forest `#2E4B3F`, marigold `#D97B36`, hairline `#DDD5C2`
- Fraunces (display), Archivo (body), IBM Plex Mono (eyebrows/clock/bib/stamps), Google Fonts link in Base.astro
- Edmonton clock: `America/Edmonton` IANA zone, build-time initial render to avoid CLS

## Conventions and gotchas

- **No em dashes** anywhere in copy (global rule). Verify: `grep -rn '—' dist/`
- **Marigold is accent-only**: fails AA as body text on paper. Markers, peaks, borders, hover only.
- Copy is user-supplied and effectively verbatim; do not invent facts, numbers, or achievements.
- Sentence-case headings, no buzzwords, no gradients, no glassmorphism, no emojis.
- `og:image` meta only renders if `public/og.png` exists (fs check in Base.astro).
- Git: never commit until the user verifies and explicitly approves (global rule).

## Status

- [x] Full site built, `npm run build` clean
- [x] All links audited, no em dashes in dist
- [ ] User visual verification at 360px / 1440px
- [ ] Deploy to Netlify (same site config: build `npm run build`, publish `dist`)
