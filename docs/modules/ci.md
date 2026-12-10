# CI and publishing

**Source:** `.github/`

## Purpose

GitHub Actions gate token PRs (`verify-new-tokens.yml`), unit-test script changes (`test.yml`), regenerate and publish `tokenList.json` after merge (`update-token-list.yml`), and re-post one Discord announcement on demand (`announce-token.yml`). What merges and what gets announced publicly is decided here.

## Gotchas & invariants

- **The publish workflow only fires on a push to `main` that touches `assets/**`.** Editing `tokenList.json` directly on `main` regenerates nothing and announces nothing.
- **The announcement baseline is `main` before the push, not the checked-out file.** A contributor fork with Actions enabled runs the same workflow and commits its own `tokenList.json` into the PR, so the merged file can already list the new token and a diff against it would announce nothing. The workflow reads `tokenList.json` at `github.event.before`; if that commit can't be read it falls back to the checked-out file with a `::warning`.
- **Only new contracts are announced.** `findNewAssets` compares membership by `contract`; edits to a listed token are never announced. To re-post a token whose announcement went out wrong, run `announce-token.yml` with its contract.
- **A failed announcement leaves the job green.** The Discord step is `continue-on-error`; `announceNewTokens.js` reports the failure as a `::warning` annotation and nothing retries it. With the webhook secret unset the script skips silently in the publish workflow, while `announce-token.yml` fails.
- **The announcement is public and built from contributor data.** Text is markdown-escaped (including `:` and `<`, so bare URLs and mentions don't render), whitespace is collapsed, and `allowed_mentions` is empty. `Domain` is shown only for tokens with an issuer, the only case where the gate checked it. An icon is routed through the `wsrv.nl` proxy as a PNG on a white circle only when its URL path ends in `.svg` (Discord drops SVG thumbnails silently); an SVG behind any other URL gets no thumbnail. `name`, `org`, `code` and the icon are still whatever the contributor wrote, and a token without an issuer passes the gate with schema checks only, so a green check does not mean it is genuine. Review before merging, not after.
- **`yarn set-trustlines` runs last and never signals a rejected trustline.** It only exits non-zero on a missing secret or an empty list; see [scripts.md](scripts.md).
- **Icon-host rate limiting can fail a legitimate token PR.** Runners share egress IPs. A 429 whose `Retry-After` is over 10s fails at once with "rate limited by the icon host" instead of waiting; re-run the job later before asking the contributor for anything.
- **The unit-test workflow is path-filtered** to `scripts/**`, `tests/**`, `package.json`, `yarn.lock` and itself, so a token PR is judged by `verify-new-tokens.yml` alone.
- **`GITHUB_ACTIONS_INTEGRATION.md` is a proposal, not the live config.** Its example workflow (older action and Node versions, manual commit, indexer sync) does not match `update-token-list.yml`, and no workflow syncs to an indexer. Read the workflow files for current behavior.

## Contracts with other modules

- Workflows call `yarn verify`, `yarn merge`, `yarn set-trustlines <secret>` and `node scripts/announceNewTokens.js <before> <after>` by name. Renaming a script or changing its arguments breaks CI.
- Secrets: `DISCORD_TOKEN_LIST_WEBHOOK` (passed to the script as `DISCORD_WEBHOOK_URL`) and `TRUSTLINES_PRIVATE_KEY`, plus the default `GITHUB_TOKEN` for the auto-commit and the PR lookup.
- `.github/PULL_REQUEST_TEMPLATE.md` is the contributor-facing half of the gate; keep it in line with what `yarn verify` checks.

## Testing

`scripts/test-pr-verify.sh` reproduces the PR gate locally (`GITHUB_EVENT_NAME=pull_request GITHUB_ACTIONS=true yarn verify`).
