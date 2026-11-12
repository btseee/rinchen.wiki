# Troubleshooting

Each entry below names a symptom, its cause and its remedy, and cites the message in the code and the runbook section it comes from. Line numbers refer to commit `bfe3d20`. An error of a command is printed on standard error as `error: <message>` and ends with the exit code of its class (2 configuration, 3 data, 4 upstream, 1 other: see [CLI Reference](CLI-Reference)).

## Installation and environment

### The doctor reports FAIL for D-PY

- Message: `expected CPython 3.14.x, got <version>` (`src/rinchen/cli/doctor.py:31`).
- Cause: the environment runs another Python. The project allows CPython 3.14.x only.
- Remedy: install CPython 3.14 and recreate the environment with `uv sync --frozen --group dev`. Do not use another Python, a container with another Python or a conda environment.
- Source: [Runbook 00: environment](Runbook-00-Environment); `CLAUDE.md`.

### The doctor reports FAIL for D-WHEELS or D-EOLE-PY

- Messages: `not installed: <names>` (`src/rinchen/cli/doctor.py:57`), `import eole failed: <error>` (`src/rinchen/cli/doctor.py:65`).
- Cause: the environment is not the one `uv.lock` describes.
- Remedy: `uv sync --frozen --group dev`, then `uv run --frozen --no-sync rinchen doctor` again.
- Source: [Runbook 14: maintenance](Runbook-14-Maintenance), section `failure-doctor` (line 302).

### D-TORCH-CUDA says SKIP

- Message: `no GPU available` (`src/rinchen/cli/doctor.py`, `check_torch_cuda`).
- Cause: no CUDA device is visible. This is the expected result on a CPU machine, on the CI runner and whenever `CUDA_VISIBLE_DEVICES=""`.
- Remedy: none; a skip is not a failure and the doctor still exits 0.

### A plain `uv run` changed the environment

- Cause: `uv run` without `--frozen --no-sync` locks and syncs the project before running the command.
- Remedy: use `uv run --frozen --no-sync rinchen ...`, as the workflows do.
- Source: [Runbook 14: maintenance](Runbook-14-Maintenance), section "The command".

## The gate and the tests

### A test fails at collection in CI but passes locally

- Symptom: `FileNotFoundError` for a file under `tests/fixtures/` on the runner, as in the first CI run (`tests/fixtures/tiny_run/conv_eval.log`).
- Cause: the file exists on your disk but a rule of `.gitignore` hides it from git, so a clean checkout lacks it.
- Remedy: commit the file and, if needed, add a negation rule to `.gitignore` (the repository has `!tests/fixtures/**/*.log`). `tests/unit/test_fixture_files_are_tracked.py` fails while such a file exists.
- Source: the docstring of `tests/unit/test_fixture_files_are_tracked.py`; [CI and Workflows](CI-and-Workflows).

### `just test` fails offline

- Cause: `just test` runs `uv run pytest -q`, which includes the tests marked `network`.
- Remedy: use `just gate`, or `pytest -m "not network"`.
- Source: `justfile`, `pyproject.toml` (`markers`).

## rinchen tiny run

### Exit 2: no pipeline configuration for the profile

- Message: `no pipeline configuration for the profile '<name>' (configs/tiny/<name>.yaml): ...` (`src/rinchen/cli/tiny_inputs.py:98`).
- Cause: `--profile full` or another profile without a `configs/tiny/<name>.yaml`. There is no full profile by design.
- Remedy: use `--profile tiny`, or give a pipeline file with `--config FILE`. A larger run is each stage's own command.
- Source: [Runbook 15: tiny pipeline](Runbook-15-Tiny-Pipeline), section "Exit codes" (line 159).

### Exit 3: a fixture differs from its pin

- Message: `<file>: the SHA-256 differs from its pin` (`src/rinchen/tiny/fixtures.py:142`), or `<file>: the file is missing or cannot be read` (line 121).
- Cause: a file of `tests/fixtures/parallel/` changed or is missing. A changed byte is a re-measurement, not an update.
- Remedy: restore the file from git. If the fixtures were regenerated on purpose with `scripts/build_parallel_fixtures.py`, update the pins in `configs/tiny/tiny.yaml` and re-measure.
- Source: [Runbook 15: tiny pipeline](Runbook-15-Tiny-Pipeline), "Exit codes".

