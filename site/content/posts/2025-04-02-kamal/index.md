---
title: 'Kamal Deployment: The Newest Form of Self-Torture'
description: 'How to configure Kamal and avoid common deployment pitfalls'
pubDate: 2025-04-02
slug: 2025-04-02-kamal
tags: ['ruby on rails', 'ruby', 'kamal', 'devops', 'docker']
---

Today I'll show you how to stop wrestling with Kamal 2 and spend your time more productively. I spent several days configuring Kamal and... I failed spectacularly. I've been using Rails for over 15 years, and yet I felt completely stupid being stuck with this piece of... art (yes, definitely art!). Thanks to my friend and colleague [Igor Aleksandrov](https://igor.works/), who helped tremendously and pointed out several issues with my configuration, I decided to write this guide to save you from making the same mistakes I did.

## Demo App

My configuration:

- Rails 8 application
- The Solid Stack trifecta - Solid Cache/Cable/Queue
- Kamal + Thruster for deployment
- Shrine for file uploads
- Extra environment (staging) for deployment

Let's start from scratch. First, I'll create a demo application that we'll deploy:

```sh
rails new super_duper_app -d sqlite3
cd super_duper_app
bundle install
rails g scaffold Post title:string body:text
```

Almost done. Let's make `posts#index` the root route and improve the views using libraries I [described earlier](/posts/2023-05-20-picocss) to make the default views look less ugly.

## Server Preparation

Let's prepare our server. You'll need to create an account on [DigitalOcean](https://m.do.co/c/cfc852e7f0e6), [Linode](https://www.linode.com/?r=163287613c0644b17ccd5aad43f40bdf9b0b0e2f), [AWS](https://aws.amazon.com), [Servers.com](https://www.servers.com), or any other similar hosting platform. I recommend creating a separate user for deployment; you can name this account `kamal`, `deploy`, or even `tonystark` - whatever suits your fancy. You'll also need to update packages and secure your server, but I'll skip those topics in this post. Let's update the default config and try to deploy our app.

## Default deploy.yml

```yaml
service: super_duper_app # <-- the name of your app

image: apoimtsev/super_duper_app # <-- account and image name on hub.docker.com

servers:
  web:
    - 203.0.113.10 # <-- server ip

proxy:
  ssl: true
  host: super-duper.com # <-- hostname

registry:
  username: apoimtsev # <-- registry username
  password:
    - KAMAL_REGISTRY_PASSWORD

env:
  secret:
    - RAILS_MASTER_KEY
  clear:
    SOLID_QUEUE_IN_PUMA: true

volumes:
  - 'super_duper_app_storage:/rails/storage' # <-- volume name

asset_path: /rails/public/assets

builder:
  arch: amd64
  args:
    RUBY_VERSION: <%= File.read(".ruby-version")[/(.*)/, 1] %>

ssh:
  user: deploy # <-- user on the server

aliases:
  console: app exec --interactive --reuse "bin/rails console"
  shell: app exec --interactive --reuse "bash"
  logs: app logs -f
  dbc: app exec --interactive --reuse "bin/rails dbconsole"
```

Don't pass `RAILS_MASTER_KEY` as a build argument: build arguments stay in the image history, so anyone who can pull the image can read the key. If the build needs it, use `builder.secrets`, as shown below.

When you run `kamal setup`, you'll see something like this:

![kamal setup error: Docker registry login failed with incorrect username or password](./1.png)

Something went wrong... Look, Ma - I forgot to submit `KAMAL_REGISTRY_PASSWORD`! Ok, let's fix it. First, we'll create a `.env` file with our key (you can get a new one [here](https://app.docker.com/settings/personal-access-tokens)):

```dotenv
KAMAL_REGISTRY_PASSWORD="your_secret_pass"
```

Next, let's install [dotenvx](https://dotenvx.com) or a similar tool to read and set environment variables from the `.env` file. Then let's add this line to `.kamal/secrets`:

```dotenv
KAMAL_REGISTRY_PASSWORD=$(dotenvx get KAMAL_REGISTRY_PASSWORD --quiet -f .env)
```

Then run `kamal setup` again... Looks better, but what the... oops, I forgot to `git commit`...

![kamal error showing git commit needed](./2.png)

...once again:

![kamal error showing Docker permission denied](./3.png)

Another error - we forgot to add our user `deploy` to the `docker` group. You can fix this with `sudo usermod -aG docker deploy` from the server console (reconnect afterwards so the new group applies).

![kamal setup successful](./4.png)

Looking good! Let's check our server - login and run `docker ps`:

![docker ps showing running containers](./5.png)

Our app is up and running, but our adventure isn't over yet!

![basic web page interface](./6.png)

Let me show you some useful hacks to improve your setup.

## Database Configuration

If you'd like to use PostgreSQL or another database, you'll need to update your `deploy.yml` file and add the following lines:

```diff
 env:
   secret:
     - RAILS_MASTER_KEY
+    - POSTGRES_DB
+    - POSTGRES_PORT
+    - POSTGRES_HOST
+    - POSTGRES_USER
+    - POSTGRES_PASSWORD
   clear:
     SOLID_QUEUE_IN_PUMA: true

+accessories:
+  postgres:
+    image: postgres:17
+    roles:
+      - web
+    port: "127.0.0.1:5432:5432"
+    directories:
+      - data:/var/lib/postgresql/data
+    files:
+      - db/init.sh:/docker-entrypoint-initdb.d/init.sh
+    env:
+      secret:
+        - POSTGRES_DB
+        - POSTGRES_PORT
+        - POSTGRES_HOST
+        - POSTGRES_USER
+        - POSTGRES_PASSWORD
```

Note the Postgres credentials need to be added to two places - the app's own `env.secret` (so `database.yml` can read them inside the app container) and `accessories.postgres.env.secret` (so the Postgres container creates the user and the main database on its first start). They're two separate containers with two separate environments.

The `127.0.0.1:` prefix binds the port to the server's loopback interface. With a bare `5432`, Docker publishes Postgres to the whole internet; the app doesn't need that, because it reaches the database over Kamal's Docker network.

Of course, you'll need to set up and add the ability to read secrets from the `.env` file. Update `.kamal/secrets` with the following:

```diff
# Secrets defined here are available for reference under registry/password, env/secret, builder/secrets,
# and accessories/*/env/secret in config/deploy.yml. All secrets should be pulled from either
# password manager, ENV, or a file. DO NOT ENTER RAW CREDENTIALS HERE! This file needs to be safe for git.

# Example of extracting secrets from 1password (or another compatible pw manager)
# SECRETS=$(kamal secrets fetch --adapter 1password --account your-account --from Vault/Item KAMAL_REGISTRY_PASSWORD RAILS_MASTER_KEY)
# KAMAL_REGISTRY_PASSWORD=$(kamal secrets extract KAMAL_REGISTRY_PASSWORD ${SECRETS})
# RAILS_MASTER_KEY=$(kamal secrets extract RAILS_MASTER_KEY ${SECRETS})

# Use a GITHUB_TOKEN if private repositories are needed for the image
# GITHUB_TOKEN=$(gh config get -h github.com oauth_token)

# Grab the registry password from ENV
# KAMAL_REGISTRY_PASSWORD=$KAMAL_REGISTRY_PASSWORD

# Improve security by using a password manager. Never check config/master.key into git!
RAILS_MASTER_KEY=$(cat config/master.key)

+KAMAL_REGISTRY_PASSWORD=$(dotenvx get KAMAL_REGISTRY_PASSWORD --quiet -f .env)
+POSTGRES_DB=$(dotenvx get POSTGRES_DB --quiet -f .env)
+POSTGRES_USER=$(dotenvx get POSTGRES_USER --quiet -f .env)
+POSTGRES_PASSWORD=$(dotenvx get POSTGRES_PASSWORD --quiet -f .env)
+POSTGRES_PORT=$(dotenvx get POSTGRES_PORT --quiet -f .env)
+POSTGRES_HOST=$(dotenvx get POSTGRES_HOST --quiet -f .env)
```

And configure `database.yml`:

```diff
default: &default
  adapter: postgresql
  encoding: unicode
  pool: <%= ENV.fetch("RAILS_MAX_THREADS") { 5 } %>

development:
  primary: &primary_development
    <<: *default
    database: super_duper_development
  cache:
    <<: *primary_development
    database: super_duper_development_cache
    migrations_paths: db/cache_migrate
  queue:
    <<: *primary_development
    database: super_duper_development_queue
    migrations_paths: db/queue_migrate
  cable:
    <<: *primary_development
    database: super_duper_development_cable
    migrations_paths: db/cable_migrate

test:
  <<: *default
  database: super_duper_test

+staging:
+  primary: &primary_staging
+    <<: *default
+    database: <%= ENV['POSTGRES_DB'] %>
+    username: <%= ENV['POSTGRES_USER'] %>
+    password: <%= ENV['POSTGRES_PASSWORD'] %>
+    host: <%= ENV['POSTGRES_HOST'] %>
+    port: <%= ENV['POSTGRES_PORT'] %>
+  cache:
+    <<: *primary_staging
+    database: <%= ENV['POSTGRES_DB'] %>_cache
+    migrations_paths: db/cache_migrate
+  queue:
+    <<: *primary_staging
+    database: <%= ENV['POSTGRES_DB'] %>_queue
+    migrations_paths: db/queue_migrate
+  cable:
+    <<: *primary_staging
+    database: <%= ENV['POSTGRES_DB'] %>_cable
+    migrations_paths: db/cable_migrate

production:
  primary: &primary_production
    <<: *default
    database: <%= ENV['POSTGRES_DB'] %>
    username: <%= ENV['POSTGRES_USER'] %>
    password: <%= ENV['POSTGRES_PASSWORD'] %>
    host: <%= ENV['POSTGRES_HOST'] %>
    port: <%= ENV['POSTGRES_PORT'] %>
  cache:
    <<: *primary_production
    database: <%= ENV['POSTGRES_DB'] %>_cache
    migrations_paths: db/cache_migrate
  queue:
    <<: *primary_production
    database: <%= ENV['POSTGRES_DB'] %>_queue
    migrations_paths: db/queue_migrate
  cable:
    <<: *primary_production
    database: <%= ENV['POSTGRES_DB'] %>_cable
    migrations_paths: db/cable_migrate
```

Oops, spoiler alert - I'll show you how to configure the Solid Stack and staging environment below.

One more important thing - the `db/init.sh` file. The Postgres image creates `POSTGRES_USER` and `POSTGRES_DB` by itself on the first start, but the Solid Cache, Queue and Cable databases have to be created by us:

```bash
#!/bin/bash
set -e

for suffix in cache queue cable; do
  psql -v ON_ERROR_STOP=1 --username "$POSTGRES_USER" --dbname "$POSTGRES_DB" \
    -c "CREATE DATABASE ${POSTGRES_DB}_${suffix};"
done
```

Note that it is a shell script, not an `.sql` file: Postgres runs `.sql` files as they are, without substituting environment variables.

Finally, if you don't know where to get the `POSTGRES_HOST` value - just join the service name from the `service` section and the accessory name with a hyphen. In our case, it will be `super_duper_app-postgres`.

Please note that if you'd like to use [RDS](https://aws.amazon.com/rds/)-like platforms, you don't need to add the `accessories/postgres` section to your config - all you need is to add the database URL to your config file like in the example below:

```yml
production:
  url: <%= ENV["MY_APP_DATABASE_URL"] %>
```

## Multi-Stage Environment

If you're a professional developer, not just a "slap-shit-together-and-deploy" developer, you may need to configure a staging environment. Let's make some changes to our configs.

First, create a `deploy.staging.yml` file and move some sections from `deploy.yml` as shown below:

**deploy.yml**

```diff
service: super_duper_app

image: apoimtsev/super_duper_app

-servers:
-  web:
-    - 203.0.113.10 # <-- server ip
-
-proxy:
-  ssl: true
-  host: super-duper.com # <-- hostname

registry:
  username: apoimtsev
  password:
    - KAMAL_REGISTRY_PASSWORD

-env:
-  secret:
-    - RAILS_MASTER_KEY
-  clear:
-    SOLID_QUEUE_IN_PUMA: true
-
-volumes:
-  - "super_duper_app_storage:/rails/storage" # <-- volume name

builder:
  args:
    RUBY_VERSION: <%= File.read(".ruby-version")[/(.*)/, 1] %>
  arch: amd64
  secrets:
    - RAILS_MASTER_KEY

-ssh:
-  user: deploy

aliases:
  console: app exec --interactive --reuse "bin/rails console"
  shell: app exec --interactive --reuse "bash"
  logs: app logs -f
  dbc: app exec --interactive --reuse "bin/rails dbconsole"
```

**deploy.staging.yml**

```yml
<% require "dotenv"; Dotenv.load(".env.staging") %>

env:
  clear:
    RAILS_ENV: staging
    RAILS_LOG_TO_STDOUT: true
    SOLID_QUEUE_IN_PUMA: true
  secret:
    - RAILS_MASTER_KEY

proxy:
  ssl: true
  host: <%= ENV['DOMAIN']%>
  healthcheck:
    interval: 3
    path: /up
    timeout: 3

servers:
  web:
    hosts:
      - <%= ENV['DOMAIN']%>

volumes:
  - "/root/uploads:/rails/public/uploads"

ssh:
  user: deploy

accessories:
  postgres:
    image: postgres:17
    roles:
      - web
    port: "127.0.0.1:5432:5432"
    directories:
      - data:/var/lib/postgresql/data
    files:
      - db/init.sh:/docker-entrypoint-initdb.d/init.sh
    env:
      secret:
        - POSTGRES_DB
        - POSTGRES_PORT
        - POSTGRES_USER
        - POSTGRES_PASSWORD
```

Let me point out one interesting thing:

```erb
<% require "dotenv"; Dotenv.load(".env.staging") %>
```

This line allows you to use environment variables like `<%= ENV['DOMAIN']%>`, which can be useful when you need to use Ruby code in a YAML file. Kamal 2 [no longer loads `.env` automatically](https://kamal-deploy.org/docs/upgrading/secrets-changes/#environment-variables-in-deployyml), because secrets now live in `.kamal/secrets`, so you have to load the file yourself. Don't forget to add the `dotenv` gem to your `Gemfile`.

I mentioned that I use the Solid Stack, and for a staging environment, you'll need to update the config files:

`config/cable.yml`

```diff
development:
  adapter: solid_cable
  connects_to:
    database:
      writing: cable
  polling_interval: 0.1.seconds
  message_retention: 1.day

test:
  adapter: test

production:
  adapter: solid_cable
  connects_to:
    database:
      writing: cable
  polling_interval: 0.1.seconds
  message_retention: 1.day

+staging:
+  adapter: solid_cable
+  connects_to:
+    database:
+      writing: cable
+  polling_interval: 0.1.seconds
+  message_retention: 1.day
```

`config/cache.yml`

```diff
default: &default
  store_options:
    # Cap age of oldest cache entry to fulfill retention policies
    # max_age: <%= 60.days.to_i %>
    max_size: <%= 256.megabytes %>
    namespace: <%= Rails.env %>

development:
  <<: *default

test:
  <<: *default

production:
  database: cache
  <<: *default

+staging:
+  database: cache
+  <<: *default
```

`config/queue.yml`

```diff
default: &default
  dispatchers:
    - polling_interval: 1
      batch_size: 500
  workers:
    - queues: "*"
      threads: 3
      processes: <%= ENV.fetch("JOB_CONCURRENCY", 1) %>
      polling_interval: 0.1

development:
  <<: *default

test:
  <<: *default

production:
  <<: *default

+staging:
+  <<: *default
```

Let's go back to our `deploy.staging.yml`. I'd like to point out another important line, which sets `SOLID_QUEUE_IN_PUMA` to `true`. This variable allows you to control `solid_queue` through `puma` as [described here](https://github.com/rails/solid_queue?tab=readme-ov-file#puma-plugin).

## Local Uploads with Shrine Gem

Sometimes you may need to use local uploads instead of S3-compatible storage. Personally, I prefer the [Shrine](https://shrinerb.com/) gem over others. Let's add this gem to our application:

```sh
bundle add shrine aws-sdk-s3 fastimage
# PostgreSQL:
rails generate migration add_image_data_to_posts image_data:jsonb
# or SQLite:
rails generate migration add_image_data_to_posts image_data:text
```

Next, we need to create an initializer `config/initializers/shrine.rb`:

```ruby
require "shrine"
require "shrine/storage/file_system"
require "shrine/storage/memory"
require "shrine/storage/s3"

Shrine.plugin :activerecord
Shrine.plugin :derivatives
Shrine.plugin :determine_mime_type, analyzer: :marcel
Shrine.plugin :download_endpoint, prefix: "downloads"
Shrine.plugin :instrumentation, notifications: ActiveSupport::Notifications
Shrine.plugin :pretty_location
Shrine.plugin :remove_attachment
Shrine.plugin :restore_cached_data
Shrine.plugin :store_dimensions, analyzer: :fastimage
Shrine.plugin :validation
Shrine.plugin :validation_helpers

### Storages
s3_options = {
  access_key_id: Rails.application.credentials.aws[:access_key_id],
  secret_access_key: Rails.application.credentials.aws[:secret_access_key],
  region: Rails.application.credentials.aws[:s3_region],
  bucket: Rails.application.credentials.aws[:s3_bucket]
}

Shrine.storages =
  if Rails.env.production?
    {
      cache: Shrine::Storage::S3.new(prefix: "cache", **s3_options),
      store: Shrine::Storage::S3.new(prefix: "store", **s3_options)
    }
  elsif Rails.env.test?
    {
      cache: Shrine::Storage::Memory.new,
      store: Shrine::Storage::Memory.new
    }
  else # development and staging
    {
      cache: Shrine::Storage::FileSystem.new("public", prefix: "uploads/cache"),
      store: Shrine::Storage::FileSystem.new("public", prefix: "uploads")
    }
  end
```

Don't forget to add AWS-related credentials with `bin/rails credentials:edit --environment staging`:

```yml
aws:
  access_key_id: '111'
  secret_access_key: '222'
  s3_region: '333'
  s3_bucket: '444'
```

But if you run `kamal deploy -d staging`, you'll see the following error:

![kamal deploy error with AWS credentials](./7.png)

The problem is with the `s3_options` Hash - Rails tries to build the hash, but Rails credentials in the build phase aren't available because the build phase uses the production environment instead of staging.

Let's rewrite some code in our initializer to fix it:

```diff
require "shrine"
require "shrine/storage/file_system"
require "shrine/storage/memory"
require "shrine/storage/s3"

Shrine.plugin :activerecord
Shrine.plugin :derivatives
Shrine.plugin :determine_mime_type, analyzer: :marcel
Shrine.plugin :download_endpoint, prefix: "downloads"
Shrine.plugin :instrumentation, notifications: ActiveSupport::Notifications
Shrine.plugin :pretty_location
Shrine.plugin :remove_attachment
Shrine.plugin :restore_cached_data
Shrine.plugin :store_dimensions, analyzer: :fastimage
Shrine.plugin :validation
Shrine.plugin :validation_helpers

### Storages
-s3_options = {
-  access_key_id: Rails.application.credentials.aws[:access_key_id],
-  secret_access_key: Rails.application.credentials.aws[:secret_access_key],
-  region: Rails.application.credentials.aws[:s3_region],
-  bucket: Rails.application.credentials.aws[:s3_bucket]
-}
-
-Shrine.storages =
-  if Rails.env.production?
-    {
-      cache: Shrine::Storage::S3.new(prefix: "cache", **s3_options),
-      store: Shrine::Storage::S3.new(prefix: "store", **s3_options)
-    }
-  elsif Rails.env.test?
-    {
-      cache: Shrine::Storage::Memory.new,
-      store: Shrine::Storage::Memory.new
-    }
-  else # development and staging
-    {
-      cache: Shrine::Storage::FileSystem.new("public", prefix: "uploads/cache"),
-      store: Shrine::Storage::FileSystem.new("public", prefix: "uploads")
-    }
-  end

+Shrine.storages = case
+when ENV["SECRET_KEY_BASE_DUMMY"]
+  {
+    cache: Shrine::Storage::Memory.new,
+    store: Shrine::Storage::Memory.new
+  }
+when Rails.env.test?
+  {
+    cache: Shrine::Storage::Memory.new,
+    store: Shrine::Storage::Memory.new
+  }
+when Rails.env.production?
+  s3_options = {
+    access_key_id: Rails.application.credentials.aws[:access_key_id],
+    secret_access_key: Rails.application.credentials.aws[:secret_access_key],
+    region: Rails.application.credentials.aws[:s3_region],
+    bucket: Rails.application.credentials.aws[:s3_bucket]
+  }
+  {
+    cache: Shrine::Storage::S3.new(prefix: "cache", **s3_options),
+    store: Shrine::Storage::S3.new(prefix: "store", **s3_options)
+  }
+else # development and staging
+  {
+    cache: Shrine::Storage::FileSystem.new("public", prefix: "uploads/cache"),
+    store: Shrine::Storage::FileSystem.new("public", prefix: "uploads")
+  }
+end
```

Create the `/root/uploads` folder on the server (it's the host side of the volume from `deploy.staging.yml`) and run `chown 1000:1000 /root/uploads`. Next, we need to fine-tune our `Dockerfile`. Scroll down to the bottom:

```diff
# Final stage for app image
FROM base

+RUN groupadd --system --gid 1000 rails && \
+    useradd rails --uid 1000 --gid 1000 --create-home --shell /bin/bash

# Copy built artifacts: gems, application
-COPY --from=build "${BUNDLE_PATH}" "${BUNDLE_PATH}"
-COPY --from=build /rails /rails
+COPY --from=build --chown=rails:rails "${BUNDLE_PATH}" "${BUNDLE_PATH}"
+COPY --from=build --chown=rails:rails /rails /rails

# Run and own only the runtime files as a non-root user for security
-RUN groupadd --system --gid 1000 rails && \
-    useradd rails --uid 1000 --gid 1000 --create-home --shell /bin/bash && \
-    chown -R rails:rails db log storage tmp
+USER 1000:1000

# Entrypoint prepares the database.
ENTRYPOINT ["/rails/bin/docker-entrypoint"]

# Start server via Thruster by default, this can be overwritten at runtime
EXPOSE 80
CMD ["./bin/thrust", "./bin/rails", "server"]
```

Note the `--chown` flag on `COPY` - without it, files are always copied as root regardless of any preceding `USER` instruction, so relying on `USER` alone here would leave `db`, `log`, `storage`, and `tmp` root-owned while the app runs as uid 1000. Using `--chown` at copy time also skips a separate recursive `chown -R` layer, which is slow once your `vendor/bundle` tree grows.

## Conclusion (Step-by-Step Guide)

To summarize all the steps mentioned above:

1. Create an app
2. Create the main `deploy.yml` with the following content:

```yml
service: super_duper_app

image: apoimtsev/super_duper_app

registry:
  username: apoimtsev
  password:
    - KAMAL_REGISTRY_PASSWORD

builder:
  args:
    RUBY_VERSION: <%= File.read(".ruby-version")[/(.*)/, 1] %>
  arch: amd64
  secrets:
    - RAILS_MASTER_KEY

aliases:
  console: app exec --interactive --reuse "bin/rails console"
  shell: app exec --interactive --reuse "bash"
  logs: app logs -f
  dbc: app exec --interactive --reuse "bin/rails dbconsole"
```

3. Create `deploy.staging.yml` and `deploy.production.yml` with the following content (this is the staging version; for production, change `RAILS_ENV` and load `.env.production`):

```yml
<% require "dotenv"; Dotenv.load(".env.staging") %>

env:
  clear:
    RAILS_ENV: staging
    RAILS_LOG_TO_STDOUT: true
    SOLID_QUEUE_IN_PUMA: true
  secret:
    - RAILS_MASTER_KEY
    - POSTGRES_DB
    - POSTGRES_PORT
    - POSTGRES_USER
    - POSTGRES_PASSWORD
    - POSTGRES_HOST

proxy:
  ssl: true
  host: <%= ENV['DOMAIN']%>
  healthcheck:
    interval: 3
    path: /up
    timeout: 3

servers:
  web:
    hosts:
      - <%= ENV['DOMAIN']%>

volumes:
  - "/root/uploads:/rails/public/uploads"

ssh:
  user: deploy

accessories:
  postgres:
    image: postgres:17
    roles:
      - web
    port: "127.0.0.1:5432:5432"
    directories:
      - data:/var/lib/postgresql/data
    files:
      - db/init.sh:/docker-entrypoint-initdb.d/init.sh
    env:
      secret:
        - POSTGRES_DB
        - POSTGRES_PORT
        - POSTGRES_USER
        - POSTGRES_PASSWORD
```

Note the Postgres credentials appear twice - once under the app's own `env.secret` so `database.yml` can read them inside the app container, and once under `accessories.postgres.env.secret` so the Postgres container can create the user and the main database. These are two separate containers with two separate environments; adding a secret to one does not expose it to the other.

4. Create `.env.staging` and `.env.production` with all required environment variables:

```dotenv
KAMAL_REGISTRY_PASSWORD=""
DOMAIN="staging.super-duper.com"
POSTGRES_USER='db_user'
POSTGRES_PASSWORD='superpass'
POSTGRES_DB='super_duper_staging'
POSTGRES_PORT='5432'
POSTGRES_HOST='super_duper_app-postgres'
```

5. Update `config/cable.yml`, `config/cache.yml`, and `config/queue.yml` - add staging environment
6. Update `database.yml` to add staging environment
7. Update `.kamal/secrets` to set environment variables, copy this file to `.kamal/secrets.staging`, and change `.env` to `.env.staging`
8. Create the `/root/uploads` folder on the server (unless you use S3-compatible storage) and run `chown 1000:1000 /root/uploads`
9. Create `db/init.sh`
10. Update the default `Dockerfile`
