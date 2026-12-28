---
title: 'view_primitives'
description: 'Build Rails interfaces with shadcn/ui-inspired ViewComponents that live in your own application.'
github: 'https://github.com/alec-c4/view_primitives'
tags: ['Ruby on Rails', 'ViewComponent', 'Tailwind CSS', 'Hotwire']
types: ['open-source']
order: 4
---

I like the idea behind shadcn/ui: the component code belongs to the application, so you can change it without waiting for a library release. ViewPrimitives brings that approach to Rails and ViewComponent.

The generator copies Ruby classes and ERB templates into `app/components/ui/`. You can install only the components you need, change their markup and styles, and use your existing Tailwind CSS setup.

## What you get

- Buttons, forms, navigation, dialogs, tables, calendars and other interface building blocks.
- CSS-first Tailwind 4 design tokens, optional themes and dark-mode support.
- A small view helper for rendering components, with the underlying ViewComponent classes still available.
- Generators for adding and refreshing components. Back up local customizations before updating copied files.

## Try it

Add `gem "view_primitives"` to your application's Gemfile, install dependencies and run:

```sh
bin/rails g view_primitives:install
bin/rails g view_primitives:add button alert
```

```erb
<%= ui :button, "Save changes", variant: :outline %>
<%= ui :alert, title: "Saved", description: "Your changes are ready." %>
```

This is an independent Rails adaptation inspired by [shadcn/ui](https://ui.shadcn.com/) and [shadcn-svelte](https://www.shadcn-svelte.com/). See the [component documentation](https://github.com/alec-c4/view_primitives/tree/master/docs/components) for setup and examples.
