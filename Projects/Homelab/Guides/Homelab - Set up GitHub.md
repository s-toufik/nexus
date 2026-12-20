---
type: guide
project: "[[Homelab]]"
tags: [guide, homelab]
updated: 2026-12-20
---

# Homelab - Set up GitHub

> Once per repository: secrets, the release bot, and the rules that protect main.

**Where:** github.com, the homelab-infra repository's settings · **All guides:** [[Homelab guides]]

## 1. Branches and the release bot
1. Create the branches `main` and `develop`.
2. Create a GitHub App with `Actions`, `Contents` and `Pull requests` set to read and write, and install it on the repository.

## 2. Secrets and variables
1. In Settings, Secrets and variables, Actions, add the secrets:

   | Secret | Value |
   |---|---|
   | `TS_POLICY_OAUTH_CLIENT_ID` | the policy client's ID |
   | `TS_POLICY_OAUTH_SECRET` | the policy client's secret |
   | `TS_TAILNET` | the tailnet's name |
   | `RELEASE_APP_PRIVATE_KEY` | the GitHub App's private key |

2. Add the variable `RELEASE_APP_CLIENT_ID` with the GitHub App's client ID.

## 3. Rules
1. In Settings, General, turn on "Allow auto-merge" and "Allow GitHub Actions to create and approve pull requests".
2. In Settings, Rules, create the ruleset "Protect main" on `main`: block deletion and force pushes, require a pull request, and require the checks `Lint and validate` and `Test the tailnet policy`.
3. Check: open a test pull request to main → both checks run.

## 4. Each app repository
1. Add the secrets of the same GitHub App, so a release tag can start the promote workflow in homelab-infra:
   - `gh secret set RELEASE_APP_CLIENT_ID -R <owner>/<app>`
   - `gh secret set RELEASE_APP_PRIVATE_KEY -R <owner>/<app> < <private-key.pem>`
2. Check: `gh secret list -R <owner>/<app>` → both names.

## If it goes wrong
- `Test the tailnet policy` fails with 401: the policy client's secret or `TS_TAILNET` is wrong.
- A deployment pull request doesn't merge itself: auto-merge isn't allowed in the repository.
- An app's "Ask for the deployment" job fails with 403: the GitHub App lacks `Actions` write, or isn't installed on homelab-infra.

## Why it works
- [[Homelab deployment]] — the workflows and what each one needs.
