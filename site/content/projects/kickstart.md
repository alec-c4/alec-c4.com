---
title: 'Kickstart'
description: 'Start a Rails app with your frontend, tests, CI, and development conventions already in place.'
github: 'https://github.com/alec-c4/kickstart'
tags: ['Ruby on Rails', 'Developer Tools', 'Hotwire', 'Inertia.js']
types: ['open-source']
order: 0
---

A new Rails project should start with a feature, not a week of deciding which gems to install. Kickstart is the collection of templates I use to give every new application a familiar, maintainable starting point.

Choose one of seven templates:

| Template             | Frontend                           |
| -------------------- | ---------------------------------- |
| `importmap_tailwind` | Hotwire, Import Maps, Tailwind CSS |
| `esbuild_tailwind`   | Hotwire, esbuild, Tailwind CSS     |
| `vite_tailwind`      | Hotwire, Vite, Tailwind CSS 4      |
| `inertia_svelte`     | Inertia.js, Svelte 5               |
| `inertia_react`      | Inertia.js, React                  |
| `inertia_vue`        | Inertia.js, Vue                    |
| `api`                | Rails API only                     |

## What you get

- PostgreSQL, application configuration, service objects, file uploads and encryption.
- RSpec, linting, security checks, GitHub Actions and Playwright end-to-end tests for the UI templates.
- Internationalization, Kamal deployment and the Solid Queue, Cache and Cable stack.
- Stack-specific `AGENTS.md` instructions for coding assistants and the same conventions for humans.

The point is not to enforce one frontend. It is to make the rest of the engineering decisions once and start building.

## Try it

```sh
rails new myapp -m https://raw.githubusercontent.com/alec-c4/kickstart/master/inertia_svelte.rb \
  --no-rc --skip-test --skip-system-test --database=postgresql \
  --devcontainer --skip-javascript
```

See the [README](https://github.com/alec-c4/kickstart) for prerequisites and post-creation setup. For the latest release, see [Kickstart 1.8.0](/posts/2026-12-25-kickstart-1-8-0).
