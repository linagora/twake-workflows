# twake-workflows

Reusable GitHub Actions workflows for Twake apps.

## build-and-publish-cozy-app.yml

Fails on any critical vulnerability in production dependencies (`yarn npm audit`), lints, tests, builds, runs BundleMon (when a `.bundlemonrc` exists) and publishes with `yarn cozyPublish` on the default branch (`master` or `main`) and version tags.

An advisory with no fix available can be ignored by its ID in `npmAuditIgnoreAdvisories` of the app's `.yarnrc.yml`.

A new push to a pull request cancels the run for the previous commit. Runs on the default branch and tags are never cancelled.

Pull request runs cache Yarn downloads. Runs on the default branch and tags never use a cache, as they can publish. The runner must have Node installed, because Corepack is enabled before `setup-node`.

Apps must use Yarn 4.

`.github/workflows/build-and-publish-cozy-app.yml` in the app:

```yaml
name: Build and publish Cozy app

on:
  pull_request:
  push:
    branches:
      - master # or main
    tags:
      - '[0-9]+.[0-9]+.[0-9]+'
      - '[0-9]+.[0-9]+.[0-9]+-beta.[0-9]+'

jobs:
  ci-cd:
    uses: linagora/twake-workflows/.github/workflows/build-and-publish-cozy-app.yml@v1
    with:
      # Only for apps publishing with --postpublish mattermost
      mattermost-channel: '{"dev":"my-app","beta":"my-app,publication","stable":"my-app,publication"}'
      # Only for apps reporting errors to Sentry
      sentry-dsn: ${{ vars.SENTRY_DSN }}
      # Defaults to ubuntu-latest
      runs-on: linagora
    secrets:
      REGISTRY_TOKEN: ${{ secrets.REGISTRY_TOKEN }}
      DOWNCLOUD_SSH_KEY: ${{ secrets.DOWNCLOUD_SSH_KEY }}
      MATTERMOST_HOOK_URL: ${{ secrets.MATTERMOST_HOOK_URL }}
```

Apps in the `linagora` organization can use `secrets: inherit` instead: it does not work across organizations.

## bundle-analysis.yml

