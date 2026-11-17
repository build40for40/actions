# 40 for 40 actions

The CI and CD steps every [40 for 40](https://build40for40.com) repo kept copy-pasting, as four composite GitHub Actions. Fix a thing here once and every day's app gets it.

| Action | What it does |
| --- | --- |
| [`setup`](setup/action.yml) | Checks out the repo, installs Node from `.node-version` and installs dependencies. Uses pnpm when the root has a `pnpm-lock.yaml`, npm otherwise. |
| [`deploy-worker`](deploy-worker/action.yml) | Deploys a Cloudflare Worker, with its secrets in the same version as the code and D1 migrations first if you ask. Skips with a notice when the token is missing. |
| [`preview-worker`](preview-worker/action.yml) | On a pull request, uploads a preview version named after the branch and comments the link. |
| [`validate-extension`](validate-extension/action.yml) | Checks an extension's manifest, lists the packaged zips and lints the Firefox one. |

Composite actions can't read secrets, so the workflow passes them in: the Cloudflare token as an input, and the Worker's own secrets as environment variables.

## A web app with a Worker

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:

permissions:
  contents: read

concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

jobs:
  check:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      pull-requests: write
    steps:
      - uses: build40for40/actions/setup@v1
      - run: npm run check
      - run: npm run build
      - uses: build40for40/actions/preview-worker@v1
        with:
          api-token: ${{ secrets.CLOUDFLARE_API_TOKEN }}
          path: /hello/

  deploy:
    needs: check
    if: github.event_name == 'push'
    runs-on: ubuntu-latest
    concurrency:
      group: deploy
      cancel-in-progress: false
    env:
      ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
    steps:
      - uses: build40for40/actions/setup@v1
      - run: npm run build
      - uses: build40for40/actions/deploy-worker@v1
        with:
          api-token: ${{ secrets.CLOUDFLARE_API_TOKEN }}
          d1-database: hello
          secrets: |
            ANTHROPIC_API_KEY
```

Two things in there are on purpose:

- **Pull request runs cancel, deploys queue.** A newer push replaces an older check, but a deploy that has started always finishes, so a migration is never cut off halfway.
- **A missing secret is left alone.** `deploy-worker` only sends the secrets that have a value, and warns about the rest, so a deploy never blanks one that was set by hand.

## A Worker in a monorepo

```yaml
      - uses: build40for40/actions/setup@v1
        id: setup
      - run: pnpm --filter api check
      - uses: build40for40/actions/deploy-worker@v1
        with:
          api-token: ${{ secrets.CLOUDFLARE_API_TOKEN }}
          working-directory: workers/api
          package-manager: ${{ steps.setup.outputs.package-manager }}
          secrets: |
            ANTHROPIC_API_KEY
```

For an npm repo with one lockfile per package, give `setup` the same `working-directory`.

## A browser extension

```yaml
      - uses: build40for40/actions/setup@v1
      - run: npm run check
      - run: npm run extension:package
      - uses: build40for40/actions/validate-extension@v1
        with:
          firefox-package: dist/*-firefox-*.zip
```

## What a repo needs

- A `.node-version` file.
- A wrangler recent enough for `deploy --secrets-file` in its dev dependencies.
- The `CLOUDFLARE_API_TOKEN` secret, which the org shares with each repo.

## Versions

Workflows use `@v1`, a tag that moves with every compatible change. A change that breaks callers gets a `v2`.
