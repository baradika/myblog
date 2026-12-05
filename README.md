# myblog

Personal website and blog of **Fase Rais Baradika (b4r)** — built with [Astro](https://astro.build/).

Live: <https://baracarlo.netlify.app>

## Stack

- **Astro** with static output and MDX content
- **Spectre** theme (local `./package`) plus `astro-expressive-code` for code blocks
- **Pagefind** for static full-text search
- **Giscus** for comments
- Netlify for deployment

## Requirements

- Node.js 20+
- pnpm (the project pins `pnpm@9.15.0`)

## Getting started

```bash
pnpm install
pnpm dev       # start the dev server
pnpm build     # production build to dist/
pnpm preview   # preview the production build
```

## Content

Posts live under `src/content` and are authored in MDX. Site settings (title, Open Graph metadata, Giscus config) live in `astro.config.ts`.

## Security

See [SECURITY.md](./SECURITY.md) for how to report a vulnerability.
