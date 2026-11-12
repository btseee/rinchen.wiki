# Getting Started

This page takes you from a fresh clone to a green doctor, a tiny end-to-end run and the full local gate. Everything runs on the CPU; no GPU and no network access are needed after the dependencies are installed.

## Requirements

| Tool | Version | Why |
| --- | --- | --- |
| CPython | 3.14.x only | `pyproject.toml` says `requires-python = "==3.14.*"`; the scripts under `scripts/` assert it at start, and the doctor's `D-PY` check fails on any other version. No 3.12 or 3.13 fallback is allowed. |
| uv | the project uses uv 0.13.7 (measured here with `uv --version`) | one workspace, one lock file (`uv.lock`), every command runs through `uv run` |
| just | any recent version | the recipes `gate`, `doctor`, `tiny`, `test` and `accept` of the `justfile` |
| git | any | to clone the repository |

Platforms: the lock is resolved for Linux and Windows only (`[tool.uv] environments` in `pyproject.toml`). Two dependencies have no CPython 3.14 wheel upstream and are vendored under `vendor/wheels/`: `pyonmttok` (built for `manylinux_2_28_x86_64` and `win_amd64`) and `fasttext-wheel` (a pure-Python shim over `fasttext-new`). macOS is not a target.

Disk: `torch` comes from the CUDA 13.0 index (`pytorch-cu130` in `pyproject.toml`), so a sync installs the CUDA wheels even on a CPU-only machine. A comment of `docker/Dockerfile.cpu` records 3.2 GB of nvidia wheels and 1.2 GB of torch in the project's own environment (not re-measured here).

## Install

Clone the repository and install the locked environment with the development tools:

```bash
git clone https://github.com/btseee/rinchen.git
cd rinchen
uv sync --frozen --group dev
```

`--frozen` installs exactly what `uv.lock` says and never re-resolves. This is the command CI runs; it was not run for this page (it downloads packages).

Confirm the interpreter:

```bash
uv run --frozen --no-sync python -c "import sys; assert sys.version_info[:2] == (3, 14)"
```

The examples on this Wiki use `uv run --frozen --no-sync`: it runs in the installed environment as it is, while a plain `uv run` locks and syncs the project first. After a fresh `uv sync --frozen --group dev` both forms behave the same.

## Run the doctor

```bash
uv run --frozen --no-sync rinchen doctor
```

The doctor runs seven checks (`src/rinchen/cli/doctor.py`) and prints one line per check, `[OK]`, `[FAIL]` or `[SKIP]`. It exits 1 if any check fails and 0 otherwise; a skip is not a failure.

| Check | What it verifies |
| --- | --- |
| `D-PY` | the interpreter is CPython 3.14.x |
| `D-WHEELS` | every package of `[project.dependencies]` in `pyproject.toml` is installed, and prints their versions |
| `D-EOLE-PY` | `import eole` succeeds |
| `D-EOLE-CLI` | `eole build_vocab`, `train`, `predict` and `convert` answer `--help` (run as `python -m eole.bin.main`); the line notes that Eole 0.6.4 has no `model average` command, so the project has its own averager (`rinchen train average`) |
| `D-CT2-CONV` | CTranslate2's Eole converter answers `python -m ctranslate2.converters.eole_ct2 --help` (or a console script with `eole` in its name exists) |
| `D-CT2-IMPORT` | `import ctranslate2` succeeds; the line notes when it imported torch as a side effect |
| `D-TORCH-CUDA` | whether torch sees a CUDA device: `pass` with the device name, `skip` without one |

Measured here at `bfe3d20` with `CUDA_VISIBLE_DEVICES=""`: six `[OK]` lines and `[SKIP] D-TORCH-CUDA: no GPU available`, exit 0. With the GPU hidden, `D-TORCH-CUDA` is always a skip; that is the expected result on a CPU machine and on the CI runner.

## Run the tiny pipeline

```bash
just tiny
```

The recipe is `uv run --frozen --no-sync rinchen tiny run --profile tiny`. It takes seven committed fixture files (`tests/fixtures/parallel/`, each pinned by SHA-256 in `configs/tiny/tiny.yaml`) through fifteen stages on the CPU: the environment check, the fetch of local files, the corpus, the filter, SentencePiece, the script converter, synthetic data from a fake local chat server, the preparation, training and averaging of a tiny Eole model, two CTranslate2 exports (float32 and int8), their parity, the HTTP service in process, robustness and evaluation. The stage list is on [Architecture](Architecture).

