# tally

A metadata-only registry of a repository's API keys: one `.tally.yaml` at the root recording owner, location, limit and
expiry for every key. A scheduled job files issues for the keys that are expiring, that no workflow declares, or that
are missing facts. The CLI is the primary surface, and agents are a primary user of it, so JSON output and exit codes
matter as much as the prose.

## Commands

- `bun install --frozen-lockfile`, then `bun run gate`: biome, tsc, tests, the changelog check and `validate` on this
  repository's `.tally.yaml`.
- `bun run gate:changed`: the same, linting only files changed against `origin/main` and running the tests they reach.
- A change to behaviour needs a `CHANGELOG.md` entry under `[Unreleased]`; the changelog script turns it into release
  notes. CI also runs actionlint, zizmor and gitleaks.
- `python3 scripts/wordmark.py` regenerates the wordmarks the README shows from `assets/logo.svg`.
- Release: a PR sets `version` in `package.json` and renames `[Unreleased]` to `## [X.Y.Z] - YYYY-MM-DD` with a fresh
  `[Unreleased]` above it. After it merges, `git tag -s vX.Y.Z` on main and push the tag; `release.yml` checks the tag against
  `package.json` and publishes the entry as the notes.

## Rules

- tally never reads, stores or sends a secret value. Every field is metadata, and the validator rejects text that
  looks like a credential. Never add a flag, prompt or log line that asks for a value.
- A store reader runs only the listings in `metadataCommands`, and a provider reader only GETs key-listing paths
  through `apiGet`, so no reader can see a value or write to a provider (`src/stores.ts`, `test/stores.test.ts`).
- No hard-coded lists of services, groups or location kinds. A new provider, team or secret store is an entry.
- No particular company, product, repository or provider in code or docs. Examples are neutral, such as
  `example-provider` and `owner/name`.
- New checks are `Rule` functions in `src/reconcile.ts`. A rule takes every entry plus the context, returns findings and
  does not write.
- `action` findings exit 3 and get their own issue. `gap` findings share one digest, so a missing fact never looks like
  an expiring key.
- The entry `id` is unique within the file. Issue ids and `rotated` history come from it, so renaming a key renames its
  issue too.
- Commits are signed Conventional Commits.

## Standards

- `repo-standards`: the RS-* requirements every cjber and agent-labs-dev repo meets; its `audit.py` checks this repo.
