# Data Policy

This page states the project's data rules, the tools that acquire data and build test sets, and what the code does to keep to the rules. It describes what the tools do and what the rules forbid, nothing else.

## The rules

The hard constraints of `CLAUDE.md` that concern data and models, in its words:

- "Train every Rinchen model from random init."
- "NEVER: Fine-tune, LoRA, or continue-train any pretrained model. External models only as evaluation baselines or synthetic-data generators whose outputs become training text."
- "NEVER: Use Inner Mongolian data, varieties, datasets, tools, or FLORES+ khk_Mong."
- "NEVER: Use galig/Latin informal Mongolian."
- "NEVER: Tune on FLORES+ devtest. Use FLORES+ dev for model selection only; report devtest."
- "Record every resolved package version and checkpoint hash in manifests/."

What they mean in practice:

- The training data is Mongolian (Khalkha) in the Cyrillic script and in the traditional Mongolian script (`mn_Mong`), paired with the nine partner languages of `configs/languages.yaml`. Mongolian written in Latin letters is not used, not even as noise.
- A pretrained model may translate text that then becomes training data (the synthetic-data generators of D6), or be a baseline that a Rinchen model is compared with (D13). Its weights never become the start of a Rinchen model. A continuation (D9) starts only from a checkpoint that Rinchen itself trained from random initialisation.
- FLORES+ `dev` may choose between models; `devtest` is only reported.

## What the code enforces

| Rule | Where | How |
| --- | --- | --- |
| no `khk_Mong` | `src/rinchen/eval/suite_rules.py`, `src/rinchen/eval/field_rules.py`, `src/rinchen/config/eval_suites.py` | the code `khk_Mong` is refused by name ("refused by name: Inner Mongolian data is never used"), whatever the registry holds; `rinchen eval suite build` exits 3 for it |
| `dev` for selection, `devtest` for reports | `src/rinchen/eval/suite_rules.py`, `src/rinchen/eval/suites.py` | each split has a purpose (`dev` selection, `devtest` and `test` report); `Suite.selection_view` accepts only a `dev` suite; `rinchen eval report` refuses a run over a `dev` suite |
| no training code reads a benchmark | `tests/unit/test_eval_devtest_guard.py` | a scan of every module outside `rinchen.eval` and the `eval` commands refuses an import of the suite readers |
| random initialisation | `src/rinchen/train/eole_cfg.py`, `src/rinchen/train/continuation.py` | `train_from` is refused except in a resume or a continuation, and a continuation needs a checkpoint with the manifest a `rinchen` command wrote |
| manifests | `src/rinchen/manifest/` | every stage command writes a `manifest.json` with the digests of its inputs and outputs and the resolved tool versions |

No code guard checks a source for Inner Mongolian or Latin-script Mongolian content at acquisition time: that is the job of the vetting described below.

## Acquiring data

`rinchen data fetch` and `rinchen data ls` work over a registry of sources (`src/rinchen/acquire/registry.py`). Each entry has an `id`, a `kind`, its languages and a URL or query. The kinds:

| Kind | Module | What it fetches |
| --- | --- | --- |
| `http` | `acquire/http.py` | one file, with resume through a `.part` file, retries with backoff and an optional SHA-256 check |
| `local` | `acquire/http.py` | a file of the checkout through a `local://` URL; no network |
| `opus` | `acquire/opus.py` | an OPUS corpus through the OPUS API |
| `hf` | `acquire/hf.py` | a Hugging Face dataset, streamed into Parquet shards |
| `commoncrawl` | `acquire/commoncrawl.py`, `acquire/warc.py` | WARC record ranges from the CommonCrawl index, with the article text extracted |

The real registry, `configs/data/sources.yaml`, is empty on purpose (`sources: []`). Its header records that six of seven candidate datasets reviewed in D1 were rejected (one for Latin-script Mongolian, the others for misalignment, mistranslation or encoding defects) and that the project builds its own dataset instead. The offline registries `configs/data/sources.tiny.yaml` and `configs/data/sources.tiny_parallel.yaml` hold only `kind: local` fixtures.

Fetched data goes to `data/raw/<source id>/`, which git ignores. A fetch of a source that is already there downloads it again: there is no skip by digest yet ([Runbook 01: acquisition](Runbook-01-Acquisition)).

### Adding a source

The procedure of [Runbook 01: acquisition](Runbook-01-Acquisition):

1. Vet the candidate: read at least 100 random sentence pairs (parallel data) or 100 random documents (monolingual data) for script correctness, translation fidelity and clean content. Any issue rejects the candidate.
2. Add an entry to `configs/data/sources.yaml` of one of the registry kinds.
3. Check it with `rinchen data ls`, then fetch it with `rinchen data fetch --source <id>`.
4. Record the result of the vetting, accepted or rejected, with the evidence, on the [Decisions](Decisions) page.

```bash
uv run --frozen --no-sync rinchen data ls
uv run --frozen --no-sync rinchen data fetch --source SOURCE_ID
```

No real source has been fetched in this project.

## Human test sets

`rinchen annotate` (D2) builds test sets from people rather than from existing datasets. A SQLite database holds the source segments; a small FastAPI app serves tasks to annotators; every item gets two independent translations by two different annotators, one review by a third annotator who did not translate it, and an adjudication when the two translations disagree (chrF under 40) or the review score is low (under 70). The export writes resolved items in the corpus schema (`jsonl`, `tsv` or `parquet`), and `rinchen eval suite build --benchmark human` turns an export into a suite of kind `human`.

Operational facts from [Runbook 02: human test sets](Runbook-02-Human-Testsets):

- At least three annotators are needed for any item to resolve.
- There is no login: an annotator is a name in the URL, so the app is for a small trusted group and binds `127.0.0.1` by default.
- The database is one SQLite file in WAL mode: copy it with its `-wal` and `-shm` files, or checkpoint first.

```bash
uv run --frozen --no-sync rinchen annotate init --db test.sqlite --annotators alice,bob,carol
uv run --frozen --no-sync rinchen annotate import --db test.sqlite --file items.jsonl --set myset
uv run --frozen --no-sync rinchen annotate serve --db test.sqlite
uv run --frozen --no-sync rinchen annotate export --db test.sqlite --set myset --format parquet --out myset.parquet
uv run --frozen --no-sync rinchen annotate agreement --db test.sqlite --set myset
```

No real human test set exists yet.

## Fixtures are not data

Every text in `tests/fixtures/` is generated or hand-written for tests: templated sentences (`tests/fixtures/parallel/`, regenerated by `scripts/build_parallel_fixtures.py`), pseudo-words (`tests/fixtures/spm/`) and placeholder text in the raw fixtures (the header of `configs/data/sources.tiny.yaml` warns that `sample.warc.gz` and `mn_news.html` hold English placeholder text). They prove that the machinery works and say nothing about translation quality.

---

Last verified against repository commit `bfe3d20`.
