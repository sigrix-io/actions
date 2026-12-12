# Changelog

All notable changes are recorded here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

Consumers pin a commit rather than a tag, so this file is how a reviewer
decides whether a bump is worth taking. The `# vX.Y.Z` comment beside each pin
is what Dependabot rewrites; this is what says whether it matters.

## [Unreleased]

### Added

- `docs/release-tags.ruleset.json` and a section of `docs/new-repository.md`
  for it: every public repository that publishes from a `v*` tag carries
  `herald`'s `release tags` ruleset, so only an admin can create, move or
  delete a release tag. Decided on 2026-12-12 over relying on each `pypi`
  environment's rules, which a session cannot read. Verify's table names it.
- `docs/new-repository.md`: how a Sigrix public repository is set up, written
  down so the next one starts from the same place. It centres on the branch
  ruleset, because that's the one part of the setup no pull request reviews,
  and gives the `gh` commands to apply, change and verify it, plus what each
  symptom means when something is off. `docs/default-branch.ruleset.json` is
  the canonical ruleset, identical to what `sigrix-mcp` runs.
- Its Verify loop reads the org's public repositories from the API instead of
  naming four, so a repository nobody added to a list still gets checked. The
  page also covers what Verify prints for a branch with no ruleset, a
  JavaScript package's CI and npm release (`gatehouse`), and the release's fork
  guard and no-cancel rule.
- `SECURITY.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, issue forms and a
  pull request template, the community files `docs/new-repository.md` lists
  for every public repository. This one had none of its own, so it showed the
  organisation-wide defaults.
- Documentation only. Neither action changes, so consumers have nothing to
  bump for this.

### Changed

- Dependabot opens one pull request for every action update instead of one
  per action, and `docs/new-repository.md` makes that the setup for every
  public repository: the up-to-date rule in the ruleset puts every other open
  update behind each merge. Neither action changes.
- `docs/new-repository.md` turns on deleting a merged branch, the one
  repository setting beside the ruleset, and Verify reads it back: `pageant`
  and `tollhouse` went without it while the page did not say. Verify also prints
  each ruleset's target, so a tag ruleset is not read as a stacked one, and the
  page says what a hand-made branch ruleset looks like (`herald`'s) and how to
  replace it with the reviewed file, which `gh` can read straight from GitHub
  without a clone. Documentation only; neither action changes.

## [1.0.0] — 2026-09-20

First release. Consumed by `sigrix-io/sigrix-mcp`, `sigrix-io/mullion` and
`sigrix-io/postern`.

### Added

- `setup-python-project` — checks out the caller, installs a Python, and
  pip-installs the project. A consuming job is one `uses:` line carrying no
  upstream pin of its own.
  - `checkout: false` for a caller that has already checked out, because it
    needs options this action does not expose or because it is this repository
    testing its own actions.
  - `install: ""` skips the install, for a repository with a Python script and
    no installable package at its root. Found by wiring the third consumer:
    postern's link checker is standard library only, and `pip install` with no
    arguments is an error rather than a no-op.
- `verify-published-package` — installs a release from PyPI by name and checks
  it is the version just published, resolved from site-packages, carrying
  `py.typed`. Its `python` output exists so a caller can assert what its own
  package claims about itself, which is not this action's business.
