# soroswap/token-list

The tokens Soroswap trusts. `assets/<CONTRACT>.json` is the source of truth, one file per token;
`tokenList.json` is generated from it and is what consumers read.

## How a token gets listed

1. A PR adds `assets/<CONTRACT>.json` and nothing else. Never hand-edit `tokenList.json` in it.
2. CI runs `yarn verify`. It checks a token on chain only when the file has an `issuer`; custom Soroban
   tokens get schema checks alone. A green check does not mean the token is genuine: use the
   `token-pr-security-check` skill and have a person review before merging.
3. The merge to `main` is the release. CI regenerates and commits `tokenList.json`, announces new
   tokens publicly on Discord, and adds trustlines to a Soroswap wallet.

Deleting an asset file delists the token. Removing a field from an asset file does not remove it from
the list; that needs a maintainer edit of `tokenList.json`.

## Who reads it

Consumers fetch `tokenList.json` raw from `main`, so its path and top-level shape are a public contract:
Soroswap's routing service refreshes it on a timer to build its token whitelist, `soroswap/core` uses it
to set trustlines, and `@soroswap/sdk` exposes its URL. The web apps keep copies (icons, token data) that
someone has to refresh by hand. Nothing is pushed to an indexer: `GITHUB_ACTIONS_INTEGRATION.md`
describes a sync that does not exist.

## Commands

Run from the repo root; the scripts look for `tokenList.json` in the current directory.

```bash
yarn                                  # Node 22.12 or newer
yarn test                             # all unit tests, offline
node --test tests/verify.test.js      # one test file
yarn verify                           # the PR gate; calls the network only for new or edited assets
bash scripts/test-pr-verify.sh        # the gate as CI runs it
```

- The "Verify new Tokens" check always fails on a PR that changes no asset (docs, scripts, CI). That is
  expected. Script PRs are judged by the "Unit Tests" workflow, which docs-only PRs do not trigger.
- `yarn set-trustlines <secret>` submits mainnet transactions. Leave it to CI.

## Code rules

- `scripts/*.js` only wire env, files and exit codes. Behavior goes in `scripts/lib/` with a test.
- The asset schema lives only in `scripts/lib/assetSchema.js`; the gate and the merge both import it.

## Module docs

`docs/modules/README.md` routes each source path to one doc. Read only the doc of the module you change.
They hold what the code can't tell you: quirks, invariants, contracts with other modules. When your
change alters one of those, rewrite that line in the same change. No file maps, changelogs or dates,
150 lines max per doc, and never business or private information (partner terms, prices, people, deals).
