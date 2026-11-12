# Testing and Gates

This page describes how the tests are organised, what the markers and the hypothesis profile do, why fixtures and goldens are tracked files, the gate commands, the six-part parallel gate the maintainers use, the slow real-pipeline modules, and how determinism and thresholds are tested. Counts were taken at commit `bfe3d20` (measured here with `ls`); test totals are recorded figures, not re-run for this page.

## The layout

| Directory | Modules | What lives there |
| --- | --- | --- |
| `tests/unit/` | 436 `test_*.py` | fast tests of one module or command each, with fakes for everything slow or external |
| `tests/property/` | 45 `test_*.py` | hypothesis property tests (normalisation is idempotent, the splitter's properties, the bootstrap, the CLI's line handling and more) |
| `tests/golden/` | 1 `test_*.py` | the 200-line normalisation golden (`tests/fixtures/golden/normalize_200.tsv`) |
| `tests/integration/` | 26 `test_*.py` | the gates of the milestones: real Eole, CTranslate2, SentencePiece and sacrebleu on the CPU, real subprocesses |
| `tests/` (top level) | 5 `test_*.py` | the Python version, the vendored wheels and their manifests, the fasttext shim, the environment probe |
| `tests/support/` | 114 modules | shared helpers: planted corpora, fakes of Eole, CTranslate2, uv and LLM servers, the network guard, the gate runners |
| `tests/fixtures/` | 11 directories | committed input files (below) |

`tests/conftest.py` registers the hypothesis profile and two fixtures (default signal handlers for tests that send real signals, and a SentencePiece model in the working directory). `pyproject.toml` puts `scripts/` on the test path, so the fixture generators under `scripts/` are importable by their tests.

## Markers and hypothesis

Two markers are declared in `pyproject.toml`:

| Marker | Meaning |
| --- | --- |
| `network` | the test makes real network calls; the gate deselects it with `-m "not network"` (10 tests, recorded) |
| `subprocess` | the test spawns real subprocesses |

The hypothesis profile `rinchen` (`tests/conftest.py`) uses `derandomize=True`, `deadline=None` and `max_examples=200`: the examples are drawn from a fixed seed, so a property test gives the same result on every run and every machine.

The network guard of `tests/support/no_network.py` refuses `connect` and name resolution inside the test process. It cannot see a child process: what keeps a child off the network is the offline environment it is given.

## Fixtures and goldens

| Directory | Holds |
| --- | --- |
| `tests/fixtures/annot/` | the 20-item annotation fixture and an import sample |
| `tests/fixtures/eval/` | the golden suite, outputs, result, report and model card of D13 |
| `tests/fixtures/golden/` | the normalisation golden and the GlotLID golden |
| `tests/fixtures/maintain/` | a sample `uv.lock` and the golden maintenance report |
| `tests/fixtures/parallel/` | the seven templated files of the tiny pipeline, each pinned by SHA-256 in `configs/tiny/tiny.yaml` |
| `tests/fixtures/raw/` | the offline acquisition fixtures (an OPUS reply, a WARC file, an HTML page, a Moses zip) |
| `tests/fixtures/robustness/` | the golden robustness suite, hypotheses and result of D12 |
| `tests/fixtures/script_conv/` | the rule golden, the tiny word list and the reference spellings |
| `tests/fixtures/spm/` | the synthetic corpus of the tiny SentencePiece model |
| `tests/fixtures/tiny/` | the golden `report.json` and `report.md` of the tiny pipeline |
| `tests/fixtures/tiny_run/` | recordings of real command outputs that tests replay |

A golden is an expected output written by an independent script or by hand and checked independently, never copied from the code under test. When a golden moves, the rule is to check every moved value against an independent reference first and record why; a golden is never regenerated to make a test green ([Runbook 14: maintenance](Runbook-14-Maintenance)). Fixture generators live in `scripts/` (`build_spm_fixture.py`, `build_script_conv_fixtures.py`, `build_parallel_fixtures.py`); for the parallel fixtures a changed byte is a re-measurement, not an update.

