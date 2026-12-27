---
title: 'Inertia I18n'
description: 'Manage Rails and Inertia frontend translations from one set of YAML locale files.'
github: 'https://github.com/alec-c4/inertia_i18n'
tags: ['Ruby on Rails', 'Inertia.js', 'i18n', 'Svelte', 'React', 'Vue']
types: ['open-source']
order: 6
---

Rails uses YAML translations. A typical Inertia frontend uses i18next JSON. Maintaining both by hand is an excellent way to discover a missing translation after deployment.

Inertia I18n makes Rails locale files the source of truth and generates the JSON your frontend needs. The scanner checks translation usage in React, Svelte and Vue code, and health checks report missing, unused and inconsistent keys.

![Rails YAML generates i18next JSON; health checks compare locale files and frontend usage](/projects/inertia-i18n-flow.svg)

## Try it

Add `gem "inertia_i18n"` to the Gemfile, run `bundle install` and:

```sh
bin/rails g inertia_i18n:install
bundle exec rake inertia_i18n:convert
bundle exec rake inertia_i18n:health
```

```yaml
# config/locales/frontend/common.en.yml
en:
  greeting: 'Hello, %{name}!'
```

```json
{
  "greeting": "Hello, {{name}}!"
}
```

Watch mode regenerates translations as you edit YAML. A generated RSpec or Minitest health check can catch translation problems in CI, and the CLI supports JSON output for other tools.

See the [README](https://github.com/alec-c4/inertia_i18n) for configuration and dynamic-key handling.
