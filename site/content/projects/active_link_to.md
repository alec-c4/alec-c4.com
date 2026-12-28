---
title: 'active-link-to'
description: 'One small JavaScript function for deciding whether a navigation link is active, regardless of your router.'
link: 'https://www.npmjs.com/package/active-link-to'
github: 'https://github.com/alec-c4/active-link-to'
tags: ['JavaScript', 'TypeScript', 'Navigation']
types: ['open-source']
order: 11
---

Highlighting an active link sounds trivial until nested routes, query parameters, trailing slashes and similar-looking paths get involved.

`active-link-to` is a small JavaScript utility inspired by the Ruby gem of the same name. Pass a current URL and a target; it returns a boolean. It doesn't touch the DOM, subscribe to a router or require a particular frontend framework.

## Try it

```sh
npm install active-link-to
```

```js
import { isActiveLink } from 'active-link-to';

isActiveLink('/projects/42', '/projects'); // true
isActiveLink('/projects/42', '/projects', 'exclusive'); // false
isActiveLink('/projects-old', '/projects'); // false
isActiveLink('/projects?sort=name', '/projects', 'exact'); // false
```

The three modes cover nested paths, a single path or an exact URL (including query strings and fragments). Non-HTTP(S), malformed and cross-origin targets are rejected. Pass an absolute current URL when origin matters.

No runtime dependencies, TypeScript declarations included. Use it in the browser, Node or Bun; pass the current URL reactively from your own router.

See the [README](https://github.com/alec-c4/active-link-to) for edge cases and an Inertia/Svelte example.
