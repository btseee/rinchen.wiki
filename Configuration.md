# Configuration

Rinchen is driven by YAML files under `configs/`. Each file has a schema in `src/rinchen/config/` (or, for Eole configs, the validator in `src/rinchen/train/eole_cfg.py`) that refuses unknown keys. This page lists every file, what reads it, how a profile works, why thresholds are never lowered, and the environment variables the tools read.

Almost every number in these files is an unvalidated prior: no real corpus, no GPU and no real model existed when they were written. Each file says so in its header comment.

## Every file under configs/

### Base, profiles and languages

| File | Read by | Purpose |
| --- | --- | --- |
| `configs/base.yaml` | `rinchen.config.loader.load` (the three-layer loader of D0; called by its tests only) | `seed: 1234` and an empty `paths` |
| `configs/profiles/tiny.yaml` | the loader; `rinchen tiny run --profile tiny` reads its `seed` | `seed: 1234`, `paths.data_root: data/tiny` |
| `configs/profiles/full.yaml` | the loader; `rinchen tiny run --profile full --config FILE` reads its `seed` | `seed: 1234`; "populated by later milestones" |
| `configs/languages.yaml` | `rinchen.config.languages` (the language registry); a built wheel carries a copy as `rinchen/_data/languages.yaml` | the ten language codes, their scripts and their direction tags, in the order of the tag symbols in the SentencePiece vocabulary |

### SentencePiece

| File | Read by | Purpose |
| --- | --- | --- |
| `configs/spm/tiny_1k.yaml` | `rinchen spm train --config` (`rinchen.config.spm`) | 1,000 pieces over `tests/fixtures/spm/tiny_corpus`, written to `data/tiny/spm/tiny_1k` (the only SentencePiece profile ever trained) |
| `configs/spm/student_64k.yaml` | `rinchen spm train --config` | 64,000 pieces for the students over `data/clean/spm_corpus` (schema-validated only) |
| `configs/spm/teacher_128k.yaml` | `rinchen spm train --config` | 128,000 pieces for the teacher (schema-validated only) |
| `configs/spm/converter_char.yaml` | `rinchen convert-script train --spm-config` (default) | `vocab_size: 512` of the converter's character model |

### Data

| File | Read by | Purpose |
| --- | --- | --- |
| `configs/data/sources.yaml` | `rinchen data fetch` and `data ls` without `--profile` (`rinchen.acquire.registry`) | the real source registry; deliberately empty (`sources: []`) |
| `configs/data/sources.tiny.yaml` | `rinchen data fetch --profile tiny` and `data ls --profile tiny` | four `kind: local` fixtures under `tests/fixtures/raw/` |
| `configs/data/sources.tiny_parallel.yaml` | the `fetch` stage of `rinchen tiny run` only | the seven `kind: local` fixtures of the tiny pipeline |
| `configs/data/filters.yaml` | `rinchen filter run --config` (default; `rinchen.config.filters`) | the stage order and the parameters of each filter stage; must load to exactly the `FilterConfig()` defaults |
| `configs/data/synth.yaml` | `rinchen synth run --config` (default), `rinchen distill generate --selection-config` (default), `rinchen eval run --generators-config` (default) | the generators (`vllm_default`, `llamacpp_default`), the jobs (`bt_eng_khk`, `ft_khk_eng`) and the selection thresholds |

### Eole

Every model config states `position_encoding_type: SinusoidalInterleaved`. The full-size files (`teacher.yaml`, `teacher_doc.yaml`, `student_server.yaml`, `student_edge.yaml`, `converter.yaml`, `multilingual_proxy.yaml`) are tables of unmeasured priors that were never trained.