It writes into `artifacts/tiny/` (git-ignored): `report.json` (schema `rinchen.tiny/1`), `report.md`, `manifest.json` (written last) and one directory per stage with its logs.

To see the commands of every stage without running anything:

```bash
uv run --frozen --no-sync rinchen tiny run --profile tiny --dry-run --out-dir OUT_DIR
```

Measured here with an output directory that did not exist: exit 0, 39 lines, and the directory was not created.

### What a pass looks like

The command prints one line per stage (`<id>: ok`, `<id>: skipped (<reason>)` or `<id>: fail (<reason>)`), one line per threshold (`threshold <id>: pass (value ..., bound ...)`), then `verdict: pass` and the paths of the three files (`src/rinchen/cli/tiny_output.py`). In `report.md` every stage row reads `ok`, except the part `filter.lid`, which is `skipped` because the language-identification model is a download, and the eight thresholds read `pass`:

| Threshold | Bound | What it checks |
| --- | --- | --- |
| `stages` | at most 0 | no stage failed and every skip has a reason of the closed list |
| `train_chrf` | at least 50.0 | the least training-set chrF of five directions (the model memorised its data) |
| `parity_exact` | at least 0.95 | share of dev lines where Eole and CTranslate2 float32 decode the same output |
| `parity_delta` | at most 0.001 | mean absolute log-probability difference per token, float32 |
| `int8_chrf_drop` | at most 1.0 | largest chrF drop from float32 to int8 |
| `script_purity` | at least 1.0 | share of output letters in the target's script |
| `placeholder_acc` | at least 1.0 | placeholders copied through translation |
| `wall_time` | at most 1,200 s | the run's wall time (the figure is in `manifest.json`) |

Recorded measurements (toy numbers): the recipe ran in 113.1 s on a 20-core development machine, with `train_chrf` 99.3585 at 1,500 training steps ([Runbook 15: tiny pipeline](Runbook-15-Tiny-Pipeline)). On the GitHub runner the first measured run of the `tiny` job took 3 min 19 s for the pipeline step, `wall_time` 191.646 s, all 15 stages `ok` and all eight thresholds `pass` (see [CI and Workflows](CI-and-Workflows)).

### Exit codes of the tiny run

From `rinchen tiny run --help` and `src/rinchen/cli/tiny.py`:

| Code | Meaning |
| --- | --- |
| 0 | the verdict is `pass` |
| 4 | the verdict is `fail`: a stage failed or a threshold was missed; everything is still written |
| 2 | a bad option, profile, config or seed, a changed input, an output directory with other entries, `--profile full` |
| 3 | a missing or changed fixture, a bad `uv.lock`, another stage's manifest in the output directory |
| 1 | the output cannot be written |
| 130, 143, 129 | interrupted by SIGINT, SIGTERM or SIGHUP; no manifest is written |

A missed threshold is answered by more training steps, never by a lower bound. See [Troubleshooting](Troubleshooting).

## Run the gate

```bash
just gate
```

The recipe runs four commands, which you can also run one by one:

```bash
uv run ruff format --check .
uv run ruff check .
uv run mypy src
uv run pytest -m "not network" -q
```

The gate is what CI runs and what every change must pass. The full test run starts the real tiny pipeline inside its gate modules and takes a long time: the maintainers' records give about 25 to 46 minutes of wall time when it is split into parallel parts on a 20-core machine, and 25,243 passed, 1 skipped, 10 deselected at commit `08848c1` (recorded, not re-run for this page). See [Testing and Gates](Testing-and-Gates) for the layout and a faster loop.

`just test` runs `uv run pytest -q`, which also runs the tests marked `network` (the gate's `-m "not network"` deselects 10 tests, recorded); those make real network calls, so do not use it offline.

## Next steps

- [Architecture](Architecture) for the map of the code.
- [CLI Reference](CLI-Reference) for every command.
- [Contributing](Contributing) for the development loop.

---

Last verified against repository commit `bfe3d20`.

Numbers are toy numbers: see [Verification Log](Verification-Log).
