

# diff-split

![diff-split banner](public/diff-split-banner.jpg)

`diff-split` turns one big staged monorepo diff into multiple clean PR branches.

It is intentionally boring in the best way: no GitHub API coupling, no Bitbucket integration, no stack-management workflow to learn. Just local `git`.

## Why this exists

If you work in a large monorepo, this pattern is probably familiar:

- You run a codemod across many packages.
- You end up with one giant, technically-safe diff.
- One PR means slow CI, flaky reruns, and painful review.
- Stacked diffs can help, but they add ceremony and coordination overhead.

`diff-split` exists for that middle ground:

- Keep your workflow local and portable.
- Split once-staged work into reviewable, independent branches.
- Push manually when you are ready.

## Who should use this

Use `diff-split` if you:

- Work in npm/pnpm/yarn workspaces or similar monorepo layouts.
- Regularly create broad-but-safe code changes (codemods, refactors, API migrations).
- Want smaller PRs without adopting a full stacked-diff workflow.
- Prefer pragmatic git commands over platform-specific automation.

Probably skip this if you:

- Mostly work in single-package repos.
- Need hosted-provider automation and metadata orchestration.
- Require highly custom PR dependency graphs.

## Design goals

- Safety first: staged changes are the source of truth.
- Replayability: runs leave local artifacts you can inspect and retry from.
- Portability: git-only workflow.
- Extensibility: split strategies are pluggable and can grow over time.

## Safety model

The tool is designed to make losing work very hard:

- Requires staged changes before doing anything.
- Stops if unstaged changes are detected.
- Writes a patch snapshot to `.diff-split/snapshots/<run-id>.patch`.
- Writes run metadata to `.diff-split/runs/<run-id>.json`.
- Uses a session branch (`diff-split/session-<run-id>`) so split commits are recoverable.

Default commit mode is `--no-verify` (because the assumption is your diff is already validated), with `--verify` available if needed.

## Install

Install from npm:

```bash
npm install -g git-diff-split
diff-split --help
```

Or run without a global install:

```bash
npx git-diff-split --help
```

The npm package is named `git-diff-split`; the installed command is `diff-split`.

### Run from source

From a clone of this repository:

```bash
npm install
npm run build
```

Run via:

```bash
node dist/index.js --help
```

## Usage

```bash
diff-split [--strategy by-package|groups-of-n|by-owner] [--group-size N] [--dry-run] [--verify] [--base-branch BRANCH]
```

Examples:

```bash
# Default strategy (one batch per changed package)
diff-split

# Two changed packages per PR branch
diff-split --strategy groups-of-n --group-size 2

# Batch by owning team (deep search for "team" in package.json)
diff-split --strategy by-owner

# Preview only, no commits/branches
diff-split --dry-run

# Run commit hooks during split commits
diff-split --verify
```

## Workflow

1. Generate a broad safe diff (codemod, migration, refactor).
2. Stage the intended changes (`git add ...`).
3. Run `diff-split` with your strategy.
4. It inspects origin/default branch + split plan.
5. It commits each batch in a protected session branch.
6. It creates fresh branches from `origin/<default-branch>` and cherry-picks each batch.
7. It prints `git push -u origin <branch>` commands for you to run manually.

## Strategies

- `by-package` (default): one PR branch per changed package.
- `groups-of-n`: combine changed packages into fixed-size groups.
- `by-owner`: group packages by discovered `team` metadata in `package.json`.

## Replay / retry

Run state is local and inspectable:

- `.diff-split/snapshots/*.patch`
- `.diff-split/runs/*.json`

If a split run needs restructuring, you can use these artifacts to understand exactly what happened and rerun safely.

## Development

```bash
npm run test
npm run lint
npm run typecheck
```

## Releasing

Add a changeset with `npm run changeset` alongside changes that should ship.
When it lands on `main`, GitHub Actions opens or updates a **Version Packages**
PR with the version bump and changelog. Merge that PR to build, validate, and
publish the CLI to npm. The Release workflow can also be run manually from
GitHub Actions on `main` to retry a failed release.

Publishing uses npm trusted publishing (OIDC), like precursor and trousers.
There is no npm token to store or rotate in GitHub.

### One-time setup

The `git-diff-split` package must exist on npm before its trusted publisher can be configured.
For the first release, run `npm ci`, `npm run validate`, and
`npm publish --access public` locally while signed into the npm account that
will own `git-diff-split`. Publishing may prompt for two-factor authentication.
Subsequent releases go through Changesets.

In the npm package settings, add a **GitHub Actions** trusted publisher:

- Organization or user: `danieldelcore`
- Repository: `diff-split`
- Workflow filename: `release.yml`
- Environment: leave blank
- Allowed actions: enable direct publishing with `npm publish`

See the [npm trusted publishing guide](https://docs.npmjs.com/trusted-publishers/).
New publisher configurations must complete their first successful publish within
two days, so configure this when the first automated release is ready.

In the repository's **Settings > Actions > General > Workflow permissions**,
enable **Allow GitHub Actions to create and approve pull requests** so Changesets
can open its version PR.
