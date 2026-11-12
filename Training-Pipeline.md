# Training Pipeline

This page follows a model from text to a CTranslate2 export, one milestone at a time: the tokenizer (D3), filtering and mining (D4), the script converter (D5), synthetic data (D6), ablations (D7), the teacher (D8), the document-level model (D9), distillation (D10) and the export (D11). For each stage it names the command, the configuration and what the command writes, and links the runbook that holds the history.

Read this first: only the tiny profile of each stage ever ran, on the CPU, on templated toy data. No real corpus, no real teacher and no GPU run exists. The numbers below are toy numbers recorded by the gates of each milestone; they prove that the machinery runs and rank nothing. The full-size configurations are tables of unmeasured priors.

## Overview

| Stage | Milestone | Commands | Configuration | Runbook |
| --- | --- | --- | --- | --- |
| Tokenizer | D3 | `rinchen spm train`, `spm check` | `configs/spm/*.yaml` | [Runbook 03: tokenizer](Runbook-03-Tokenizer) |
| Filtering and mining | D4 | `rinchen filter run`, `mine align` | `configs/data/filters.yaml` | [Runbook 04: filtering and mining](Runbook-04-Filtering-Mining) |
| Script converter | D5 | `rinchen convert-script build-data`, `train`, `export`, `apply`, `eval` | `configs/spm/converter_char.yaml`, `configs/eole/converter*.yaml` | [Runbook 05: script converter](Runbook-05-Script-Converter) |
| Synthetic data | D6 | `rinchen synth run` | `configs/data/synth.yaml` | [Runbook 06: synthetic data](Runbook-06-Synthetic) |
| Ablations | D7 | `rinchen train ablate` | `configs/eole/ablation_*.yaml`, `multilingual_*.yaml` | [Runbook 07: ablations](Runbook-07-Ablations) |
| Teacher | D8 | `rinchen train launch`, `train average` | `configs/eole/teacher*.yaml` | [Runbook 08: teacher](Runbook-08-Teacher) |
| Document level | D9 | `rinchen train docify`, `train launch --continue-from` | `configs/eole/teacher_doc*.yaml` | [Runbook 09: document level](Runbook-09-Document-Level) |
| Distillation | D10 | `rinchen distill export`, `generate`, `prepare`, `evaluate`, `train launch` | `configs/eole/student_*.yaml` | [Runbook 10: distillation](Runbook-10-Distillation) |
| Export | D11 | `rinchen export convert`, `parity`, `verify` | none (options only) | [Runbook 11: serving](Runbook-11-Serving) |

The commands' options are on [CLI Reference](CLI-Reference).

## Before the tokenizer: text and corpora

Raw text is normalised (`rinchen.text.normalize`: NFC, zero-width clean-up, whitespace, quotes, Cyrillic homoglyph repair) and split into sentences (`rinchen.split`) before anything is tokenised. A corpus is a Parquet file in the schema of `rinchen.corpus.schema`. No command builds a corpus from raw files: the tiny pipeline does it in process, and the corpus of a real run is not built yet.

## Tokenizer (D3)

`rinchen spm train --config configs/spm/<profile>.yaml` samples the per-language text files of `corpus_dir` with temperature balancing (`temperature: 0.3`) and trains a SentencePiece model at `<output_prefix>.model`. Every model keeps 118 reserved symbols as single pieces: ten direction tags (`<2khk_Cyrl>`, `<2mn_Mong>`, `<2eng_Latn>` and so on), eight structural tags (`<bt>`, `<ft>`, `<t>`, `</t>`, `<r>`, `</r>`, `<doc>`, `<sep>`) and 100 numbered placeholders (`src/rinchen/spm/symbols.py`). Byte fallback is on.

`rinchen spm check --model M --corpus-dir D` checks that every reserved symbol is one piece and that byte fallback is on, and prints the coverage per language; a failed check is exit 3. `spm train` writes no manifest.

Profiles: `tiny_1k` (1,000 pieces, the only one ever trained), `student_64k` and `teacher_128k` (schema-validated only). Recorded: the tiny model trains and checks in about 1 s, with coverage 1.0000 on its pseudo-word fixture.

```bash
uv run --frozen --no-sync rinchen spm train --config configs/spm/tiny_1k.yaml
uv run --frozen --no-sync rinchen spm check --model data/tiny/spm/tiny_1k.model --corpus-dir tests/fixtures/spm/tiny_corpus
```

## Filtering and mining (D4)

