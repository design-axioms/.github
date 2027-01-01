# Setting Up `design-axioms-release-bot` (Org GitHub App)

## Why

Pull requests opened or updated by `peter-evans/create-pull-request` using the default `GITHUB_TOKEN` do not trigger `pull_request` GitHub Actions workflows (GitHub's anti-recursion guard). On protected `main` branches with required status checks, those `Prepare Release` PRs remain `BLOCKED` until someone manually closes and reopens them.

Minting a short-lived installation token from an org-owned GitHub App fixes this permanently without weakening branch protection or bypassing required checks.

## One-Time Setup (5 Minutes)

1. **Create the GitHub App** under the `design-axioms` organization:
   - Open `https://github.com/organizations/design-axioms/settings/apps/new`
   - **GitHub App name:** `design-axioms-release-bot`
   - **Homepage URL:** `https://axioms.design/`
   - **Webhook:** uncheck **Active** (not needed)
   - **Repository permissions:**
     - **Contents:** `Read and write`
     - **Pull requests:** `Read and write`
     - **Issues:** `Read-only` (lets `release-plan` read PR labels)
   - **Where can this GitHub App be installed?** `Only on this account`
   - Click **Create GitHub App**.

2. **Record the App ID and generate a private key:**
   - Note the numeric **App ID** at the top of the app's General page.
   - Scroll to **Private keys** and click **Generate a private key** (downloads a `.pem` file).

3. **Install the App on `design-axioms`:**
   - Click **Install App** in the left sidebar → install on `design-axioms` (**All repositories** or the published package repos).

4. **Store two Organization Actions secrets on `design-axioms`:**
   - Open `https://github.com/organizations/design-axioms/settings/secrets/actions`
   - Create `RELEASE_BOT_APP_ID` = `<numeric App ID>`
   - Create `RELEASE_BOT_PRIVATE_KEY` = `<full contents of the downloaded .pem file>`
   - Repository access: **All repositories** (or public repositories in `design-axioms`).

5. **Done — zero per-repo workflow changes needed:**
   Every repository calling `design-axioms/.github/.github/workflows/release-plan-prepare.yml` with `secrets: inherit` automatically switches from `GITHUB_TOKEN` to the minted installation token on the very next `Plan Release` run, triggering native `pull_request` CI on `Prepare Release` PRs.
