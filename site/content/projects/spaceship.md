---
title: 'Spaceship'
description: 'A blog and portfolio starter with Astro, Svelte and Tailwind CSS that keeps your content yours.'
link: 'https://spaceship-one.vercel.app'
github: 'https://github.com/alec-c4/spaceship'
tags: ['Astro', 'Svelte', 'Tailwind CSS', 'MDX']
types: ['open-source']
order: 2
---

I wanted a personal site where publishing an article feels like writing Markdown, and updating its engine doesn't mean merging my biography and posts back into a template.

Spaceship is an open-source blog and portfolio starter built with Astro, Svelte and Tailwind CSS. It separates the site content, configuration and design from the shared engine, so you can adopt improvements without replacing your own work.

## What you get

- Markdown and MDX posts, code highlighting, Mermaid diagrams, article series and translated posts.
- Search, draft and scheduled-post handling, dark mode and optional Giscus comments.
- RSS, sitemap, structured data and social previews.
- Static hosting by default, with an update workflow that preserves your `site/` directory.

The current template uses Astro 7.5, Svelte 5 and Tailwind CSS 4. The version numbers may change; the separation of content from the engine is the part I care about.

## Try it

```sh
git clone https://github.com/alec-c4/spaceship.git my-blog
cd my-blog
pnpm install
pnpm dev
```

Start editing `site/content/`, `site/config.ts` and `site/theme.css`. Check the [README](https://github.com/alec-c4/spaceship) for the supported Node and pnpm versions.

You can [see the template in action](https://spaceship-one.vercel.app/) before cloning it.