`rinchen filter run --corpus C` scores a corpus with the stages of `configs/data/filters.yaml` in order: `script_ratio` (share of each side in its language's scripts), `numbers` (the same multiset of digits on both sides), `length` (character ratio, and token ratio when a SentencePiece model is configured), `lid` (GlotLID), `minhash` (near-duplicates), `labse` (embedding cosine) and `qe` (MetricX-24 or CometKiwi; skipped without a scorer). It writes `scored.parquet` (every row with its scores and filter reason), `kept.parquet` and a manifest whose metrics hold the row counts and the count of each reason, under `data/clean/<corpus file stem>/` by default. `--dry-run` checks the configuration, the model files and the corpus and writes nothing.

`rinchen mine align --src A --tgt B --src-lang X --tgt-lang Y --corpus NAME` aligns two sentence files of one document pair (1-1, 1-2, 2-1, 2-2, 1-3 and 3-1 groups) and writes `data/mined/<corpus>/aligned.parquet` with its manifest.

Every threshold of `filters.yaml` is an unvalidated prior; no real corpus was filtered. GlotLID, LaBSE and the QE scorers were never downloaded: the tiny pipeline uses planted stand-ins for LaBSE and QE (`--qe-fake`) and skips `lid` by reason.

## Script converter (D5)

The converter turns Cyrillic Mongolian into the traditional script and back, one word at a time.

1. `rinchen convert-script build-data --pairs PAIRS.tsv` (or `--words` with the rule baseline) writes the eight corpus files of both directions and a manifest (default `data/script_conv/corpus`).
2. `rinchen convert-script train --profile tiny|full --data-dir D --run-dir R` trains the character SentencePiece model (`configs/spm/converter_char.yaml`), renders the Eole config and trains from random initialisation. `--dry-run` prints the two Eole commands and runs nothing; `--profile full` needs `--confirm-full`.
3. `rinchen convert-script export --run-dir R` writes a CTranslate2 model directory with the character model in it (default `R/ct2`).
4. `rinchen convert-script apply --model-dir M --target Mong|Cyrl [FILE]` converts a text; `rinchen convert-script eval --model-dir M --pairs P` prints `cer`, `word_accuracy`, `n`, `rule_fallbacks` and `invalid_outputs`.

The serving engine uses an export through `rinchen.script_conv.runtime.ScriptConverter` (`--script-converter-ct2` and `--script-converter-spm` of `translate`, `serve` and `eval robustness`).

Recorded: the rule baseline spells 237 of 1,022 held-out dictionary words exactly, and the tiny model memorises a 500-word fixture. It is a scaffold, not a quality converter; the full profile was never trained, and the checks that need real traditional-script text or a reader stay open.

## Synthetic data (D6)

`rinchen synth run JOB --input MONO.parquet` runs one job of `configs/data/synth.yaml`. A back-translation job (`bt_eng_khk`) keeps the real monolingual text as the target and has the generator write the source; a forward-translation job (`ft_khk_eng`) the other way round. The generator is an OpenAI-compatible vLLM server, a llama.cpp server or an NLLB-200 or MADLAD-400 model converted for CTranslate2. Each text gets several candidates; the selection keeps the best by script share, an optional QE floor (`--no-qe` skips it) and MBR with chrF. Output: `corpus.parquet` with rows of origin `bt` or `ft` (tagged `<bt>` or `<ft>` at training time), `counts.json` and a manifest under `data/synth/<JOB>/` by default; the shards under `shards-<fingerprint>/` make a rerun resume. `--dry-run` prints the plan and writes nothing.

No generator, server or GPU ever ran for this stage: every client was tested against fakes, and the tiny pipeline runs the real command against a fake chat server on the loopback address.

## Ablations (D7)

`rinchen train ablate --matrix M --corpus C ... --spm-model S --out-dir O` expands a matrix (`configs/eole/ablation_tiny.yaml` or `ablation_priors.yaml`) along its axes, the mixing temperature, the share of back-translated data and the place of the direction tag (`src` or `tgt`), and the seeds. For each variant it mixes the corpora with temperature weights, renders and validates the Eole config, trains it from random initialisation and scores its dev sets. The tables are `results.tsv`, `results.json` and `results.md`; a rerun reuses finished variants. `--prepare-only` writes each variant's data and `config.yaml` and trains nothing (the tiny pipeline uses it); `--dry-run` prints the statistics and the weights.

Recorded: the tiny ablation of two variants trains and is scored on the CPU, but the toy data saturates at chrF 96 to 99 and ranks nothing. `multilingual_proxy.yaml` and `ablation_priors.yaml` were never trained.

## Teacher (D8)

`rinchen train launch --config C --run-dir R` builds Eole's vocabulary and trains, in a run directory with a lock (one launch at a time), a `command.sh` an operator can read and rerun, `launch.json` and a manifest. A run resumes after any interruption from its newest complete checkpoint, and a finished run is not run again. Eole runs on the CPU unless the config, `--world-size` or `--gpu-ranks` say GPUs. `--write-only` writes the files and runs nothing.

`rinchen train average --checkpoint-dir R/ckpt --last N` averages the weights of the newest N complete checkpoints into one model for translating (Eole 0.6.4 has no averaging command, so the project has its own).

`configs/eole/teacher.yaml` is the master plan's teacher (hidden 1536, 24 encoder and 12 decoder layers, 16 heads, 8 GPUs): a table of unmeasured priors. Recorded: the tiny teacher (`teacher_tiny.yaml`) trains 200 CPU steps without NaN, its loss falls by at least 30 %, it resumes after a damaged checkpoint and is averaged. Everything on a GPU (bf16, multi-GPU, the size of a real checkpoint) is unmeasured.

## Document level (D9)

The document-level model continues the averaged teacher on windows of consecutive sentences.

1. `rinchen train docify --corpus C --spm-model S --config teacher_doc.yaml --out-dir O` cuts the documents of a corpus (rows with a document id and `seg_idx`) into windows of 2 to 4 sentences joined with `<sep>` and prefixed with `<doc>`, writes one corpus per direction, the validation windows and a `config.yaml` ready for the launch. `--dry-run` prints the windows and weights.
2. `rinchen train launch --config O/config.yaml --run-dir R --continue-from TEACHER` starts a new run from the teacher's weights (the optimiser starts fresh). The source must be a checkpoint of ours with its manifest.

At inference, `rinchen.infer.doc_chunker` translates a document in windows and falls back to sentence-level translation when a window's output does not line up (`rinchen translate --doc`).

Recorded: after 2,500 continuation steps the tiny document model decodes `<sep>`-aligned output for 0.982, 0.978 and 0.941 of held-out dev windows of 2, 3 and 4 sentences (the gate asks at least 0.9). The mix with sentence-level data and the real schedule are unmeasured.

## Distillation (D10)

1. `rinchen distill export --checkpoint T --spm-model S --tag-placement src --out-dir E` exports the teacher to CTranslate2 (the same command as `rinchen export convert`).
2. `rinchen distill generate --corpus C --teacher E --out-dir K` translates the authentic training sources with the teacher; the best hypothesis of each source becomes the KD target (`--n` above 1 votes among the n-best). It writes the KD corpus, counts, resumable shards and a manifest; `--dry-run` prints the plan.
3. `rinchen distill prepare --corpus C --kd K/... --spm-model S --config student_server.yaml --out-dir P` mixes the KD corpora with the originals by an exact integer ratio (`--mix 1:1` by default; KD rows are tagged `<ft>` unless `--no-kd-tag`) and writes the student's `config.yaml`.
4. `rinchen train launch --config P/config.yaml --run-dir R` trains the student from random initialisation.
5. `rinchen distill evaluate --checkpoint ... --corpus C --tag-placement src --out-dir V` scores a checkpoint on the dev rows with chrF and BLEU.

`student_server.yaml` (16 encoder and 3 decoder layers, 768 wide) and `student_edge.yaml` (12 and 2, 512 wide) are unmeasured priors. Recorded toy result: teacher chrF 98.20, student 98.58, the student's CTranslate2 export equal to Eole on 200 of 200 sentences; three seeds of the student span 1.9 chrF, so the toy ranks nothing.

## Export (D11)

`rinchen export convert --checkpoint CK --spm-model S --tag-placement src --out-dir E [--quantization float32|int8|float16|int8_float16]` runs CTranslate2's converter in a subprocess with the GPU hidden and writes `model.bin`, `shared_vocabulary.json`, `config.json`, a copy of the SentencePiece model as `spm.model`, the record `rinchen.json` (schema `rinchen.model/1`: the name, the directions, the languages and their tags, the tag placement, whether it is document-level, the quantization, the checkpoint it came from and the model's shape) and, last, `manifest.json`. The tag placement, the directions and the document level are read back from the checkpoint's saved config, and a statement that disagrees is refused.

`rinchen export parity --checkpoint CK --export E --corpus C --out-dir P` decodes the same dev lines greedily with Eole and CTranslate2 on the CPU and exits 4 unless at least 95 % are exact and, for float32, the mean absolute log-probability delta is at most 1e-3 per token.

`rinchen export verify E` checks a directory against its manifest and prints its record; every reader of an export (the engine, the service, the evaluation) runs the same check.

float32 is the parity reference and int8 the CPU product; float16 and int8_float16 are GPU products that never ran on a GPU. Recorded: strict parity 200 of 200 exact with a mean delta of 7.19e-7 per token, and an int8 chrF drop of -0.06 (the gate allows 1.0). The export is served as described on [Serving](Serving).

## The tiny pipeline runs all of it

`rinchen tiny run` chains these stages on fixtures in one command, from the corpus to the export, the service and the report. See [Getting Started](Getting-Started) and [Runbook 15: tiny pipeline](Runbook-15-Tiny-Pipeline).

---

Last verified against repository commit `bfe3d20`.

Numbers are toy numbers: see [Verification Log](Verification-Log).
