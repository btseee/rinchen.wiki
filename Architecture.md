# Architecture

This page maps the code of `src/rinchen/`, shows how data flows from acquisition to release, lists the stages of the tiny pipeline and states the design rules the code enforces. It is written from the code and from the repository layout in `CLAUDE.md`.

## The package map

`rinchen` is one Python package (`src/rinchen/`, built with hatchling). The command line is `rinchen = "rinchen.cli.main:app"`; `python -m rinchen` works too (`src/rinchen/__main__.py`). The top-level package exposes one name, `rinchen.Translator`, loaded on first use so that `import rinchen` stays cheap.

### acquire

Fetches raw data (D1). `http.py` downloads with resume through `.part` files, retries with backoff, optional SHA-256 checks and a `local://` scheme for offline fixtures; `opus.py` lists and fetches OPUS corpora; `hf.py` streams Hugging Face datasets into Parquet shards; `commoncrawl.py` and `warc.py` query the CommonCrawl index and extract article text from WARC records; `registry.py` validates a source registry (`configs/data/sources*.yaml`) as a union of entry kinds (`http`, `local`, `opus`, `hf`, `commoncrawl`).

### annotate

The human test-set tool (D2): a SQLite schema with migrations and an assignment engine (`db.py`), a FastAPI app with HTML routes (`app.py`, `routes.py`), the export of resolved items into the corpus schema (`export.py`) and agreement statistics, pairwise chrF and a hand-written Krippendorff's alpha (`agreement.py`).

### cli

One module per command or group, registered in `main.py`. A command module parses options, hashes inputs, calls the library and prints results; the work lives in the feature packages. `errors.py` maps the error classes to exit codes once for every command (see [CLI Reference](CLI-Reference)).

### config

The closed configuration schemas (pydantic models with `extra="forbid"`): languages, SentencePiece, filters, synthetic data, ablations, evaluation metrics and suites, serving, maintenance and the tiny pipeline. `loader.py` holds the repository root and the path rules (a relative path is anchored at the root, a blank one is refused) and the three-layer loader of D0. See [Configuration](Configuration).

### corpus

