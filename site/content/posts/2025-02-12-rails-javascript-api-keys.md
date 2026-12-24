---
title: 'Tip: How to pass API keys to javascript in rails apps'
description: 'How to pass API keys to javascript code in rails applications'
pubDate: 2025-02-12
slug: 2025-02-12-rails-javascript-api-keys
tags: ['ruby on rails', 'ruby', 'frontend']
---

Sometimes, you might need to pass API keys from your Rails code to JavaScript. I’ve encountered this question on various platforms, and today, I’m sharing my expertise on how to write such code.

First and foremost, I want to emphasize that these keys will be accessible to anyone who has the knowledge to open developer tools in a browser. Therefore, I strongly advise against using secret keys in such situations. However, it’s perfectly acceptable to use public keys.

Imagine we need to pass a SuperPlatform public API key from an ENV variable or from Rails credentials. If you need to access this key from any page, you can define a meta tag in your layout `app/views/layouts/application.html.erb` with

```erb
<%= tag.meta name: "superplatform-key", content: Rails.application.credentials.superplatform[:api_key] %>
```

or

```erb
<%= tag.meta name: "superplatform-key", content: ENV.fetch("SUPERPLATFORM_API_KEY") %>
```

If you need to pass this key only on specific pages, you can add a `yield` to your layout with

```erb
<%= yield :api_keys %>
```

and pass required keys using

```erb
<% content_for :api_keys do %>
  <%= tag.meta name: "superplatform-key", content: Rails.application.credentials.superplatform[:api_key] %>
<% end %>
```

Now the keys are in our page, so we can access them from JavaScript code using

```javascript
const superplatform_key = document
  .querySelector("meta[name='superplatform-key']")
  .getAttribute('content');
console.log('superplatform_key', superplatform_key);
```

Voilà!