Builds the app with [Rsdoctor](https://rsdoctor.rs) and posts one comment on the pull request comparing the bundle size with the base branch, with one row per rsbuild environment (`main`, `intents`, `services`...).

An environment for the browser that holds several entry points gets one more row per entry point, such as `web-main` for the `main` entry of a `web` environment. That row counts the assets loaded when the page opens, without the chunks loaded later.

Runs on the default branch upload the reports that pull requests are compared with. Until one has run, the comment shows the sizes without a comparison.

The app must build to `build/` with `rsbuild-config-cozy-app` 0.10.0 or later.

`.github/workflows/bundle-analysis.yml` in the app:

```yaml
name: Bundle analysis

on:
  pull_request:
  push:
    branches:
      - master # or main

jobs:
  bundle-analysis:
    uses: linagora/twake-workflows/.github/workflows/bundle-analysis.yml@v1
    # A reusable workflow cannot have more permissions than its caller
    permissions:
      contents: read
      actions: read
      pull-requests: write
      issues: write
    with:
      # Defaults to ubuntu-latest
      runs-on: linagora
```

## publish-manifest.yml

Publishes a standalone app to the registry: the archive holds only `manifest/manifest.webapp` and `manifest/icon.svg`, no code. The home and the bar open the URL held by the manifest's `client_url_flag` instead of a subdomain.

The version comes from the `vX.Y.Z` tag (or `<tag-prefix>X.Y.Z`) and must equal the one in `package.json` (or `package-json`), so the manifest carries no `version` in git (the workflow sets it, and sets `icon` to `icon.svg`). The archive goes to downcloud and the version to the `dev` channel as `X.Y.Z-dev.<commit>` unless `channel` says `beta` (`X.Y.Z-beta.<run>`) or `stable` (`X.Y.Z`). `<run>` is the run number of the app's workflow, which counts all its runs, so it only goes up.

`manifest/manifest.webapp` in the app (`client_url_flag` is the flag holding the app URL on each context):

```json
{
  "name": "Chat",
  "name_prefix": "Twake",
  "slug": "chat",
  "type": "webapp",
  "licence": "AGPL-3.0",
  "categories": ["cozy"],
  "source": "https://github.com/linagora/twake-space-chat",
  "editor": "Cozy",
  "developer": { "name": "Twake Workplace", "url": "https://twake.app" },
  "standalone": true,
  "client_url_flag": "chat.embedded-app-url",
  "permissions": {
    "banners": {
      "description": "Required by the cozy-bar to display platform messages",
      "type": "io.cozy.banners",
      "verbs": ["GET", "PUT"]
    },
    "apps": {
      "description": "Required by the cozy-bar to display the icons of the apps",
      "type": "io.cozy.apps",
      "verbs": ["GET"]
    },
    "settings": {
      "description": "Required by the cozy-bar to display storage usage",
      "type": "io.cozy.settings",
      "verbs": ["GET"]
    },
    "files": {
      "description": "Required to get shortcuts",
      "type": "io.cozy.files",
      "verbs": ["GET"],
      "selector": "name",
      "values": ["Home"]
    }
  }
}
```

`.github/workflows/publish-manifest.yml` in the app:

```yaml
name: Publish manifest

on:
  push:
    tags:
      - 'v[0-9]+.[0-9]+.[0-9]+'

jobs:
  publish:
    uses: linagora/twake-workflows/.github/workflows/publish-manifest.yml@v1
    secrets:
      REGISTRY_TOKEN: ${{ secrets.REGISTRY_TOKEN }}
      DOWNCLOUD_SSH_KEY: ${{ secrets.DOWNCLOUD_SSH_KEY }}
```

`with: channel: beta` or `stable` publishes to that channel instead of `dev`.

To publish an existing tag to beta or stable by hand, once its image is deployed, add a manual trigger and pass `tag`:

```yaml
run-name: Publish manifest ${{ inputs.tag || github.ref_name }} to ${{ inputs.channel || 'dev' }}

on:
  push:
    tags:
      - 'v[0-9]+.[0-9]+.[0-9]+'
  workflow_dispatch:
    inputs:
      tag:
        description: Release tag to publish, vX.Y.Z
        required: true
      channel:
        type: choice
        options: [beta, stable]
        required: true

jobs:
  publish:
    uses: linagora/twake-workflows/.github/workflows/publish-manifest.yml@v1
    with:
      tag: ${{ inputs.tag }}
      channel: ${{ inputs.channel || 'dev' }}
    secrets:
      REGISTRY_TOKEN: ${{ secrets.REGISTRY_TOKEN }}
      DOWNCLOUD_SSH_KEY: ${{ secrets.DOWNCLOUD_SSH_KEY }}
```

Then `gh workflow run publish-manifest.yml -f tag=v1.2.0 -f channel=beta`, and the same with `channel=stable` later. A tag push leaves both inputs empty, so it still publishes to `dev`.

In a monorepo whose tags carry a prefix, `tag-prefix` and `package-json` say where the version is:

```yaml
    with:
      tag-prefix: frontend-v
      package-json: apps/frontend/package.json
```

## Releasing

Merging to `master` ships nothing until a release is published.

1. In Releases, draft a new release.
2. Type a new tag `vX.Y.Z` created on publish from `master`. Never pick the major tag itself: with immutable releases, it could never move again.
3. Generate the release notes and publish.

`update-major-tag.yml` then moves the major tag (`v1`) to the release.

Publish a new major version (`v2.0.0`) when apps have to change their workflow: renaming a workflow file, an input, a secret or a job (it renames the check apps may require), or adding a required input.

## Adding to this repository

- Reusable workflows go directly in `.github/workflows/`.
- Pin third-party actions by commit SHA with a `# vX` comment.
