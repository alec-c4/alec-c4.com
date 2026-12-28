---
title: 'Spaceship 1.9: a blog engine that rocks'
description: "What's new in Spaceship, the Astro template behind this blog, from 1.4 to 1.9"
pubDate: 2026-12-27
slug: 2026-12-27-spaceship-1-9
tags: ['astro', 'frontend', 'svelte', 'open source']
projects: ['spaceship']
---

This blog used to run on [AstroPaper](https://github.com/satnaing/astro-paper). I still have warm feelings for its design, but I kept running out of features, and updating the blog with the tools it offered wasn't very convenient. So I built my own template, **Spaceship**, and moved the blog to it in February.

I have never written about it here. December brought nine releases, from 1.4.0 to 1.9.0, so it's a good time to show what Spaceship is and what has changed.

- [Spaceship repository](https://github.com/alec-c4/spaceship)
- [Spaceship demo](https://spaceship-one.vercel.app)

![The home page of this blog, built with Spaceship](./home-01.png)

## What Spaceship is

Spaceship is an open source template for blogs and portfolios. It builds a static site with Astro 7, Svelte 5 and Tailwind CSS 4, with very little JavaScript on the page. Out of the box you get:

- Markdown and MDX posts, with Svelte components and Mermaid diagrams inside a post
- series with navigation between parts, drafts, and translations linked to each other
- code highlighting with line highlights and diffs, a table of contents and heading anchors
- client-side search, an RSS feed and a sitemap
- JSON-LD, canonical URLs and an Open Graph image generated for every post
- comments on GitHub Discussions through Giscus
- a projects section for your portfolio

## Try it

You need Node.js 22.23.4 or later and pnpm.

```sh
git clone https://github.com/alec-c4/spaceship.git my-blog
cd my-blog
pnpm install
pnpm dev
```

Everything you need to edit is in `site/`: posts in `site/content/posts/`, projects in `site/content/projects/`, your bio in `site/content/about/`, and settings in `site/config.ts`.

Only four settings are required: `author`, `title`, `desc` and `website`. Everything else has a default. Here's a shortened version of the config behind this blog, without the IDs:

```ts
import type { SiteConfigInput } from '@/config';

export const SITE = {
  author: 'Alexey Poimtsev',
  title: "I'm Mary Poppins, y'all!",
  desc: 'Alexey Poimtsev, geek, digital punk, entrepreneur.',
  website: 'https://alec-c4.com/',

  social: {
    github: 'https://github.com/alec-c4',
    x: 'https://x.com/alec_c4',
    telegram: 'https://t.me/alec_c4',
  },
  googleAnalyticsId: 'YOUR_ANALYTICS_ID',

  featuredPostsCount: 3,
  latestPostsCount: 3,
  homeProjects: { enabled: true, count: 4 },

  comments: {
    enabled: true,
    repo: 'alec-c4/alec-c4.com',
    repoId: 'YOUR_REPO_ID',
    category: 'General',
    categoryId: 'YOUR_CATEGORY_ID',
  },
} satisfies SiteConfigInput;
```

An invalid value stops the build and names the setting, instead of breaking a page somewhere. You can get the comment IDs from [giscus.app](https://giscus.app).

When you're ready to publish, run `pnpm build` and deploy the result to Vercel, Netlify, Cloudflare Pages or GitHub Pages.

## Your site and the engine live apart

This is the biggest change, and one of the reasons I started the project. A template is usually something you copy once and then maintain by hand forever. Since 1.4.0 the engine and your site are separate:

- everything that belongs to you lives in `site/`: settings, posts, pages, images and your own design
- the rest is the engine, and `site/engine.json` records which version of it you run

An update looks like this:

```sh
pnpm engine:update v1.9.0
git diff --cached
pnpm install
pnpm check && pnpm test && pnpm build
git commit -m "chore: update spaceship to v1.9.0"
```

The first command applies the new version to the engine files with a three-way merge, merges `package.json` key by key and never touches `site/`. If you've changed the engine yourself and your changes overlap with the update, you get conflict markers instead of lost work.

Since 1.9.0 the command fetches the engine from the Spaceship repository itself. You don't need to add Spaceship as a remote, and your repository's history shows only your own commits.

This blog is updated the same way: one command, a review and one commit. If your site runs an older version, start with the [update guide](https://github.com/alec-c4/spaceship/blob/master/docs/updating.md).

## Your own design without a fork

Create a file in `site/` and it replaces the engine's default. You can replace the home page and its layout, the header, the footer, post cards, and, since 1.5.0, the post page, the blog page and tag pages.

You don't have to start from an empty file. This command copies the default footer to `site/components/Footer.astro` for you to edit:

```sh
pnpm theme:generate footer
```

For smaller changes there are design tokens in `site/theme.css`: colors, fonts, content width, spacing, card corners and shadows.

```css
:root {
  --color-primary: #1d4ed8;
  --font-heading: 'Georgia', serif;
}
```

After an update, `pnpm theme:diff` shows how your files differ from the engine's new defaults. To go back to a default, delete your file.

## Projects, startups and posts about them

A project page can now list the posts about that project (1.8.0). Name the project in the post's frontmatter:

```yaml
projects: ['kickstart']
```

The post appears on the project page, like on the [Kickstart page](/projects/kickstart) here. A name that matches no project stops the build, so a typo doesn't go unnoticed.

Since 1.9.0 a project can also be a startup. `kind: 'startup'` puts it in its own section, and `archived: true` marks it as closed and moves it after the active ones. The [projects page](/projects) of this blog now lists the startups I launched over the years, next to my open source work.

![Startups on the projects page of this blog](./projects-01.png)

## Analytics that counts the right pages

1.7.1 fixes a bug I found on this very blog. The site moves between pages without reloading, and Google Analytics ran in a web worker through Partytown, where it didn't see those moves. As a result, it reported the first page you opened for every page after it.

Analytics now runs on the page itself, and Partytown is gone. It also no longer loads in `pnpm dev`, so your own local visits don't count.

If you used Google Analytics with an earlier version, keep this in mind when you look at old reports: visits to the pages people opened second and later are credited to the first one.

## Also new

- **Two languages.** The interface speaks English and Russian, with localized dates and reading time. Open Graph images render Cyrillic instead of boxes.
- **Updated posts.** Post pages, cards and the sitemap show `updatedDate`, and recently updated posts come first on the home page and tag pages.
- **Redirects.** `redirects` in `site/config.ts` keeps old links alive after a post or page moves.
- **Build checks.** The build stops when two posts share an address, two tags differ only in letter case, or a post was updated before it was published.
- **Accessibility.** Search works fully from the keyboard, focus is always visible, and animations respect reduced motion.

The [changelog](https://github.com/alec-c4/spaceship/blob/master/CHANGELOG.md) has the full list.

## What should come next?

I have my own list, but I'd rather build what you need. Please [open an issue](https://github.com/alec-c4/spaceship/issues) with your ideas, problems and feedback. And if you find the project useful, a star on the repo helps others find it.
