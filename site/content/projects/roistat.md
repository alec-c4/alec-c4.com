---
title: 'Roistat'
description: 'Work with Roistat marketing analytics, leads and call-tracking data through a Ruby API client.'
github: 'https://github.com/alec-c4/roistat'
tags: ['Ruby', 'API Client', 'Integrations', 'Ruby on Rails']
types: ['open-source']
order: 11
---

Integrating a marketing analytics service should not mean maintaining HTTP request code in every application. Roistat is a Ruby client for the Roistat REST API, with resource-specific methods for the common integration jobs.

It covers projects, leads, orders, analytics, call tracking, billing and other API families. You can use one configured client in a Rails app or create separate clients for accounts and projects.

## Try it

```ruby
require "roistat"

Roistat.configure do |config|
  config.api_key = ENV.fetch("ROISTAT_API_KEY")
  config.project = ENV.fetch("ROISTAT_PROJECT_ID")
end

client = Roistat.client
client.projects.list
client.calltracking.phone_list
```

The client sends credentials in the API header and rejects missing keys before making a request. If a new endpoint is not yet wrapped, the lower-level HTTP methods are available.

See the [README and resource API reference](https://github.com/alec-c4/roistat) for installation and specific endpoint parameters.