### Exit 2: the output directory holds other entries

- Cause: `--out-dir` (default `artifacts/tiny`) holds names the command does not write; a leftover `*.part` file is counted too.
- Remedy: delete the foreign entries or choose an empty directory. Exit 3 instead means the directory holds another stage's manifest.
- Source: [Runbook 15: tiny pipeline](Runbook-15-Tiny-Pipeline), section "The command".

### The environment stage fails

- Reason: `<m> packages differ from the lock, <e> are not in it` (`src/rinchen/tiny/states.py:158`).
- Cause: a package was added to the environment or has another version than `uv.lock` pins.
- Remedy: `uv sync --frozen --group dev`.
- Source: [Runbook 15: tiny pipeline](Runbook-15-Tiny-Pipeline), "If a stage fails: where to look" (line 381).

### A stage fails with `an input is missing or differs` or `the wall-time budget is spent`

- Reasons: `FAIL_INPUT` and `FAIL_BUDGET` of `src/rinchen/tiny/states.py:57-59`.
- Cause: a stage could not find or verify an input (a fixture, the registry, an export, a configuration); or the run used up `--budget-seconds` (default 1,200).
- Remedy: read `<stage dir>/logs/<stage>-<step>.log` of the failing stage. For the budget, read `seconds.<stage>` in `manifest.json`; the converter and the training are about three quarters of the run. A budget for a slower machine is a decision made with a measurement of that machine.
- Source: [Runbook 15: tiny pipeline](Runbook-15-Tiny-Pipeline), "The closed reasons" and "What to do when a threshold is missed" (line 317).

### Exit 4: a threshold is missed

- Symptom: `threshold <id>: fail (...)` and `verdict: fail`.
- Cause and remedy, per threshold, from the runbook:
  - `train_chrf`: first check `blocks.filter`, `blocks.train` and `blocks.memorised` of `report.json`; then raise `train.steps` in `configs/tiny/tiny.yaml` and the matching `train_steps` in `configs/eole/tiny.yaml` together. Never lower the bound.
  - `parity_exact` or `parity_delta`: read `09_parity/float32/parity.json`; a miss here is the export, the tag placement or the checkpoint, not the number of steps.
  - `int8_chrf_drop`: compare the int8 and float32 runs under `11_evaluate`.
  - `script_purity`: the converter or the script mask.
  - `wall_time`: the per-stage seconds of `manifest.json`.
- Source: [Runbook 15: tiny pipeline](Runbook-15-Tiny-Pipeline), "What to do when a threshold is missed" (line 317).

### The synth stage fails inside a sandbox

- Cause: the synthetic-data stage talks to a fake chat server on `127.0.0.1`; a sandbox that forbids loopback sockets makes it fail. What it prints then was never observed (not verified).
- Remedy: run where loopback sockets are allowed. The GitHub runner allowed them in the first measured run.
- Source: [Runbook 15: tiny pipeline](Runbook-15-Tiny-Pipeline), "The loopback server and the sandboxes that forbid it".

## rinchen maintain check

The Markdown report links each failing step to a section of [Runbook 14: maintenance](Runbook-14-Maintenance); in short:

| Step | Reason | Remedy | Runbook line |
| --- | --- | --- | --- |
| `doctor` | `the check failed` | the failed check's `[FAIL]` line is on standard output; `uv sync --frozen --group dev` | 302 |
| `lock_file` | exit 3, no report | restore `uv.lock` (`git checkout -- uv.lock`); a new lock format needs a code change | 307 |
| `lock_consistent` | `uv exited with code <n>` | `pyproject.toml` moved without the lock: run `uv lock` on a branch, then the gate | 312 |
| `environment` | `<m> packages differ from the lock, <e> are not in it` | `uv sync --frozen --group dev` | 317 |
| `drift` | `the output of uv has <n> lines this version does not recognise` and others | read `logs/drift.log`; a new uv format is a fixture and one regular expression, never a configuration change | 322 |
| `reruns` | `<f> failed and <e> errors`, `<p> passed, fewer than the floor <m>`, `no JUnit report was written` | rerun it alone with `--no-drift --rerun <id>` and read `logs/<id>.log`; never lower a floor | 327 |

A `drift` state is not a failure: the command exits 0 for it.

## Exports, translation and serving

### An export directory is refused

