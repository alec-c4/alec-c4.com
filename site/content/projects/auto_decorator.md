---
title: 'auto_decorator'
description: 'Organize Rails model extensions as plain Ruby modules, loaded automatically by naming convention.'
github: 'https://github.com/alec-c4/auto_decorator'
tags: ['Ruby on Rails', 'ActiveRecord', 'Decorators']
types: ['open-source']
order: 8
---

Sometimes all you need is to keep presentation methods out of a growing model file. AutoDecorator discovers Ruby modules in `app/decorators/` and includes them in the matching model classes.

Unlike a presenter that wraps the object, this approach adds methods directly to the model. There's no separate object to unwrap or explicit decoration step. It follows the convention, including namespaced models, and integrates with Rails' reload cycle.

## Try it

Add `gem "auto_decorator"` to the Gemfile and create a module:

```ruby
# app/decorators/user_decorator.rb
module UserDecorator
  def full_name
    [first_name, last_name].compact.join(" ")
  end
end
```

Then call the method on a regular model instance:

```ruby
User.first!.full_name
```

This is intentionally not an isolated presenter layer. If you need different presentations of the same object or view-specific dependencies, use an explicit presenter or a ViewComponent instead.

See the [README](https://github.com/alec-c4/auto_decorator) for conventions and customization.