### Why a fixture must be a tracked file

A file that exists on a developer's disk but is ignored by git passes every local run and is missing from a clean checkout. That happened once: the first CI run failed at collection because `tests/fixtures/tiny_run/conv_eval.log` matched the `*.log` rule of `.gitignore` and had never been committed. The fix added a negation rule (`!tests/fixtures/**/*.log`), the file and a guard, `tests/unit/test_fixture_files_are_tracked.py`, which lists the files git ignores under `tests/fixtures`, `tests/golden`, `configs`, `scripts`, `docker` and `.github` and expects none.

## The gate

`just gate` runs:

```bash
uv run ruff format --check .
uv run ruff check .
uv run mypy src
uv run pytest -m "not network" -q
```

It is the bar for every change, locally and in CI ([CI and Workflows](CI-and-Workflows)). Recorded totals: 25,243 passed, 1 skipped, 10 deselected at `08848c1`, the last code commit of D15 ([State](State)). The one skip is `test_the_converter_fails_when_a_cuda_device_is_visible` of `tests/integration/test_script_conv_tiny.py`, which runs only with `RINCHEN_CT2_CUDA_PROBE=1` on a machine with a visible CUDA device (it documents why the export hides the GPU). Two tests of `tests/unit/test_compose_file.py` also skip themselves when docker or its compose plugin is missing.

### A faster loop

The integration modules start real pipelines and dominate the time. During development, run the module you changed and the non-integration suite:

```bash
uv run --frozen --no-sync pytest tests/unit/test_config_tiny.py -q
uv run --frozen --no-sync pytest -m "not network" -q --ignore=tests/integration
```

The second command took about 13 to 14 minutes in the maintainers' records (24,455 passed, 10 deselected in 799.6 s at the end of D15's fix waves).

### The six-part parallel gate

The maintainers run the full pytest step as six parts, at most three at a time, each with `-m "not network" -q -p no:cacheprovider`, a log each, a `timeout 2700`, files in alphabetical order under `LC_ALL=C` and default signal dispositions, and confirm with a whole-tree `--collect-only` that the parts add up to the whole (`.superpowers/sdd/2026-11-11-d15-tiny-pipeline/fix-wave-2.md`, not a repository document):

| Part | Modules |
| --- | --- |
| p1 | `tests/integration/test_maintain_gate_controls.py` alone |
| p2a | `test_cli_convert_script.py`, `test_distill_tiny_student.py`, `test_engine_surfaces.py`, `test_eval_gate.py`, `test_eval_gate_controls.py`, `test_export_parity.py`, `test_maintain_gate.py`, `test_release_dry_run.py`, `test_release_gate.py` |
| p2b | `test_robustness_gate.py`, `test_robustness_gate_refusals.py`, `test_script_conv_runtime.py`, `test_script_conv_tiny.py`, `test_serving_gate.py`, `test_serving_gate_process.py`, `test_serving_stop_budget.py`, `test_synth_tiny_run.py` |
| p2c | `test_tiny_gate.py`, `test_tiny_gate_determinism.py`, `test_tiny_gate_hygiene.py` |
| p2d | `test_tiny_gate_controls.py`, `test_train_evaluate.py`, `test_train_tiny_ablation.py`, `test_train_tiny_doc.py`, `test_train_tiny_teacher.py` |
| p3 | everything else: `--ignore=tests/integration` |

The p2 modules are under `tests/integration/`. Recorded wall time of the whole gate this way: about 37 to 46 minutes on a shared 20-core machine.

## The real-pipeline gate modules

Each milestone's STOP gate is an integration module that runs the real programs on the CPU with the GPU hidden and no network:

