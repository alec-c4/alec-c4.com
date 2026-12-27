# alec-c4.com

The source of [alec-c4.com](https://alec-c4.com/): posts, projects and pages by Alexey Poimtsev.

The site is built on [Spaceship](https://github.com/alec-c4/spaceship), an Astro blog engine. The site has no releases of its own: it runs the engine version recorded in `site/engine.json` and moves to a newer one with `pnpm engine:update`.

## What lives where

- `site/` is the site itself: posts in `site/content/posts`, projects in `site/content/projects`, pages, assets, `site/config.ts` and the design files. Engine updates never touch it.
- Everything else (`src/`, `scripts/`, `tests/`, `docs/` and the root configuration) is the Spaceship engine. Keep changes there small, so updates merge cleanly.

## Work on the site

```bash
pnpm install
pnpm dev                       # http://localhost:4321
pnpm check && pnpm lint && pnpm test
pnpm test:e2e
pnpm build
```

How to write posts and set up the site: [How to publish posts](https://github.com/alec-c4/spaceship/blob/master/docs/how-to-publish-posts.md) and [Configuring Spaceship](https://github.com/alec-c4/spaceship/blob/master/docs/configuring-spaceship.md) in the Spaceship repository.

## Update the engine

Read the [Spaceship changelog](https://github.com/alec-c4/spaceship/blob/master/CHANGELOG.md) first, then:

```bash
pnpm engine:update v1.9.0      # a Spaceship release; without a version: its latest master
git diff --cached              # review what changed
pnpm install
pnpm check && pnpm test && pnpm build
git commit -m "chore: update spaceship to v1.9.0"
```

The command fetches the engine from the Spaceship repository and leaves no Spaceship branches, tags or remotes here. Details: `docs/updating.md`.

## Deploy

Vercel builds and deploys `master` on every push.

## License

See `LICENSE`.
