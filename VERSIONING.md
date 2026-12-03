# Versioning

## Scheme

This project uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html):
`MAJOR.MINOR.PATCH`.

While the project is in the `0.x` series:

- `MINOR` — new user-facing capability or a stack/component change
  (for example a new channel, deployment target or major integration).
- `PATCH` — fixes, configuration corrections and documentation.
- `MAJOR` — reserved for the first stable release (`1.0.0`).

The current version is declared in `CHANGELOG.md`. There is no `VERSION` file;
Chatwoot's own version stays in `lib/chatwoot/version.rb`, and the bundled GOWA
base release is recorded in the changelog.

## Branches

| Branch | Purpose |
|---|---|
| `main` | Stable, deployable state. Every commit here should start the stack. |
| `dev` | Integration branch for in-progress work. |

Work happens on `dev` (or a short-lived feature branch cut from `dev`) and is
merged into `main` when it is ready to run. `main` is never force-pushed.

## Releases

1. Update `CHANGELOG.md` (move `Unreleased` items under the new version).
2. Commit with a Conventional Commit message, e.g. `chore(release): 0.2.0`.
3. Tag: `git tag -a v0.2.0 -m "v0.2.0"`.
4. Push the branch and the tag: `git push origin main --tags`.

## Changelog rules

- One section per version, newest first.
- Groups: `Added`, `Changed`, `Fixed`, `Removed`, `Security`.
- Write for the operator: what changed, and what they must do about it
  (env var, migration, rebuild).
- Record component versions (Chatwoot, GOWA base tag) when they change.
