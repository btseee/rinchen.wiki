# Maintenance

`rinchen maintain check` (D14) checks the package stack: does the environment match the lock, what newer versions exist, and do the parity tests still pass. It reports and never changes anything: nothing it runs writes `uv.lock` or `pyproject.toml`, nothing upgrades a package, and nothing asks a device question. An upgrade is an operator's procedure on a branch, described below. The full history is in [Runbook 14: maintenance](Runbook-14-Maintenance).

## The command

```bash
uv run --frozen --no-sync rinchen maintain check --out-dir OUT_DIR --cadence nightly
```

`--frozen --no-sync` matters here: a plain `uv run` locks and syncs the project first, which would repair a `pyproject.toml` that moved without `uv.lock` before the check could report it.

The check runs six steps in order, and a step never disappears from the report (what was not looked at is `skipped` with a reason):

| Step | What it does |
| --- | --- |
| `doctor` | the six CPU checks of `rinchen doctor`, in process; `D-TORCH-CUDA` is listed as `skipped` and never called |
| `lock_file` | `uv.lock` hashed and read (format version 1 only); a lock that cannot be read ends the command with exit 3 before a report is made |
| `lock_consistent` | `uv lock --check`: does the lock still satisfy `pyproject.toml` |
| `environment` | the installed distributions against the names and versions of the lock |
| `drift` | `uv lock --upgrade --dry-run`, parsed, cross-checked against the lock and classified by the pin rules; the only step that queries the package index (`--no-drift` skips it) |
| `reruns` | the parity reruns that are due at the cadence, or the ones named with `--rerun` (`--no-reruns` runs none) |

The reruns are skipped when the doctor or the environment step failed: their numbers would be about another stack.

### Common forms

These come from the runbook's worked examples; none was run for this page:

```bash
uv run --frozen --no-sync rinchen maintain check --out-dir OUT_DIR --no-drift --no-reruns
uv run --frozen --no-sync rinchen maintain check --out-dir OUT_DIR --cadence weekly --no-drift
uv run --frozen --no-sync rinchen maintain check --out-dir OUT_DIR --no-drift --rerun parity_tiny
uv run --frozen --no-sync rinchen maintain check --out-dir OUT_DIR --no-drift --rerun parity_export --export EXPORT_DIR --checkpoint CHECKPOINT_DIR --corpus CORPUS.parquet
```

The first is the preflight (doctor, lock and environment only, about 13 s recorded). The second is the weekly set without the index. The third runs one rerun. The fourth checks the parity of a real export.

### Exit codes

From `rinchen maintain check --help`:

| Code | Meaning |
| --- | --- |
| 0 | the run is `ok` or `drift` (drift is information, not a failure) |
| 4 | the run is `fail`, or `drift` with `--fail-on-drift` |
| 2 | a bad option or configuration, a file that changed after it was hashed, an output directory that is the project's or an input's or holds foreign entries |
| 3 | `pyproject.toml` or `uv.lock` missing or invalid, another stage's manifest in the output directory |
| 1 | the output cannot be written |
| 130, 143, 129 | interrupted by SIGINT, SIGTERM or SIGHUP |

## The dependency drift table

The drift step sorts every line of uv's dry run into a known class: a boilerplate line, a warning, the line `No lockfile changes detected`, or a change line (`Update`, `Add` or `Remove` with a name and versions). An unrecognised line is a failure, so a change in uv's output format turns the night red instead of being misread. Each change is cross-checked against the lock, then labelled:

- `drift`: nothing says not to take it; take it through the upgrade procedure.
- `blocked`: a pin rule names the package; run the reruns the rule `requires` first. `blocked` is information and never a failure.

The ten pin rules of `configs/maintain/maintain.yaml` (the first rule that matches wins; a pattern ending in `*` is a prefix):

| Rule | Packages | Requires |
| --- | --- | --- |
| `eole` | `eole` | `parity_tiny`, `parity_export`, `gate` |
| `ctranslate2` | `ctranslate2` | `parity_tiny`, `parity_export`, `serving_tiny` |
| `torch-family` | `torch`, `torch-*`, `torchcodec`, `triton`, `nvidia-*`, `cuda-*` | `parity_tiny`, `robustness_tiny`, `gate` |
| `sacrebleu-numpy` | `sacrebleu`, `numpy` | `numerics`, `evaluation_tiny` |
| `sentencepiece` | `sentencepiece` | `numerics`, `gate` |
| `transformers-stack` | `transformers`, `tokenizers`, `safetensors`, `sentence-transformers` | `gate` |
| `polars-arrow` | `polars`, `polars-*`, `pyarrow` | `gate` |
| `serving-stack` | `fastapi`, `starlette`, `uvicorn`, `h11` | `serving_tiny`, `gate` |
| `hub-client` | `huggingface-hub`, `datasets`, `hf-xet` | `evaluation_tiny`, `gate` |
| `vendored-wheels` | `pyonmttok`, `fasttext-wheel`, `fasttext-new` | `gate` |

