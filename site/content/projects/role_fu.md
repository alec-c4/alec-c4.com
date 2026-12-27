---
title: 'role_fu'
description: 'Give Rails users global or resource-specific roles, with explicit assignments and permission checks.'
github: 'https://github.com/alec-c4/role_fu'
tags: ['Ruby on Rails', 'Authorization', 'Role Management']
types: ['open-source']
order: 4
---

A role such as “manager” often means nothing without knowing what the user manages. RoleFu keeps that relationship explicit, instead of hiding authorization behind a collection of magic predicates.

The gem uses a `RoleAssignment` model to connect users, roles and optional resources. Global and resource-specific roles have separate semantics by default.

## What you get

- Role grants, revocation, resource-scoped queries and cached role checks.
- Expiring assignments and metadata for who granted a role and why.
- Optional audit history and permissions down to individual fields.
- Pundit and CanCanCan adapters, plus simple guards for applications that don't need a separate policy library.

## Try it

After running the install and model generators, assign a role to a user:

```ruby
organization = Organization.first!
user = User.first!

user.grant(:manager, organization, expires_at: 1.week.from_now)
user.has_role?(:manager, organization) # true
user.has_role?(:manager)               # false, unless separately granted
```

Roles scoped to one organization are not automatically global roles. For more involved authorization, keep application policy decisions explicit; RoleFu provides the building blocks rather than guessing your business rules.

See the [setup and permission examples](https://github.com/alec-c4/role_fu).
