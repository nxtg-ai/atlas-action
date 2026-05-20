# Changelog

All notable changes to `nxtg-ai/atlas-action` are tracked here.

## [Unreleased]

## [v0.1.2] — 2026-05-20

### Changed
- Install `nxtg-atlas` directly from PyPI (`pip install --upgrade nxtg-atlas`) instead of the
  `git+https://github.com/nxtg-ai/repoatlas.git@v0.3.0` workaround. The workaround existed because
  `nxtg-atlas` v0.3.0 was held off PyPI by a Trusted Publisher OIDC config gap; that gap is now
  resolved and v0.3.0 is published.
- README: updated `atlas-version` input description to reflect the PyPI-first install path.

## [v0.1.1] — earlier
- Internal fix to install path (now superseded by v0.1.2).

## [v0.1.0]
- Initial release: portfolio health PR comments via `nxtg-atlas`.