- Message: `no manifest vouches for it: <dir>/manifest.json does not exist (...)` (`src/rinchen/export/verified.py:101`), or a message naming a file that does not match the manifest.
- Cause: the directory is not a finished export of `rinchen export convert`, or a file changed after the export.
- Remedy: run `rinchen export verify DIR` to see the reason; make a new export rather than editing files in place.
- Source: `src/rinchen/cli/export.py` docstring ("Exit codes: 2 for a directory `verify_export` refuses").

### `--device auto` or `compute_type auto` is refused

- Message: `LoadOptions.device 'auto' is refused: CTranslate2 would choose the GPU when one is visible; say 'cpu' or 'cuda'` (`src/rinchen/infer/engine_types.py:93`).
- Cause: `auto` would pick the GPU, and `compute_type="auto"` quantises a float32 export to int8 on a CPU.
- Remedy: say `cpu` (the default).

### rinchen serve refuses an environment variable

- Message: `unknown environment variable RINCHEN_SERVE_<NAME>...: a setting is RINCHEN_SERVE_<FIELD> for a field of ServeConfig; the model is --model or RINCHEN_MODEL, not a setting` (`src/rinchen/config/serve.py:269`).
- Cause: a typo, or a variable of another tool under the same prefix (a Kubernetes Service named `rinchen-serve` sets `RINCHEN_SERVE_SERVICE_HOST` and similar names in every pod).
- Remedy: fix or unset the variable; the message suggests the closest field name. Use `RINCHEN_MODEL` for the model.
- Source: [Runbook 11: serving](Runbook-11-Serving), "Known limits".

### A health check fails while the service starts

- Cause: uvicorn binds the port only after the export is hashed, loaded and warmed up, so `/readyz` is a refused connection until then.
- Remedy: size the health check's start period for the model; the compose file uses 20 s for the toy model.
- Source: the docstring of `src/rinchen/serve/app.py`; `docker/compose.serve.yaml`.

### rinchen translate exits 4 with --strict

- Cause: a line was not `ok` (`empty`, `too_long`, `truncated` or `no_output`); all output was written first.
- Remedy: read the summary on standard error, which names the first line numbers of each problem status; use `--format jsonl` to see the status of each line.
- Source: `src/rinchen/cli/translate.py` docstring.

## Evaluation and release

### eval report refuses a dev suite

- Message: `the suite '<name>' is a dev suite: its runs are for choosing a model and ...` (`src/rinchen/cli/eval_report.py:184`), exit 3.
- Cause: a `dev` suite is for model selection and is never reported.
- Remedy: report on a `devtest` or `test` suite.
- Source: [Runbook 13: release](Runbook-13-Release), "Exit codes" (line 314).

### A language code is refused by name

- Message: `<code> is refused by name: Inner Mongolian data is never used` (`src/rinchen/eval/field_rules.py:219`).
- Cause: `khk_Mong` appeared in a suite or an input. The project never uses it.
- Remedy: remove the language from the input.

### release hub --upload exits 2 without a token

- Message: `--upload needs the environment variable HF_TOKEN, set and not blank` (`src/rinchen/cli/release_hub.py:154`).
- Remedy: the upload is an operator's step on the machine that holds the model: set `HF_TOKEN` for that one command only. Without `--upload` the command is a dry run and needs no token.
- Source: [Runbook 13: release](Runbook-13-Release), "The operator's upload procedure".

### A command refuses the output directory

- Message: `<dir> holds the manifest of stage '<other>', not of '<this>'; refusing to erase it. Use another output directory.` (`src/rinchen/manifest/stage.py:135`), exit 3.
- Cause: the directory belongs to another command's output.
- Remedy: use another output directory.

## Data commands

| Message | Cause | Remedy | Code |
| --- | --- | --- | --- |
| `specify --source <id> or --all` (exit 2) | `rinchen data fetch` without a selection | add `--source ID` or `--all` | `src/rinchen/cli/data.py:36` |
| `unknown format: <name> (expected one of [...])` (exit 2) | `rinchen annotate export --format` with an unknown format | use `jsonl`, `parquet` or `tsv` | `src/rinchen/cli/annotate.py:76` |
| no item ever resolves in the annotation app | fewer than three annotators | seed at least three names with `annotate init --annotators` | [Runbook 02: human test sets](Runbook-02-Human-Testsets) |

---

Last verified against repository commit `bfe3d20`.