| File | Read by | Purpose |
| --- | --- | --- |
| `configs/eole/tiny.yaml` | the tiny pipeline (`train.base` of `configs/tiny/tiny.yaml`), merged by `rinchen train ablate --prepare-only` | the 2+2 layer, 64-wide model with a 1,500-step schedule |
| `configs/eole/multilingual_tiny.yaml` | the base of `ablation_tiny.yaml` | the tiny multilingual model of D7 |
| `configs/eole/multilingual_proxy.yaml` | the base of `ablation_priors.yaml` | the proxy model of the real ablations (priors) |
| `configs/eole/ablation_tiny.yaml` | `rinchen train ablate --matrix` (`rinchen.config.ablation`) | a matrix of two variants (tag placement `src` and `tgt`) |
| `configs/eole/ablation_priors.yaml` | `rinchen train ablate --matrix` | the matrix of the real ablations (priors) |
| `configs/eole/teacher_tiny.yaml` | `rinchen train launch --config` (the D8 gate) | the tiny teacher |
| `configs/eole/teacher.yaml` | `rinchen train launch --config` | the teacher of the master plan (hidden 1536, 24 encoder and 12 decoder layers, 8 GPUs) |
| `configs/eole/teacher_doc_tiny.yaml` | `rinchen train docify --config` (the D9 gate) | the base of the tiny document-level continuation |
| `configs/eole/teacher_doc.yaml` | `rinchen train docify --config` | the base of the document-level continuation |
| `configs/eole/student_tiny.yaml` | `rinchen distill prepare --config` (the D10 gate) | the tiny student (2 encoder and 1 decoder layers) |
| `configs/eole/student_server.yaml` | `rinchen distill prepare --config` | the server student (16 encoder and 3 decoder layers, 768 wide) |
| `configs/eole/student_edge.yaml` | `rinchen distill prepare --config` | the edge student (12 encoder and 2 decoder layers, 512 wide) |
| `configs/eole/converter_tiny.yaml`, `converter.yaml` | tests (`rinchen convert-script train` renders its own config into the run directory) | renderings of `rinchen.script_conv.config`; never hand-edited |

### Evaluation, maintenance, serving and the tiny pipeline

| File | Read by | Purpose |
| --- | --- | --- |
| `configs/eval/metrics.yaml` | `rinchen eval run` and `eval report --metrics-config` (default; `rinchen.config.eval_metrics`) | bootstrap (1,000 resamples, seed 20261110, alpha 0.05), the primary metric `chrf_pp`, the comparison metrics, the baseline system and the release targets |
| `configs/eval/suites.yaml` | `rinchen eval suite fetch` and `suite build --config` (default; `rinchen.config.eval_suites`) | the benchmarks `flores_plus` and `ntrex`: reader, dataset, revision, splits, columns, languages |
| `configs/maintain/maintain.yaml` | `rinchen maintain check --config` (default; `rinchen.config.maintain`) | the uv argument lists, ten pin rules and six parity reruns |
| `configs/serve/tiny.yaml` | `rinchen serve --config`; the `serve` stage of the tiny pipeline | the toy service |
| `configs/serve/server.yaml` | `rinchen serve --config` | a GPU server (`device: cuda`, never run) |
| `configs/serve/edge.yaml` | `rinchen serve --config` | a CPU edge service (priors) |
| `configs/tiny/tiny.yaml` | `rinchen tiny run --profile tiny` (`rinchen.config.tiny`) | fixtures and their SHA-256 pins, the configuration of every stage, the thresholds, the budget and the timeouts |

## The closed schemas

Each module of `src/rinchen/config/` is a set of frozen pydantic models with `extra="forbid"`: an unknown key, at any level, is an error that names the key. Common rules, read from the modules:

- A path that is blank is refused, and a relative path is anchored at the repository root, so it means the same from any working directory (`reject_blank_path`, `anchor_at_repo_root` in `loader.py`). `rinchen.config.serve` is the exception: its relative paths stay relative to the service's working directory.
- The newer schemas (`eval_metrics`, `eval_suites`, `maintain`, `tiny`) are parsed from the bytes the caller hashed, so the manifest's digest is the digest of what was read. An error names the field and does not quote the value.
- Integer fields are strict: a boolean or a quoted number is not an integer (`rinchen.utils.integers`).
- Some guards are enforced at load time. `maintain.yaml` cannot hold a uv argument list that writes the lock or upgrades a package, and a rerun may not select a maintenance test by name. `tiny.yaml` cannot hold a key that names a device, and a stage's own refusal happens before anything runs.
- An Eole config is checked by `validate` in `src/rinchen/train/eole_cfg.py` before Eole sees it: allow-listed keys per section, `SinusoidalInterleaved`, no rotary, relative, sliding-window or grouped-query keys, no `$` anywhere (Eole expands it), `hidden_size` equal to `word_vec_size`, `overwrite` and `share_vocab` true, and `train_from` only where a resume or a continuation needs it.

## How a profile works

Two mechanisms carry the word "profile":