The corpus Parquet contract (`schema.py`: the columns, row ids and frame construction of the master plan's corpus and monolingual rows) with its reader and writer.

### errors.py

The error classes every command maps to an exit code: `ConfigError` (2), `DataError` (3), `UpstreamError` (4), plus `ParityError` and `DoctorCheckFailed`, all subclasses of `RinchenError`.

### eval

Measurement (D12 and D13). The `robust_*` modules and `robustness.py` measure numbers, placeholders, entities, glossary terms, script purity and a traditional-script source. `suites.py`, `suite_rules.py` and `suite_sources.py` read and build suite files; `runner.py`, `systems.py`, `outputs.py` and `scoring.py` run a system over a suite; `bootstrap.py` and `significance.py` give the intervals and the paired test (a fixed splitmix64 generator); the `report*` modules build and render `report.json` and `report.md`. A test (the devtest guard) keeps every module outside `rinchen.eval` and the `eval` commands away from the suite readers.

### export

Exports and releases. `eole_ct2.py` runs CTranslate2's converter in a subprocess with the GPU hidden; `ct2.py` makes an export directory (`model.bin`, `shared_vocabulary.json`, `config.json`, `spm.model`, the record `rinchen.json`, then `manifest.json`); `quantize.py` lists the quantisations; `record.py` and `verified.py` write and verify the record (`verify_export` is what everything that trusts an export calls); `model_card*.py`, `release.py`, `hub*.py` build the model card, the release record and the upload plan.

### filter

The filter stages of D4, each adding scores and a `filter_reason` to a polars frame: `script_ratio`, `numbers`, `length`, `lid` (a GlotLID wrapper), `minhash` (near-duplicates with datasketch), `labse` (embedding cosine), `qe` (MetricX-24 or CometKiwi quality estimation, `qe_eole.py` for the Eole scorer). `pipeline.py` runs them in the configured order; a row keeps the reason of the first stage it fails.

### infer

Inference over an export (D9 to D11). `engine.py` opens a verified export once and translates batches; `engine_types.py` holds the options and the answer types (`Translation` and its statuses); `script_mask.py` keeps output in the target's script; `source_tokens.py` places the direction tag; `doc_chunker.py` translates documents in windows with a sentence-level fallback; `translator.py` is `rinchen.Translator`.

### lang

`scripts.py`: Unicode script ratios over the letters of a text (`script_of`), shared by normalisation, filtering and the script checks.

### maintain

The maintenance check of D14: the lock reader (`lock.py`), the environment check against the lock (`environment.py`), the parser of uv's output and the drift table (`uv_output.py`, `drift.py`), the child commands with a cleaned environment (`commands.py`), the parity reruns (`reruns.py`), the closed states and reasons (`states.py`) and the report (`report*.py`, `check*.py`). See [Maintenance](Maintenance).

### manifest

The `manifest.json` of a stage (`model.py`: `schema`, `stage`, `created`, `code_version`, `config_sha256`, `seed`, `inputs`, `outputs`, `metrics`, `tool_versions`, `status`), its store, and the stage runner (`stage.py`): skip a stage when its inputs and config digests match an existing manifest, and write the manifest last.

### mbr

Minimum Bayes risk selection (`mbr.py`) with its utilities (`utility.py`, sentence chrF among them): of several candidates, pick the one that agrees most with the others.

### metrics

BLEU, chrF and chrF++ through sacrebleu (`bleu_chrf.py`), computed from per-segment integer statistics so that a corpus score and its bootstrap are exact (`segment_stats.py`), and the registry of metric names (`registry.py`).

### mine

Mining parallel text (D4): sentence embedders (`embed.py`, LaBSE through sentence-transformers), a Vecalign-style sentence aligner (`align.py`), document matching (`docalign.py`) and the rules that turn alignments into corpus rows (`pairs.py`).

### script_conv

The Cyrillic to traditional-script converter (D5): the traditional-script alphabet and its control characters (`alphabet.py`, `validate.py`), a rule baseline with a lexicon and a phonographic fallback (`rules.py`, `fallback.py`, the package data `lexicon.tsv` and `standardized_variants.tsv`), the character SentencePiece model and the Eole config (`char_model.py`, `config.py`), corpus building, training, export and evaluation, and `runtime.py`, the `ScriptConverter` the engine calls.

### serve

The HTTP service of D11: the FastAPI app (`app.py`), the request and response schemas (`schemas.py`), the micro-batcher (`batcher.py`), the Prometheus metrics (`metrics.py`), the body limit and the error shape (`_http.py`) and the request planning (`_translate.py`). See [Serving](Serving).

### split

Rule-based sentence splitting (`rules.py`), one rule family per script (traditional Mongolian, CJK, Latin and Cyrillic).

### spm

SentencePiece tooling (D3): the reserved symbols (`symbols.py`: ten direction tags, eight structural tags and 100 numbered placeholders, 118 in all), the temperature-balanced training sample (`corpus.py`), training (`train.py`) and the invariant check (`check.py`).

### synth

Synthetic data (D6): the generator protocol (`translator.py`) and its backends, a vLLM client, a llama.cpp client and the NLLB-200 and MADLAD-400 CTranslate2 baselines; the prompts; back-translation and forward translation jobs (`bt.py`, `ft.py`, `plan.py`); deterministic shards with crash-safe resume (`shards.py`); the selection of the best candidate by script share, QE and MBR (`select.py`); the job runner (`run.py`).

### text

Text normalisation before splitting and tokenising (`normalize.py`: NFC, zero-width clean-up, whitespace, quotes, Cyrillic homoglyph repair, the Fita fold, then NFC again; in `mn_Mong` the narrow no-break space that joins a suffix to its stem is kept) and numerals read as ASCII digits (`numerals.py`).

### tiny

The tiny end-to-end pipeline of D15 (`rinchen tiny run`): the stage context, the fixtures, the stages (`data_stages.py`, `model_stages*.py`, `serve_stage.py`, `eval_stages.py`), the command runner with a graceful stop (`step_runner.py`, `graceful_runner.py`), the planted stand-ins (`fakes.py`), the thresholds and the report (`thresholds.py`, `report*.py`).

### train

Training (D7 to D10): the Eole config validator and renderer (`eole_cfg.py`, `eole_cfg_keys.py`), Eole subprocess runs (`eole_run.py`), corpus mixing with temperature sampling (`sampling.py`, `mixture.py`), the ablation matrix and its runs (`ablation*.py`, `variants.py`), the long-run launcher with resume, a run lock and GPU rules (`launch*.py`, `run_lock.py`, `gpu_rules.py`, `checkpoints.py`), checkpoint averaging (`average.py`), document windows (`docify.py`, `doc_*.py`), continuation from a checkpoint of ours (`continuation.py`), distillation (`distill_*.py`) and the Eole against CTranslate2 parity (`export_parity.py`).

### utils

Small shared pieces: structured JSON logging with structlog (`logging.py`), deterministic seeding (`seed.py`), temperature weights (`sampling.py`), a logged subprocess (`logged_process.py`), whole-file writes through a temporary name (`part_file.py`) and the strict integer check of config values (`integers.py`).

## The data flow

From raw data to a release, each step is a command that reads files and writes a directory with a manifest. Text diagram (each arrow is a command; the boxes are files on disk):

```text
sources registry -> rinchen data fetch      -> data/raw/<source>/
raw text         -> normalize, split, corpus schema (library) -> corpus Parquet
corpus Parquet   -> rinchen filter run      -> data/clean/<corpus>/ (scored + kept)
sentence files   -> rinchen mine align      -> data/mined/<corpus>/aligned.parquet
monolingual text -> rinchen synth run       -> data/synth/<job>/ (bt / ft rows)
per-language text-> rinchen spm train/check -> <prefix>.model, <prefix>.vocab
word pairs       -> rinchen convert-script  -> converter export (CTranslate2)
corpora + spm    -> rinchen train ablate    -> variants, results tables
config           -> rinchen train launch    -> run directory with step_<N> checkpoints
run              -> rinchen train average   -> averaged model
corpus + teacher -> rinchen train docify, train launch --continue-from -> document-level model
teacher export   -> rinchen distill generate, prepare, train launch    -> student
checkpoint       -> rinchen export convert  -> export directory (rinchen.json, manifest.json)
export           -> rinchen export parity   -> parity.json (Eole against CTranslate2)
export + suites  -> rinchen eval robustness, eval run, eval report     -> result.json, report.json, report.md
export + report  -> rinchen release stage, release hub                 -> staged release, upload plan
export           -> rinchen serve, rinchen translate, rinchen.Translator
```

The same flow as a table, with the milestone that built each step:

| Step | Command | Milestone | Writes |
| --- | --- | --- | --- |
| Acquisition | `rinchen data fetch` | D1 | `data/raw/<source id>/` |
| Human test sets | `rinchen annotate` | D2 | a SQLite database and its export |
| Normalisation and tokenizer | `rinchen spm train`, `spm check` | D3 | a SentencePiece model |
| Filtering and mining | `rinchen filter run`, `mine align` | D4 | scored and kept corpora, mined pairs |
| Script converter | `rinchen convert-script ...` | D5 | a converter export |
| Synthetic data | `rinchen synth run` | D6 | a corpus of `bt` or `ft` rows |
| Ablations | `rinchen train ablate` | D7 | variants and result tables |
| Teacher | `rinchen train launch`, `train average` | D8 | checkpoints and an averaged model |
| Document level | `rinchen train docify`, `train launch --continue-from` | D9 | a document-level model |
| Distillation | `rinchen distill ...` | D10 | a KD corpus and a student |
| Export and serving | `rinchen export ...`, `serve`, `translate` | D11 | export directories, the service |
| Robustness | `rinchen eval robustness` | D12 | the robustness result |
| Evaluation and release | `rinchen eval run`, `eval report`, `release ...` | D13 | results, the report, the card, the staged release |
| Maintenance | `rinchen maintain check` | D14 | the maintenance report |
| Tiny pipeline | `rinchen tiny run` | D15 | the tiny report |

Only the tiny profile of this flow was ever run end to end, on fixtures. See [Training Pipeline](Training-Pipeline) and [Evaluation and Release](Evaluation-and-Release).

## The stages of the tiny pipeline

`rinchen tiny run` runs fifteen stages in a fixed order (`rinchen.config.tiny.STAGE_IDS`). A stage runs the real `rinchen` command as a child process whenever a command does the whole job from files, and a library call in process otherwise. The list below is the output of `rinchen tiny run --dry-run` (measured here):

| Order | Stage | How it runs | What it does |
| --- | --- | --- | --- |
| 1 | `environment` | in process | the installed packages against `uv.lock` |
| 2 | `fetch` | in process | copies the seven fixtures through the `kind: local` registry `configs/data/sources.tiny_parallel.yaml` |
| 3 | `corpus` | in process | normalise, split and write the corpus |
| 4 | `filter` | in process | the filter stages with planted stand-ins for LaBSE and QE |
| 5 | `spm` | 2 commands | `spm train`, `spm check` |
| 6 | `converter` | 4 commands | `convert-script build-data`, `train`, `export`, `eval` |
| 7 | `synth` | 1 command | `synth run bt_eng_khk --no-qe` against a fake chat server on the loopback address |
| 8 | `prepare` | 1 command | `train ablate --prepare-only` |
| 9 | `train` | 1 command | `train launch` (1,500 steps) |
| 10 | `average` | 1 command | `train average --last 2` |
| 11 | `export` | 2 commands | `export convert` at float32 and at int8 |
| 12 | `parity` | 1 command | `export parity` on the float32 export |
| 13 | `serve` | in process | the FastAPI app through a test client: health, readiness, translate, a refusal, metrics |
| 14 | `robustness` | 1 command | `eval robustness --beam-size 1` with the converter attached |
| 15 | `evaluate` | 10 commands | nine `eval run` and one `eval report` |

The first failure ends the run; every later stage is `skipped` with the reason `an earlier stage failed`. Details: [Runbook 15: tiny pipeline](Runbook-15-Tiny-Pipeline).

## Design rules

These rules are enforced by the code, not only by convention.

### Training from scratch

Every model trains from random initialisation. Pretrained models are used only as evaluation baselines or synthetic-data generators whose outputs become training text. The Eole config validator (`src/rinchen/train/eole_cfg.py`) refuses `training.train_from` everywhere except in the resume file of a run and in the first attempt of a continuation, and `rinchen train launch --continue-from` accepts only a checkpoint that a `rinchen` command wrote, with the manifest that vouches for its files (`src/rinchen/train/continuation.py`).

### Sinusoidal positions and full attention

`model.embeddings.position_encoding_type` must be `SinusoidalInterleaved` (rule 7 of the validator), and the keys of rotary embeddings, relative position buckets, sliding windows, per-layer attention types and grouped-query attention are refused at any depth (`FORBIDDEN_KEYS`). Every Eole model config under `configs/eole/` states `SinusoidalInterleaved` (the two `ablation_*.yaml` files are matrices, not model configs). `CLAUDE.md` forbids relative, rotary, ALiBi, sliding-window and grouped-query attention in Eole models meant for CTranslate2.

### CTranslate2 export constraints

An export is made by CTranslate2's own converter in a subprocess with the GPU hidden, and is recorded and hashed (`rinchen.json` and `manifest.json`). `rinchen export parity` compares Eole greedy decoding with CTranslate2 greedy decoding on the CPU: at least 95 % exact outputs and, for float32, a mean log-probability difference of at most 1e-3 per token. The tag placement and the directions of a checkpoint are read back from its saved config and a statement that disagrees is refused. `compute_type="auto"` and `--device auto` are refused, because CTranslate2 would quantise to int8 on a CPU or pick the GPU.

### Closed configurations

Every configuration schema refuses unknown keys, and most read the bytes they hashed. A threshold of the tiny profile can be made stricter and never looser (`rinchen.config.tiny` refuses a lowered floor). See [Configuration](Configuration).

### Manifests

Every stage command writes a `manifest.json` last: the inputs with their SHA-256 taken before they were read, the outputs with their digests, the config digest, the seed, the code version and the resolved tool versions. An output directory that holds another stage's manifest is refused, and a reader trusts an export only through its manifest.

### Determinism

Seeds are fixed in the configurations (`seed: 1234` in `configs/base.yaml` and the profiles, the bootstrap seed `20261110` in `configs/eval/metrics.yaml`). Reports hold no timestamp, no duration, no absolute path and no environment value, so two runs give equal bytes: the tiny pipeline's `report.json` was byte-equal across directories, hash seeds, locales and time zones on one machine (recorded in [Runbook 15: tiny pipeline](Runbook-15-Tiny-Pipeline)). Cross-machine determinism is not verified.

### No GPU, no network by default

Eole and the CTranslate2 converter run as child processes with `CUDA_VISIBLE_DEVICES=""` unless a training config asks for GPUs (`src/rinchen/train/eole_run.py`, `src/rinchen/export/eole_ct2.py`). The children of `rinchen maintain check` and `rinchen tiny run` also get the Hugging Face libraries offline and no variable whose name ends in `_TOKEN`, `_SECRET`, `_PASSWORD` or `_API_KEY` (`child_environment` in `src/rinchen/maintain/commands.py`).

The commands that reach a remote service by design are `rinchen data fetch` for a non-local source, `rinchen eval suite fetch`, `rinchen release hub --upload` and the drift step of `rinchen maintain check`. A generator server (`rinchen synth run`, `rinchen eval run --generator`) is reached over HTTP at the address its config names, and the GlotLID, LaBSE and QE models of the filter are downloads that this project never made.

---

Last verified against repository commit `bfe3d20`.

Numbers are toy numbers: see [Verification Log](Verification-Log).