| Module | Milestone | What it runs |
| --- | --- | --- |
| `test_script_conv_tiny.py`, `test_cli_convert_script.py`, `test_script_conv_runtime.py` | D5 | the converter trained, exported and served |
| `test_synth_tiny_run.py` | D6 | a synthetic-data job against a fake server |
| `test_train_tiny_ablation.py` | D7 | a two-variant ablation |
| `test_train_tiny_teacher.py`, `test_train_evaluate.py` | D8 | a tiny teacher trained, resumed and averaged |
| `test_train_tiny_doc.py` | D9 | the document-level continuation |
| `test_distill_tiny_student.py` | D10 | teacher export, KD corpus and student |
| `test_export_parity.py`, `test_engine_surfaces.py`, `test_serving_gate*.py`, `test_serving_stop_budget.py` | D11 | parity, the engine and the service with real sockets and signals |
| `test_robustness_gate*.py` | D12 | the robustness instrument and its controls |
| `test_eval_gate*.py`, `test_release_gate.py`, `test_release_dry_run.py` | D13 | evaluation, report, stage and dry-run upload |
| `test_maintain_gate*.py` | D14 | the maintenance check through a uv shim |
| `test_tiny_gate*.py` | D15 | the tiny pipeline, its controls, its determinism and its hygiene |

They take long because they really train: Eole builds vocabularies and trains for hundreds or thousands of steps, CTranslate2 converts and decodes, and the controls run the pipeline again with a defect planted (400 training steps, a flipped byte of an export or a fixture, a budget of 5 s, real signals). A gate module starts the pipeline itself through its own guarded helper; never start it by hand in parallel with the gate.

## How determinism is tested

- The tiny pipeline is run twice, the second time in another directory under `PYTHONHASHSEED=3`, `LC_ALL=C` and `TZ=Asia/Ulaanbaatar`; the two `report.json` files and the model digests must be byte-equal (`tests/integration/test_tiny_gate_determinism.py`). The SentencePiece file differs because it embeds its paths, so it is not compared.
- D13's evaluation and report are rerun across hash seeds and locales and compared byte for byte; the bootstrap uses the project's own counter-based generator so no numpy version can move a draw.
- Reports hold no timestamp, duration, absolute path or environment value; scan tests check that (`tests/unit/test_tiny_gate_hygiene_scans.py`, `tests/unit/test_cli_maintain_hygiene.py`).
- Training is byte-identical across runs on one machine at two threads (recorded). Cross-machine determinism is not verified.

## How thresholds are pinned

- The bounds of the tiny pipeline are constants of `src/rinchen/config/tiny.py`, and the shipped profile's values are literals of `tests/unit/test_config_tiny_shipped.py`; the loader refuses a profile with a looser bound.
- The floors of D11 to D13 are literals of their gate support modules (for example `tests/support/eval_gate.py`), and D14's reruns have `min_passed` floors pinned in `tests/unit/test_config_maintain_shipped.py`.
- A control test shows that each bound can fail: the 400-step model misses `train_chrf` (exit 4), a flipped byte of an export or of a fixture is refused, placeholder indices that were never trained fail `placeholder_acc`, and a budget of 5 s ends the run with a stage failed for `the wall-time budget is spent` (exit 4) ([Runbook 15: tiny pipeline](Runbook-15-Tiny-Pipeline)). The runbook records as a known limit that no control shows the `wall_time` threshold itself failing.

A threshold is never lowered and a test is never weakened, skipped or deleted to get green: a miss is investigated, and for `train_chrf` the answer is more `train.steps`.

## What is measured where

| Fact | Measured by | Where |
| --- | --- | --- |
| code style, lint, types | ruff, mypy | `just gate`, locally and in CI |
| behaviour of each module | unit and property tests | `just gate` |
| the stages fit together on real binaries | the integration gates | `just gate` (slow) |
| the tiny pipeline's thresholds | `rinchen tiny run` | `just tiny`, CI job `tiny`, nightly job |
| the installed stack against the lock, drift, parity reruns | `rinchen maintain check` | nightly workflow |
| GPU behaviour, real data, real models | nothing | unmeasured |

---

Last verified against repository commit `bfe3d20`.

Numbers are toy numbers: see [Verification Log](Verification-Log).