(`gate` means `just gate`.)

**The blind spot.** A package pinned with `==` in `pyproject.toml` never appears in the dry run, so the rules for Eole, CTranslate2, sacrebleu, SentencePiece, torch, transformers and tokenizers fire only after a pin is loosened. Once a month an operator compares the newest release of each of the twelve exact pins with `pyproject.toml` by hand. Every `maintain_report.md` states this.

**Not measured.** The lines uv prints for a real change were never recorded: the parser's sample of an update, an add and a remove is hand-written. The first real `logs/drift.log` is meant to become a test fixture.

## The parity reruns

| Rerun | Cadence | Floor (passed tests) | What it runs |
| --- | --- | --- | --- |
| `numerics` | nightly | 1,100 | sacrebleu statistics, the bootstrap, D13's golden report and suite, the significance test, D12's metrics, and the normalisation goldens |
| `parity_tiny` | nightly | 13 | `tests/integration/test_export_parity.py`: Eole against CTranslate2 on the toy models |
| `parity_export` | nightly | none | `rinchen export parity` over an operator's export (skipped without `--export`, `--checkpoint` and `--corpus`) |
| `robustness_tiny` | weekly | 31 | D12's two gate modules |
| `evaluation_tiny` | weekly | 99 | D13's three gate modules |
| `serving_tiny` | weekly | 55 | D11's serving gate and its process tests |

A pytest rerun fails on failures or errors, fewer passed tests than its floor, more skipped than allowed, or a non-zero exit, so a selection that shrank is a failure. A floor is never lowered; a rerun cannot select a test of the maintenance check itself. Recorded: the nightly set took about 136 s on the development machine, `numerics` 1,110 passed and `parity_tiny` 13 passed.

## How to read maintain_report.md

The command writes `maintain_report.json` (schema `rinchen.maintain/1`), `maintain_report.md`, `manifest.json` (last), and local `logs/` and `junit/` directories that are never uploaded. The reports hold no timestamp, path, environment value or line of another program's output: the same observations give the same bytes.

`maintain_report.md` is rendered from the JSON alone:

1. The heading `# Maintenance check: <state> (<cadence> cadence)`. The state is `ok`, `drift` or `fail`.
2. A table of checks: one row per doctor check and one per other step, each with its state and reason. The reasons are a closed list (for example `<m> packages differ from the lock, <e> are not in it`, `uv exited with code <n>`, `not due at the nightly cadence`).
3. The drift section: the step's state, a count line (updates, adds, removes, `drift` and `blocked` rows), a table of at most 200 rows with `needs` for each rule's `requires`, and the fixed sentence about the blind spot.
4. The table of reruns: passed, failed, skipped and the reason.
5. For each failing step, a line `- What to do (<step id>): docs/runbooks/14_maintenance.md#failure-<step id>`. Those sections are on [Runbook 14: maintenance](Runbook-14-Maintenance) and summarised on [Troubleshooting](Troubleshooting).

The nightly workflow appends this file to the run page's summary ([CI and Workflows](CI-and-Workflows)).

## The upgrade procedure

In short, from the runbook, for an operator on a branch and never on `main`:

1. Make a branch for the upgrade. Read the last `maintain_report.md` and pick ONE package or ONE family from the drift table, with its `blocked` row's `requires`.
2. Upgrade only that package: `uv lock --upgrade-package NAME`, never `--upgrade` for everything. Read the diff of `uv.lock`: a package you did not name should not have moved, and a new transitive package is a finding.
3. Sync with `uv sync --group dev`.
4. Run `just gate`.
5. Run the weekly reruns without the drift step (`rinchen maintain check --out-dir OUT_DIR --cadence weekly --no-drift`, adding `--export`, `--checkpoint` and `--corpus` for a real export) and keep every rerun the rule requires `ok`, never with a lowered floor.
6. If a golden or a parity figure moved, decide whether it is a regression (roll back) or an intended change of the new version. In the second case check every moved value against an independent reference, only then regenerate the golden, and record the new golden and the reason in the same commit.
7. Describe the upgrade in the pull request (package, old and new versions, the rule, the reruns and their results), refresh the [Stack](Stack) page, and merge through the usual review.

Loosening an exact pin is a decision recorded before `pyproject.toml` changes; the upgrade then follows the same steps. A uv that writes a lock of another format version makes the check exit 3: teaching the reader the new layout is a code change with a fixture.

## The rollback

1. Revert the commit that moved `uv.lock` (or check out `uv.lock` and `pyproject.toml` from a good commit).
2. `uv sync --frozen --group dev`.
3. Run `rinchen maintain check --out-dir OUT_DIR --no-drift` (with `--cadence weekly` if the upgrade touched a weekly rerun's subject) until `environment`, `lock_consistent` and the parity reruns are `ok`.
4. Record what was rolled back and why.

---

Last verified against repository commit `bfe3d20`.

Numbers are toy numbers: see [Verification Log](Verification-Log).
