# Token list data

**Source:** `assets/`, `tokenList.json`

## Purpose

The curated set of assets Soroswap trusts. `assets/<CONTRACT>.json` is the source of truth, one file per token; `tokenList.json` is the aggregate that CI regenerates after merge and downstream consumers read. Editing these files changes what can be swapped.

## Gotchas & invariants

- **Never hand-edit `tokenList.json` in a token PR.** `yarn merge` regenerates it after merge. The one exception is removing a field from a listed asset (see below), which needs a maintainer edit.
- **The schema rejects unknown fields** (`additionalProperties: false` in `assetSchema`). A new field must be added to the schema first, or every file using it fails the gate and is silently skipped by the merge.
- **The filename must be the contract address, but nothing enforces it.** The gate and the merge both key on the `contract` field, so a mismatched filename passes CI.
- **`decimals: 7` is a convention, not a rule.** The schema allows 0 to 38, and listed assets already use other values (18, 9, 3).
- **`icon` is optional in the schema but required in practice for any asset with an `issuer`.** The gate always fetches it, and fetching `undefined` fails.
- **A bare IPFS CID is schema-legal but fails the gate.** The gate fetches `icon` as given, so use a full URL on a working gateway or on the issuer's own host. Prefer the `image` the issuer publishes in its `stellar.toml`.
- **Icons are not re-checked after merge.** The gate only fetches icons of added or edited entries, so a host that dies later goes unnoticed. To re-verify the whole list, run `yarn verify` with an empty `assets` array in `tokenList.json` (everything is then new, so every check runs), then `git checkout tokenList.json`.
- **A listed `domain` can drift from the issuer's on-chain `home_domain`.** Editing the `domain` of such an asset re-runs the domain check and fails until the file matches the chain; editing any other field does not re-check it.
- **`domain` is optional.** The domain check uses strict inequality, so an asset with an `issuer` and no `domain` passes only when the issuer has no `home_domain` set.
- **Assets without an `issuer` get no on-chain checks** (schema only) and are skipped by the trustlines script. The repo's `token-pr-security-check` skill treats such custom Soroban tokens as needing a code audit.
- **Deleting an asset file delists the token.** The merge drops any listed contract missing from `assets/`.
- **Removing a field from an asset file does not remove it from the list.** The merge applies edits on top of the existing entry. Delete and re-add the asset, or edit `tokenList.json` in a maintainer PR.
- **`assets` is re-sorted by `contract` on every regeneration**, so diffs can move unrelated entries.

## Contracts with other modules

- `tokenList.json` top-level fields (`name`, `provider`, `description`, `version`, `feedback`, `network`, `assets`) are what consumers read. `version` uses the odometer bump in `incrementVersion`, not semver; consumers only compare it for equality.
- The schema and the gate rules live in `scripts/lib/`; see [scripts.md](scripts.md).

## Testing

`tests/assetSchema.test.js` pins the schema rules, `tests/tokenList.test.js` the merge, deletion, sorting and version bump, `tests/verify.test.js` every gate check. `yarn test`, offline.
