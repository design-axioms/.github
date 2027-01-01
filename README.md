# `design-axioms/.github`

Shared GitHub Actions release infrastructure for `design-axioms/*` repositories using `release-plan` and **npm OIDC Trusted Publishing** (zero long-lived npm tokens).

## Reusable Workflows

Always pin callers to a full commit SHA of this repository.

### 1. `release-plan-prepare.yml`

Opens or updates the `Prepare Release` pull request on `release-preview`:

- Triggers safely on `push: [main]`, `workflow_dispatch`, and `workflow_run: [Publish completed]` (never `pull_request_target`).
- Works for both single-package repos and pnpm monorepos (or delegates to a custom `plan-command` such as `pnpm release:plan`).
- Automatically mints a scoped installation token via `actions/create-github-app-token` when org secrets `RELEASE_BOT_APP_ID` and `RELEASE_BOT_PRIVATE_KEY` are configured (see [RELEASING-APP.md](./RELEASING-APP.md)), so `Prepare Release` PRs natively trigger `pull_request` CI on protected `main` branches without `action_required` stalls.

```yaml
name: Plan Release

on:
  push:
    branches: [main]
  workflow_dispatch:
  workflow_run:
    workflows: [Publish]
    types: [completed]

permissions: {}

concurrency:
  group: plan-release
  cancel-in-progress: false

jobs:
  plan:
    uses: design-axioms/.github/.github/workflows/release-plan-prepare.yml@<COMMIT_SHA>
    permissions:
      contents: write
      pull-requests: write
      issues: read
      actions: write
    with:
      node-version-file: .node-version
      ci-workflow: ci.yml
    secrets: inherit
```

### 2. `release-plan-publish.yml`

Validates and publishes the release planned in `.release-plan.json` via npm OIDC Trusted Publishing with SLSA v1 provenance:

- **npm OIDC caller rule:** npm validates the **calling** workflow filename (`publish.yml` in the package repo), and `id-token: write` must be declared on both caller and callee.
- Intentionally omits `registry-url` on `actions/setup-node` so no placeholder `_authToken` interferes with `pnpm publish` OIDC.
- Uses `persist-credentials: false` (`release-plan` creates tags via `octokit.git.createRef`, never `git push`).
- Verifies live tarball HTTP `200` and SLSA provenance attestation on `registry.npmjs.org` after publish (handling npm's 2–8 minute CDN propagation lag).

```yaml
name: Publish

on:
  push:
    branches: [main]
    paths: [.release-plan.json]
  workflow_dispatch:

permissions:
  contents: read

concurrency:
  group: publish
  cancel-in-progress: false

jobs:
  validate:
    name: Validate
    uses: ./.github/workflows/ci.yml

  publish:
    name: Publish to npm
    needs: validate
    uses: design-axioms/.github/.github/workflows/release-plan-publish.yml@<COMMIT_SHA>
    permissions:
      contents: write
      id-token: write
      attestations: write
    with:
      node-version-file: .node-version
```

## Bootstrapping a New Scoped Package

Use [`scripts/bootstrap-npm-oidc.sh`](./scripts/bootstrap-npm-oidc.sh) (pnpm-first, isolated temporary `.npmrc` targeting `https://registry.npmjs.org/` directly, auto-logout on exit):

```bash
./scripts/bootstrap-npm-oidc.sh @design-axioms/<pkg> design-axioms/<repo> --ensure-labels
```

Then immediately merge the initial `.release-plan.json` PR so `publish.yml` publishes the first real version with OIDC provenance on day 0 (newly registered npm Trusted Publishers expire after 48 hours if no OIDC publish succeeds).

## License

Apache-2.0
