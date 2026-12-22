---
title: 'active-link-to'
description: 'Framework-independent active navigation matching for JavaScript, inspired by the active_link_to gem for Ruby on Rails.'
link: 'https://www.npmjs.com/package/active-link-to'
github: 'https://github.com/alec-c4/active-link-to'
tags: ['JavaScript', 'TypeScript', 'Navigation']
types: ['open-source']
order: 11
---

active-link-to tells whether a navigation link points to the current page. It works with any framework and router: you pass the current URL, it answers `true` or `false`.

1. **Three matching modes** - `inclusive` (the default) also matches nested pages, `exclusive` matches only the page itself, `exact` compares the query string too
2. **Safe input** - relative targets resolve against the current URL; links to other origins or non-HTTP(S) schemes are never active, and empty or malformed input returns `false`
3. **No dependencies** - plain ESM with TypeScript declarations, no access to `window` or the DOM; runs in browsers, Node and Bun

## Example

```bash
npm install active-link-to
```

```js
import { isActiveLink } from 'active-link-to';

isActiveLink('/admin/users/42/edit?q=alex', '/admin/users'); // true
isActiveLink('/admin/users', '/admin', 'exclusive'); // false
isActiveLink('/users?role=admin', '/users?role=admin', 'exact'); // true
```

An unknown mode throws a `RangeError` with the code `ERR_ACTIVE_LINK_MODE`.
