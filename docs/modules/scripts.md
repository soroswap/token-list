# Scripts

**Source:** `scripts/`, `scripts/lib/`, `tests/`, `docker/`

## Purpose

Node code that validates contributed asset files (the PR gate), regenerates `tokenList.json`, keeps the trustlines wallet in sync with the list, and announces new tokens on Discord. CI calls the entry scripts directly, so a change here changes what merges and what gets published.

## Gotchas & invariants

- **Run from the repo root.** `assets/` is resolved relative to the script, but `tokenList.json` is resolved against the CWD in every entry script.
- **`yarn verify` fails a PR that changes nothing.** With `GITHUB_EVENT_NAME=pull_request` and `GITHUB_ACTIONS` set, `shouldFailPullRequest` exits 1 when there is no new or changed asset. Locally it is inert unless you use `scripts/test-pr-verify.sh`.
- **What the gate checks depends on `issuer` and on what changed** (`verifyAssets`):
  - No `issuer`: schema only, nothing on-chain.
  - New asset with an `issuer`: issuer `home_domain` equals `domain`, `Asset(code, issuer).contractId(PUBLIC)` equals `contract`, Horizon has records for code+issuer, and `icon` answers 200 with an `image/*` content type.
  - Edited asset with an `issuer`: the same, except the domain check runs only when the `domain` key itself changed, so a token whose issuer moved domains isn't blocked on an icon or name edit.
  - Unchanged assets are skipped entirely.
- **A Horizon failure reads as a failed check, not a crash.** `createHorizonClient` retries 429, 5xx and requests with no response up to 3 times, then returns `null`; the gate then reports, for example, a domain mismatch with `expected null`.
- **Icon fetch retries are bounded on purpose.** 408, 425, 429, 5xx and network errors are retried (3 attempts, 1s then 2s backoff, through `withRetry`). A `Retry-After` above 10s fails at once instead of waiting, so CI fails fast rather than hanging. 404, 403, 410 and non-image responses fail on the first try.
- **`yarn merge` skips invalid assets instead of failing.** `mergeAssets` puts them in `invalid` and the entry script only logs them, so a bad file after merge means a silently missing token, not a red build.
- **`mergeAssets` merges, it does not replace.** Edits are applied with `Object.assign`, and `detectChangedKeys` only looks at keys present in the file, so removing a field from an asset file never removes it from the list.
- **A file missing from `assets/` is a deletion.** The merge drops any listed contract not found in the directory. A malformed file is registered before validation, so it does not read as a deletion.
- **The version bump is not semver.** `incrementVersion` rolls patch into minor and minor into major past 9, like an odometer, and caps major at 999. It bumps, and the list is re-sorted by `contract`, only when something changed.
- **`setTrustlines` never fails the build for a rejected trustline.** `submitTrustline` retries with a linearly rising fee and resolves `undefined` after the last failure, and `main()`'s `.catch` only logs, so even an error loading the wallet exits 0. The only fatal cases are a missing secret and an empty list. Assets without `code`/`issuer` are skipped.
- **The trustlines secret arrives as `argv[2]`.** Never log it or print a keypair.
- **`announceNewTokens.js` has two modes.** With `ANNOUNCE_CONTRACT` set it posts that one token from `./tokenList.json` and ignores the before/after arguments; otherwise it diffs the two lists it is given. Without `DISCORD_WEBHOOK_URL` it skips.

## Contracts with other modules

- The asset schema exists once, in `assetSchema` (`scripts/lib/assetSchema.js`). Both the gate and the merge import it; see [token-list-data.md](token-list-data.md).
- Workflows in `.github/` call the entry scripts by name and arguments; see [ci.md](ci.md).
- Horizon mainnet and `Networks.PUBLIC` are hardcoded in the entry scripts.

## Testing

`yarn test` runs `node --test tests/*.test.js`, offline. `tests/helpers.js` holds the fakes: the real USDC code, issuer and contract (so SAC derivation runs for real), a fake Horizon, a fake `fetch` and a log collector. Retry tests inject `sleep`, so no test waits. Entry scripts have no unit tests; exercise them by running them (`yarn verify` on a clean tree makes no network calls, `yarn merge` is a no-op).
