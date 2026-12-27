---
title: 'active_record_properties'
description: 'Define type-cast settings and properties on ActiveRecord models and store them in PostgreSQL JSONB.'
github: 'https://github.com/alec-c4/active_record_properties'
tags: ['Ruby on Rails', 'ActiveRecord', 'PostgreSQL', 'JSONB']
types: ['open-source']
order: 7
---

Some settings belong to a record, but not every preference needs its own column or another table. ActiveRecordProperties provides a small DSL for declaring model-level properties and storing them in a PostgreSQL JSONB column.

Use normal Ruby accessors, with type casting and default values handled by Rails. You can keep property groups in separate JSONB columns and still query them using PostgreSQL's JSONB operators.

## Try it

Once the gem is installed, add a `properties` JSONB column with a default empty object, then define the fields you need:

```ruby
class User < ApplicationRecord
  include ActiveRecordProperties::Settable

  has_properties do
    property :theme, type: :string, default: "light"
    property :notifications, type: :boolean, default: true
  end
end

user = User.first!
user.theme = "dark"
user.save!
```

This is useful for preferences and flexible per-record settings. For heavily queried, relational or strictly constrained data, ordinary database columns and associations are still a good choice.

See the [README](https://github.com/alec-c4/active_record_properties) for migrations, dynamic defaults and multiple property groups.
