<p align="center"><img src="assets/icon.svg" alt="Untagged logo" width="160"></p>
<h1 align="center">Untagged</h1>
<p align="center"><b>A minimal, content-first personal blog built with Astro</b></p>

![Blog start page (demo posts)](assets/screenshot.png)

> [!NOTE]
> Personal project, built with AI coding agents under my supervision. Review the code carefully before you use it.

## Table of Contents

- [Overview](#overview)
- [Getting started](#getting-started)
- [Writing a post](#writing-a-post)
- [Images in posts](#images-in-posts)
- [Make it yours](#make-it-yours)
- [Structure](#structure)
- [Deploying](#deploying)
- [Automation](#automation)
- [Status](#status)
- [License](#license)

## Overview

Built with [Astro](https://astro.build).

- **Blog-focused**: Markdown posts, clean reading experience, RSS feed
- **Minimal JavaScript**: only the dark/light theme toggle and Astro hover prefetch (works completely without JS)
- **One config file**: everything personal lives in `src/consts.ts`

## Getting started

```sh
npm install
npm run dev      # local dev server at localhost:4321
npm run build    # static build into ./dist
```

## Writing a post

Run `npm run new-post -- "My title"` (creates a draft) or create a Markdown file in
`src/content/blog/` by hand (filename = URL slug):

```markdown
---
title: 'My new post'
description: 'One-sentence summary used in listings and RSS.'
pubDate: 2026-10-17
tags: ['notes']
draft: false
---

Your content here — regular Markdown.
```

Set `draft: true` to hide a post from listings and the feed while working on it.
Note: on a public repo, drafts and future-dated posts remain *public in the git
history* — they are only hidden from the rendered site and RSS.

## Images in posts

The CSP header allows images only from this site (`img-src 'self'`), so hotlink
external images will not render — always commit images to the repository.

- **Simple (no processing):** put the file in `public/images/<slug>/` and
  reference it with an absolute path: `![Alt text](/images/<slug>/photo.png)`
- **Optimized (recommended for larger images):** put the image next to the
  post file (`src/content/blog/my-photo.png`) and reference it relatively:
  `![Alt text](./my-photo.png)` — Astro automatically resizes, generates
  width/height (no layout shift) and lazy-loads it
- Screenshots are usually largest as PNG/WebP; try to keep files < ~300 KB
  (the git history grows with every KB committed)

## Make it yours

Edit `src/consts.ts` — site title, tagline, author, description and social links.
Update the production URL in `astro.config.mjs` before deploying (used by sitemap & RSS).
The about page is `src/pages/about.astro`.

## Structure

```
src/
├── consts.ts          # site configuration (name, tagline, timezone, socials)
├── content.config.ts  # blog collection schema
├── content/blog/      # your posts (Markdown)
├── layouts/           # Base layout (head, nav, footer, theme script)
├── components/        # Header, Footer, ThemeToggle, PostList, FormattedDate
├── pages/             # routes: / (post list), /blog/[...slug], /about, /404, /rss.xml
├── utils/             # post visibility/sorting and social link helpers
└── styles/global.css  # design tokens + shared styles
```

## Deploying

This site is configured for Cloudflare Workers Static Assets (`wrangler.jsonc`,
with security headers in `public/_headers` and redirects in `public/_redirects`).
The build output in `dist/` is plain static HTML/CSS/JS and can also be hosted
elsewhere (adapt headers and redirects to the target host).

## Automation

- `scheduled-rebuild.yml` runs nightly (00:17 UTC) and triggers a Cloudflare
  rebuild, so future-dated posts appear on their day.
- `link-check.yml` runs monthly (1st, 02:30 UTC), checks all links in the
  Markdown files with lychee and opens an issue if any are broken.

## Status

Personal project, built with AI coding agents under my supervision. There is
no support and no stability guarantee; review the code carefully before you
rely on it. See [LICENSE](LICENSE) for the warranty terms.

## License

[MIT](LICENSE), for the code and the posts. The vendored skill in
`.claude/skills/frontend-design/` keeps its own license (`LICENSE.txt`).
