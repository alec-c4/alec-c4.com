---
title: 'Rapid prototyping with pico.css or milligram.css for backend developers'
description: 'How to use pico.css or milligram.css with rails to create fast prototypes'
pubDate: 2023-05-20
slug: 2023-05-20-picocss
tags: ['frontend', 'ruby on rails']
---

Some developers don't like working on the frontend. To be honest, neither do I. Luckily for us, [Lucas Larroche](https://lucaslarroche.com/) has developed an awesome library named [pico.css](https://picocss.com/) (github: [https://github.com/picocss/pico](https://github.com/picocss/pico)). All you need is to add it to your application, and you can just focus on the backend and use basic HTML tags and helpers. Fantastic!

Well, let's try it with a new rails application.

```bash
rails new demo_app && cd demo_app
```

Then we will create a scaffold for posts ...

```bash
rails g scaffold Post title body:text
```

... and point it as a root route

```ruby
Rails.application.routes.draw do
  resources :posts
  root "posts#index"
end
```

Now, let's try to add pico.css to your application. I've generated the app with importmap, so I cannot add pico.css as an `npm` package, but if you use the `cssbundling-rails` gem, you'll have no such limitation. There are [3 ways to use pico.css with your app](https://picocss.com/docs/):

- download it from the GitHub repository and add it to your application.css file
- install from CDN
- install with NPM

I've added it via a CDN link in `app/views/layouts/application.html.erb`

```erb
<!DOCTYPE html>
<html>
  <head>
    <title>DemoApp</title>
    <meta name="viewport" content="width=device-width,initial-scale=1">
    <%= csrf_meta_tags %>
    <%= csp_meta_tag %>

    <%= stylesheet_link_tag "application", "data-turbo-track": "reload" %>
    <%= javascript_importmap_tags %>

    <!-- I've added line below -->
    <link
      rel="stylesheet"
      href="https://cdn.jsdelivr.net/npm/@picocss/pico@2/css/pico.min.css"
    >
  </head>

  <body>
    <!-- I've wrapped content/yield block in .container -->
    <div class="container">
      <%= yield %>
    </div>
  </body>
</html>
```

Pico switches between light and dark themes automatically, following the system settings. If you'd like another accent color (it's optional), Pico v2 ships every color scheme as a separate file: for example, replace `pico.min.css` with `pico.amber.min.css` in the link above (see the [version picker](https://picocss.com/docs/version-picker)).

Let's check how it looks

![The New post form styled with Pico in dark mode](./1.png)

Well, not bad, compared to the default style

![The same form with the default unstyled Rails views](./2.png)

There are some more similar frameworks, but I've chosen another one, which doesn't require special classes to create pretty output. It is [milligram](https://milligram.io/). To add it to our rails application, I've replaced pico's stylesheet with the following

```html
<!-- Google Fonts -->
<link
  rel="stylesheet"
  href="https://fonts.googleapis.com/css?family=Roboto:300,300italic,700,700italic"
/>

<!-- CSS Reset -->
<link
  rel="stylesheet"
  href="https://cdnjs.cloudflare.com/ajax/libs/normalize/8.0.1/normalize.css"
/>

<!-- Milligram CSS -->
<link
  rel="stylesheet"
  href="https://cdnjs.cloudflare.com/ajax/libs/milligram/1.4.1/milligram.css"
/>
```

as described [here](https://milligram.io/#getting-started).

Yay! Looks good!

![The New post form styled with Milligram](./3.png)

Now I have another problem - I cannot choose what I like more, but it is a topic for another post :)
