---
title: 'action_hooks'
description: 'Receive, verify and persist incoming webhooks in Rails before handing them to background jobs.'
github: 'https://github.com/alec-c4/action_hooks'
tags: ['Ruby on Rails', 'Webhooks', 'Active Job']
types: ['open-source']
order: 9
---

Every webhook integration tends to start with the same controller: verify the request, save the payload and enqueue a job. ActionHooks extracts that plumbing into a Rails engine, leaving the interesting business logic in your application.

Incoming requests are checked against the configured signature verifier and optional IP restrictions. Accepted payloads are stored with their source and processing state before a background job receives the record ID.

![Incoming webhook flow: verify, persist, enqueue and process](/projects/action-hooks-flow.svg)

## Try it

After installing the gem, run `bin/rails g action_hooks:install` and `bin/rails db:migrate`. Define a source, a job and a real signature check. For example, a GitHub webhook:

```ruby
require "openssl"

ActionHooks.configure do |config|
  config.add_source(:github) do |source|
    source.worker = "GithubWebhookJob"
    source.verify_signature = ->(request) do
      digest = OpenSSL::HMAC.hexdigest(
        "SHA256", ENV.fetch("GITHUB_WEBHOOK_SECRET"), request.raw_post
      )
      ActiveSupport::SecurityUtils.secure_compare(
        "sha256=#{digest}", request.headers["X-Hub-Signature-256"].to_s
      )
    end
  end
end
```

Generate the job with `bin/rails g action_hooks:webhook github`. Configure its business logic and idempotency before exposing the endpoint. ActionHooks does not replace provider-specific verification, replay protection or authorization decisions.

See the [README](https://github.com/alec-c4/action_hooks) and [GitHub signature verification guide](https://docs.github.com/en/webhooks/using-webhooks/validating-webhook-deliveries).
