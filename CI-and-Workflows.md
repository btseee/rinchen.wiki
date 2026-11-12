# CI and Workflows

The repository has three GitHub Actions workflows under `.github/workflows/`: `ci.yml` (every push to `main` and every pull request), `nightly.yml` (a schedule) and `release.yml` (a version tag). This page describes their triggers, steps and uploads as the files state them, and the first measured runs.

All three run on `ubuntu-24.04` (pinned, not `ubuntu-latest`) with the same actions at the same versions: `actions/checkout@v7`, `astral-sh/setup-uv@v10.3.3`, `actions/setup-python@v7` with Python 3.14, `extractions/setup-just@v4`, and then `uv sync --frozen --group dev`. None of them uses a secret, a GPU or docker.

## ci.yml

Triggers: `push` to `main`, and every `pull_request`.

### Job gate

| Step | Command |
| --- | --- |
| Install uv, Python 3.14, just | the actions above |
| Sync dependencies | `uv sync --frozen --group dev` |
| Gate (ruff format, ruff check, mypy, fast tests) | `just gate` |
| Doctor (environment checks must all pass or skip, never fail) | `just doctor` |
| Upload coverage | `actions/upload-artifact@v7`, name `coverage`, path `coverage.xml`, `if: always()`, `if-no-files-found: ignore` |

The gate's pytest command does not ask for coverage, so no `coverage.xml` is produced and the upload step finds nothing; no coverage figure has ever been recorded.

### Job tiny

The tiny pipeline, in a job of its own so that a failing gate does not hide its report and the other way round.

| Setting or step | Value |
| --- | --- |
| `timeout-minutes` | 45 |
| `permissions` | `contents: read` |
| Sync dependencies | `uv sync --frozen --group dev` |
| Tiny pipeline | `just tiny` (that is `uv run --frozen --no-sync rinchen tiny run --profile tiny`) |
| Upload the tiny report | artifact `tiny-report` with `artifacts/tiny/report.json` and `artifacts/tiny/report.md` only, `if: always()`, `if-no-files-found: ignore` |
| Show the report on the run page | when `artifacts/tiny/report.md` exists, it is appended to `$GITHUB_STEP_SUMMARY` |

Only the two reports are uploaded because the rest of the run directory holds paths of the runner.

### The first measured runs

Measured on the GitHub runner, run `43244678285` on commit `cc0817c` (2026-11-12, recorded by the maintainers; runner image `ubuntu-24.04` version `20261101.360.1`):

| Job | Result | Facts |
| --- | --- | --- |
| `tiny` | success | the pipeline step took 3 min 19 s; `wall_time` 191.646 s; all 15 stages `ok`; all eight thresholds pass (`train_chrf` 99.3519, `parity_delta` 1.03232e-06); artifact `tiny-report` of 5,860 bytes with `report.json` and `report.md`; the summary step's `hashFiles` condition worked and the loopback server of the synthetic-data stage worked on the runner |
| `gate` | failure at collection | `FileNotFoundError` for `tests/fixtures/tiny_run/conv_eval.log`: the file matched the `*.log` rule of `.gitignore` and had never been committed |

The gate failure was fixed in commit `bfe3d20`: a negation rule `!tests/fixtures/**/*.log` in `.gitignore`, the missing file, and the guard `tests/unit/test_fixture_files_are_tracked.py`, which fails when git ignores any file under `tests/fixtures`, `tests/golden`, `configs`, `scripts`, `docker` or `.github`. A green run of the `gate` job after that fix is not recorded on this page (not verified).

The comment above the `tiny` job in `ci.yml` still says "UNMEASURED on a runner"; it predates the run above.

## nightly.yml

Triggers:

| Trigger | Meaning |
| --- | --- |
| `schedule: "17 3 * * *"` | every night at 03:17 UTC, cadence `nightly` |
| `schedule: "47 4 * * 0"` | Sundays at 04:47 UTC, cadence `weekly` (on Sunday both fire) |
| `workflow_dispatch` | by hand, with a `cadence` choice input (`nightly` or `weekly`, default `nightly`) |

One job, `maintain`, with `timeout-minutes: 150`, `permissions: contents: read`, and the cadence in an environment expression (`CADENCE`). Steps after the sync:

1. `uv run --frozen --no-sync rinchen maintain check --out-dir maintain-out --cadence "$CADENCE"` (see [Maintenance](Maintenance)).
2. `just tiny`.
3. When `maintain-out/maintain_report.md` exists, it is appended to the run page's summary (`if: always()`).

The job uploads nothing, so `maintain-out/` disappears with the runner; the job log and the summary are all that remain. The job fails when the check exits 4, which is GitHub's own notification. If the check fails, `just tiny` is skipped and the summary step still runs. A static test (`tests/unit/test_nightly_workflow.py`) keeps the file from using a secret, uploading, pushing, running `uv lock`, `uv add` or an unfrozen `uv sync`, or mentioning docker or a GPU runner. No run of this workflow on GitHub is recorded here (not verified).

## release.yml

Trigger: `push` of a tag matching `v*`. Nothing here uploads to the Hub: the upload is an operator's command from the machine that holds the model ([Evaluation and Release](Evaluation-and-Release)).

One job, `verify-and-build`, `timeout-minutes: 90`, `permissions: contents: read`:

| Step | Command |
| --- | --- |
| Sync dependencies | `uv sync --frozen --group dev` |
| Gate | `just gate` |
| Doctor | `just doctor` |
| Build the distributions | `uv build` |
| Dry run of the Hub upload over a fabricated release | `uv run pytest tests/integration/test_release_dry_run.py -q` |
| Keep the distributions | artifact `dist` with `dist/`, `if-no-files-found: error` |

No tag has been pushed, so this workflow has never run (not verified beyond reading the file).

## Running the jobs locally

The jobs are plain commands, so they can be run on a developer machine:

```bash
uv sync --frozen --group dev
just gate
just doctor
just tiny
uv run --frozen --no-sync rinchen maintain check --out-dir maintain-out --cadence nightly
```

The last command queries the package index through `uv lock --upgrade --dry-run`; add `--no-drift` to keep it offline. Never run `uv lock --upgrade` without `--dry-run` outside the upgrade procedure of [Maintenance](Maintenance).

---

Last verified against repository commit `bfe3d20`.

Numbers are toy numbers: see [Verification Log](Verification-Log).