1. The D0 loader (`rinchen.config.loader.load`) merges `configs/base.yaml`, then `configs/profiles/<profile>.yaml`, then overlay files, then the `RINCHEN_SEED` environment variable, then `--set` overrides. Its schema (`rinchen.config.schema.RinchenConfig`) holds only `profile`, `seed` and `paths`, and no command calls it today.
2. `rinchen tiny run --profile NAME` reads `configs/tiny/NAME.yaml` (the pipeline) and the `seed` of `configs/profiles/NAME.yaml`. A profile without a pipeline file is refused (exit 2). There is no `configs/tiny/full.yaml`: scale-up is each stage's own command with its own full configuration, and nothing in the pipeline branches on a profile name.

Other commands take a profile as an option of their own: `rinchen data fetch --profile tiny` picks `sources.tiny.yaml`, and `rinchen convert-script train --profile tiny|full` picks the converter's training profile (`full` needs `--confirm-full`).

## Thresholds are never lowered

The bounds of the tiny pipeline are constants in `src/rinchen/config/tiny.py`: `TRAIN_CHRF_FLOOR` 50.0, `PARITY_EXACT_FLOOR` 0.95, `PARITY_DELTA_CEILING` 0.001, `INT8_CHRF_DROP_CEILING` 1.0, `SCRIPT_PURITY_FLOOR` 1.0, `PLACEHOLDER_ACC_FLOOR` 1.0. A profile may state a stricter bound; a looser one is refused when the file loads.

The rule comes from the master plan and `CLAUDE.md` ("numeric acceptance thresholds are gates"): a threshold is a statement of what must be true, so a miss means the machinery or the training did not do its job. The answer is to find what moved and, for `train_chrf`, to raise `train.steps` (the master plan's 400 steps gave 16.83 on this fixture; 1,500 steps give 99.36). The gates of D11 to D14 hold their floors as literals of their test modules for the same reason.

## Environment variables

Found by searching `src/` for `RINCHEN_`, `HF_`, `CUDA_VISIBLE_DEVICES` and `environ`:

| Variable | Read by | Meaning |
| --- | --- | --- |
| `RINCHEN_MODEL` | `rinchen translate`, `serve`, `eval run`, `eval robustness` | the export directory, in place of `--model` |
| `RINCHEN_SERVE_<FIELD>` | `rinchen serve` (`rinchen.config.serve`) | any field of `ServeConfig`, for example `RINCHEN_SERVE_INTER_THREADS`; the converter is `RINCHEN_SERVE_SCRIPT_CONVERTER_CT2_DIR` and `RINCHEN_SERVE_SCRIPT_CONVERTER_SPM_MODEL`. An unknown name under the prefix is refused (exit 2) with a suggestion; it outranks the YAML file and is outranked by the flags. The serve stage of the tiny pipeline reads none of them. |
| `RINCHEN_SEED` | the D0 loader | the seed layer |
| `HF_TOKEN` | `rinchen release hub --upload` only | the Hub token; read once, never printed or written; missing or blank is exit 2 |
| `CUDA_VISIBLE_DEVICES` | set, not read, by the code | children are started with `""` (no GPU) unless a training config asks for GPUs; `rinchen train launch --cuda-visible-devices` exports it for a GPU run |
| `OMP_NUM_THREADS`, `MKL_NUM_THREADS` | set for Eole children | the `--threads` of the command |
| `HF_HUB_OFFLINE`, `HF_DATASETS_OFFLINE`, `TRANSFORMERS_OFFLINE` | set to `1` for the children of `maintain check` and `tiny run` | the Hugging Face libraries stay offline |
| `NO_COLOR`, `UV_NO_PROGRESS`, `UV_PYTHON_DOWNLOADS=never` | set for the uv children of `maintain check` | plain output, no interpreter download |
| `UV` | not read | `rinchen maintain check --uv` names the uv program; `uv run` sets `UV` itself, so the variable is ignored on purpose |

The children of `rinchen maintain check` and `rinchen tiny run` lose every variable whose upper-case name ends in `_TOKEN`, `_SECRET`, `_PASSWORD` or `_API_KEY`.

Commands that are not listed read no environment variable of their own; the external libraries (Eole, CTranslate2, torch, sacrebleu) may read theirs.

---

Last verified against repository commit `bfe3d20`.

Numbers are toy numbers: see [Verification Log](Verification-Log).
