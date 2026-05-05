# atlas-action

GitHub Action that posts a portfolio-style health report on every pull request — tech stack, health grade, test coverage, and CI gate status.

Powered by [`nxtg-atlas`](https://pypi.org/project/nxtg-atlas/) · made by [NextGen AI](https://nxtg.ai).

## Quick start

Add `.github/workflows/atlas.yml` to your repo:

```yaml
name: Atlas Health
on:
  pull_request:
permissions:
  pull-requests: write
  contents: read
jobs:
  atlas:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: nxtg-ai/atlas-action@v1
```

Open a PR. You get a sticky comment with:

- Portfolio grade (A through F)
- Per-project health table
- Test file count, LOC, tech stack overview
- CI gate status (pass / fail)

## CI gate example

Fail the PR if portfolio health drops below 70%:

```yaml
- uses: nxtg-ai/atlas-action@v1
  with:
    min-health: '70'
    min-project-health: '50'
```

## Inputs

| Input | Default | Description |
|-------|---------|-------------|
| `min-health` | `0` | Fail action if portfolio health falls below this %. |
| `min-project-health` | `0` | Fail action if any single project falls below this %. |
| `python-version` | `3.11` | Python runtime used to install and run the atlas CLI. |
| `atlas-version` | `latest` | `latest` installs from the `nxtg-ai/repoatlas` git tag `v0.3.0`. Pass a PyPI version (`0.3.0`) once it lands on [PyPI](https://pypi.org/project/nxtg-atlas/), or a `git+...` install spec to pin a fork. |
| `comment` | `true` | Set `false` for CI-gate-only mode (no PR comment). |
| `github-token` | `${{ github.token }}` | Token used to post PR comments. |

## Outputs

| Output | Description |
|--------|-------------|
| `status` | `pass` or `fail`. |
| `health` | Portfolio health percentage (0–100). |
| `grade` | Portfolio grade letter (A, B+, B, C, D, F). |

## Permissions

The default `GITHUB_TOKEN` needs:

- `pull-requests: write` — to post and update the sticky PR comment.
- `contents: read` — to read the repo for scanning.

## How it works

The action:

1. Sets up Python and installs the [`nxtg-atlas`](https://pypi.org/project/nxtg-atlas/) CLI.
2. Bootstraps a single-project portfolio inside the runner: `atlas init && atlas add .`.
3. Runs `atlas ci --format json` to produce a structured report.
4. Renders the report into a markdown PR comment via [`marocchino/sticky-pull-request-comment@v2`](https://github.com/marocchino/sticky-pull-request-comment) so each push edits the same comment instead of stacking.
5. Exits non-zero if any health threshold is violated.

## Versioning

`v1` is a moving major-version tag. Pin a specific release with e.g. `nxtg-ai/atlas-action@v1.0.0` for reproducibility.

## License

MIT — see [LICENSE](./LICENSE).
