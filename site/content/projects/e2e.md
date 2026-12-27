---
title: 'e2e'
description: 'Write Playwright-powered browser tests in Ruby, with a familiar Capybara-style DSL.'
github: 'https://github.com/alec-c4/e2e'
tags: ['Ruby', 'Ruby on Rails', 'Playwright', 'Testing']
types: ['open-source']
order: 3
---

Browser tests are useful. Spending more time waiting for the browser than writing the tests is not. E2E brings a familiar Ruby testing API to Playwright, without requiring you to write your test suite in JavaScript.

It supports RSpec and Minitest, provides automatically waiting assertions and talks to Playwright over pipes. You can use Chromium, Firefox or WebKit, and access the native Playwright page when the Ruby DSL is not enough.

## What you get

- A Rails setup generator and familiar actions such as `visit`, `fill_in` and `click_button`.
- Auto-waiting assertions, screenshots on failure and access to Playwright Inspector.
- Optional shared database connections for transactional Rails tests.
- Vite asset checks for Rails/Inertia apps.

## Try it

After installing the gem and browser binaries, run `bin/rails g e2e:install`.

```ruby
require "e2e_helper"

RSpec.describe "Sign in", type: :e2e do
  it "opens the dashboard" do
    visit "/login"
    fill_in "Email", with: "demo@example.com"
    fill_in "Password", with: "example-password"
    click_button "Sign in"

    expect(page).to have_current_path("/dashboard")
  end
end
```

This example assumes a prepared account, matching labels and routes in your app. See the [setup guide](https://github.com/alec-c4/e2e) for Rails integration and the full API.
