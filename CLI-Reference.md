# CLI Reference

This page lists every `rinchen` command and subcommand with its options. The help blocks are the real output of `uv run --frozen --no-sync rinchen <command> --help` at commit `bfe3d20`, run on the CPU with `CUDA_VISIBLE_DEVICES=""` and no network (measured here: all 57 commands exit 0 on `--help`).

Two things differ from what a terminal shows:

- The blocks were printed with `TYPER_USE_RICH=0` and `COLUMNS=100`, so they are plain text. In a normal terminal the same options are drawn inside boxes of line-drawing characters.
- A few options print their default as the absolute path of the checkout. That path is written here as `<project>` and is joined onto one line where the formatter had wrapped it.

The descriptions under each heading are read from the code of `src/rinchen/cli/`. The worked examples use only syntax that was checked with `--help` or `--dry-run`; none of them was run for real for this page.

## How to run a command

Run every command through uv from the repository root:

```bash
uv run --frozen --no-sync rinchen --help
```

`--frozen --no-sync` makes uv use the installed environment as it is. A plain `uv run` locks and syncs the project first (see [Runbook 14: maintenance](Runbook-14-Maintenance)), which is why the workflows use this form. `uv run rinchen ...` also works after `uv sync --frozen --group dev`.

Every command imports its group's code at start-up; `rinchen --help` alone takes about half a second (recorded in the D3 notes of [State](State), not re-measured here).

## Conventions shared by the commands

### Exit codes

Most commands map an error to an exit code in one place, `src/rinchen/cli/errors.py` (from the code):

| Code | Meaning | Error class |
| --- | --- | --- |
| 0 | the command did its work | none |
| 1 | any other failure, or the output cannot be written | any other `RinchenError`, or an output-side `OSError` |
| 2 | a bad option, configuration or model; an input that is refused before work starts | `ConfigError` |
| 3 | an input that is missing, unreadable or invalid; another stage's manifest in the output directory | `DataError` |
| 4 | an upstream failure (Eole, CTranslate2, a server, the Hub), or a measured failure of a command that has a threshold | `UpstreamError` |
| 130 | interrupted with Ctrl-C (typer's own code for `KeyboardInterrupt`) | none |

The message goes to standard error as one line, `error: <message>`. Commands that handle SIGTERM and SIGHUP themselves (`rinchen tiny run`, `rinchen maintain check`) exit with 143 and 129 for them (`src/rinchen/cli/maintain_signals.py`).

A few commands do not use that module: `rinchen data fetch` exits 2 when neither `--source` nor `--all` is given, `rinchen annotate export` exits 2 for an unknown `--format`, and `rinchen doctor` exits 1 when any check fails (from the code). The exact list of each command is in the "Exit codes" paragraph of its module docstring; the sections below repeat the ones that differ from the table.

### Rules that hold for every command

These rules are read from the code and the runbooks:

- No command picks a GPU by itself. A `--device` option takes `cpu` or `cuda` and the default is `cpu`; `auto` is refused because CTranslate2 would pick the GPU. `cuda` was never run in this project.
- A command that writes a directory writes a `manifest.json` in it last. A directory that already holds the manifest of another stage is refused (exit 3).
- An input file is hashed before it is read, and a file that changed between the hash and the read is refused.
- An export directory is used only when its manifest vouches for every file (`rinchen export verify` shows what a reader sees).
- A command that only measures (`eval robustness`, `eval run`, `eval report`) has no threshold and exits 0 whenever it measured. Thresholds live in the gates and in `rinchen tiny run`.

## Top level

The `rinchen` program has fifteen command groups and two plain commands (`translate`, `serve`). The groups are registered in `src/rinchen/cli/main.py`.

```text
Usage: rinchen [OPTIONS] COMMAND [ARGS]...

Options:
  --install-completion  Install completion for the current shell.
  --show-completion     Show completion for the current shell, to copy it or
                        customize the installation.
  --help                Show this message and exit.

Commands:
  translate       Translate text with a model of ours, one output line...
  serve           Serve translations over HTTP from an export of ours.
  data
  spm
  filter
  mine
  convert-script
  synth
  train
  distill
  export
  eval
  release
  maintain
  annotate
  doctor          Run every doctor check and print a summary; exit...
  tiny
```

## data

`rinchen data` lists and fetches raw data sources from a registry. `ls` reads the registry without fetching anything. `fetch` writes under `data/raw/<source id>/`. Without `--profile` the registry is `configs/data/sources.yaml`, which holds no source today; `--profile tiny` reads `configs/data/sources.tiny.yaml`, whose entries are all `kind: local` fixture files, so it makes no network request. Exit 2 when neither `--source` nor `--all` is given. Details: [Runbook 01: acquisition](Runbook-01-Acquisition).

```text
Usage: rinchen data [OPTIONS] COMMAND [ARGS]...

Options:
  --help  Show this message and exit.

Commands:
  fetch
  ls
```

### data fetch

```text
Usage: rinchen data fetch [OPTIONS]

Options:
  --source <str>   Fetch a single source by id.
  --all            Fetch every registered source.
  --profile <str>  Use this profile's registry (e.g. 'tiny' for offline
                   fixtures).
  --help           Show this message and exit.
```

### data ls

```text
Usage: rinchen data ls [OPTIONS]

Options:
  --profile <str>  Use this profile's registry.
  --help           Show this message and exit.
```

### Example: data

List the offline fixture registry:

```bash
uv run --frozen --no-sync rinchen data ls --profile tiny
```

## spm

`rinchen spm` trains and checks the SentencePiece models. `train` reads one file of `configs/spm/` and writes `<output_prefix>.model` and `.vocab`; it writes no manifest. `check` verifies that every reserved symbol is one piece, that byte fallback is on, and reports the coverage per language; a failed check is exit 3. Details: [Runbook 03: tokenizer](Runbook-03-Tokenizer).

```text
Usage: rinchen spm [OPTIONS] COMMAND [ARGS]...

Options:
  --help  Show this message and exit.

Commands:
  train
  check
```

### spm check

```text
Usage: rinchen spm check [OPTIONS]

Options:
  --model <path>              Trained .model file.  [required]
  --corpus-dir <path>         Directory of <language code>.txt files.
                              [required]
  --sample-lines <int range>  Lines per language to measure coverage on.
                              [default: 1000; x>=1]
  --help                      Show this message and exit.
```

### spm train

```text
Usage: rinchen spm train [OPTIONS]

Options:
  --config <path>  SentencePiece config, e.g. tiny_1k.yaml.  [required]
  --help           Show this message and exit.
```

### Example: spm

Train the tiny model of the fixtures (it writes under `data/tiny/spm/`, a git-ignored directory):

```bash
uv run --frozen --no-sync rinchen spm train --config configs/spm/tiny_1k.yaml
```

## filter

`rinchen filter run` scores a corpus Parquet file with the stages of `configs/data/filters.yaml` and writes the scored corpus (every row with its filter reason) and the kept corpus. The shipped stage list is `script_ratio`, `numbers`, `length`, `lid`, `minhash`, `labse` and `qe`: `lid` needs the GlotLID model file the config names (`models/lid/glotlid_v3.bin`), `labse` needs the LaBSE model, and `qe` is skipped by reason when no scorer can run (from the code, `src/rinchen/filter/pipeline.py`). None of those models was downloaded in this project. `--dry-run` checks the config, the model files and the corpus and writes nothing. Details: [Runbook 04: filtering and mining](Runbook-04-Filtering-Mining).

```text
Usage: rinchen filter [OPTIONS] COMMAND [ARGS]...

Options:
  --help  Show this message and exit.

Commands:
  run  Score a corpus with the configured stages and split it into the...
```

### filter run

```text
Usage: rinchen filter run [OPTIONS]

  Score a corpus with the configured stages and split it into the scored
  corpus (every row, with its filter reason) and the kept corpus. The corpus
  is held in memory: budget two to three times its size.

Options:
  --corpus <path>   Corpus Parquet file to filter.  [required]
  --config <path>   Filter pipeline config (YAML).  [default: <project>/configs/data/filters.yaml]
  --out-dir <path>  Output directory; default data/clean/<corpus file stem>.
  --force           Run even when inputs and config are unchanged.
  --dry-run         Check the config, the model files and the corpus, print
                    the stages, write nothing. A QE skip is shown only when it
                    can be known without importing torch (no scorer to build).
  --seed <int>      Recorded in the manifest only: the pipeline is
                    deterministic (minhash has its own seed in the config),
                    and the seed does not affect skipping.  [default: 0]
  --help            Show this message and exit.
```

### Example: filter

Check a corpus and the configuration without writing anything:

```bash
uv run --frozen --no-sync rinchen filter run --corpus CORPUS.parquet --dry-run
```

## mine

`rinchen mine align` aligns two sentence files, taken as one document pair, into a corpus of mined sentence pairs (a Vecalign-style aligner, `src/rinchen/mine/align.py`). Memory grows with the product of the two lengths. Details: [Runbook 04: filtering and mining](Runbook-04-Filtering-Mining).

```text
Usage: rinchen mine [OPTIONS] COMMAND [ARGS]...

Options:
  --help  Show this message and exit.

Commands:
  align  Align two sentence files into a corpus of mined sentence pairs.
```

### mine align

```text
Usage: rinchen mine align [OPTIONS]

  Align two sentence files into a corpus of mined sentence pairs.

  The files are taken as one document pair, so the alignment needs memory in
  proportion to the product of their lengths.

Options:
  --src <path>             Source text file, one sentence per line.
                           [required]
  --tgt <path>             Target text file, one sentence per line.
                           [required]
  --src-lang <str>         Source language code, e.g. khk_Cyrl.  [required]
  --tgt-lang <str>         Target language code, e.g. eng_Latn.  [required]
  --corpus <str>           Corpus name, recorded in every row and in the out
                           path.  [required]
  --out <path>             Output Parquet file; default
                           data/mined/<corpus>/aligned.parquet. The manifest
                           is written beside it as manifest.json.
  --max-k <int>            Largest group: a source and b target sentences are
                           grouped only if a + b <= max-k.  [default: 4]
  --skip-cost <float>      Cost of leaving one sentence unaligned.  [default:
                           0.9]
  --merge-penalty <float>  Extra cost per sentence beyond a 1-1 group.
                           [default: 0.3]
  --force                  Run even when inputs and parameters are unchanged.
  --help                   Show this message and exit.
```

### Example: mine

```bash
uv run --frozen --no-sync rinchen mine align --src SRC.txt --tgt TGT.txt --src-lang khk_Cyrl --tgt-lang eng_Latn --corpus my-corpus
```

## convert-script

`rinchen convert-script` builds, trains, exports, applies and scores the Cyrillic to traditional-script converter (D5). `build-data` writes the eight corpus files from word pairs; `train` trains a character SentencePiece model and then an Eole model from random initialisation (`--profile full` needs `--confirm-full`); `export` makes a CTranslate2 directory; `apply` converts a text; `eval` prints five lines (`cer`, `word_accuracy`, `n`, `rule_fallbacks`, `invalid_outputs`). Details: [Runbook 05: script converter](Runbook-05-Script-Converter).

```text
Usage: rinchen convert-script [OPTIONS] COMMAND [ARGS]...

Options:
  --help  Show this message and exit.

Commands:
  build-data  Write the train and valid corpora of both directions from...
  train       Train the character model, then the converter: the...
  export      Convert the trained checkpoint to a CTranslate2 model...
  apply       Convert a text to the target script and write it to...
  eval        Convert one side of each reference pair and print five...
```

### convert-script apply

```text
Usage: rinchen convert-script apply [OPTIONS] [FILE]

  Convert a text to the target script and write it to standard output exactly,
  with no newline added. The whole input is one text, its line breaks
  included. A summary of the words the model could not convert goes to
  standard error. The whole input is held in memory, in several copies.

Arguments:
  FILE  UTF-8 text file to convert; standard input when omitted.

Options:
  --model-dir <path>  Model directory written by `export` (or by hand).
                      [required]
  --target <str>      Script to convert to: Mong (traditional script) or Cyrl
                      (Cyrillic).  [required]
  --help              Show this message and exit.
```

### convert-script build-data

```text
Usage: rinchen convert-script build-data [OPTIONS]

  Write the train and valid corpora of both directions from Cyrillic and
  traditional-script word pairs.

Options:
  --pairs <path>            Real parallel word pairs: a UTF-8 TSV headed
                            'cyrillic<TAB>script', one pair per line.
  --words <path>            Cyrillic words, one per line, spelled by the rule
                            baseline: only the words its lexicon holds, unless
                            --allow-fallback.
  --out-dir <path>          Directory for the eight corpus files and the
                            manifest; default data/script_conv/corpus. It must
                            not be the input's directory.
  --valid-fraction <float>  Share of the pairs held out for validation, in (0,
                            0.5].  [default: 0.1]
  --seed <int>              Seed of the train and valid split.  [default:
                            1234]
  --allow-fallback          With --words: also keep the words the lexicon
                            lacks, spelled by the phonographic guess. A guess
                            is a weak training label.
  --help                    Show this message and exit.
```

### convert-script eval

```text
Usage: rinchen convert-script eval [OPTIONS]

  Convert one side of each reference pair and print five lines: the character
  error rate (`cer`), the share of exactly right words (`word_accuracy`), the
  number of words (`n`), and two counts of words whose model output was
  unusable: those the rules spelled instead (`rule_fallbacks`) and those that
  stayed as they were (`invalid_outputs`).

Options:
  --model-dir <path>  Model directory written by `export`.  [required]
  --pairs <path>      UTF-8 TSV headed 'cyrillic<TAB>script' of reference word
                      pairs.  [required]
  --target <str>      Script to convert to: Mong (traditional script) or Cyrl
                      (Cyrillic). Mong converts the Cyrillic side and is
                      scored against the script side; Cyrl the other way
                      round.  [default: Mong]
  --help              Show this message and exit.
```

### convert-script export

```text
Usage: rinchen convert-script export [OPTIONS]

  Convert the trained checkpoint to a CTranslate2 model directory and copy the
  character model into it, so that the directory is all `apply` and `eval`
  need.

Options:
  --run-dir <path>   Run directory of `train`.  [required]
  --config <path>    Eole config to read the checkpoint and the character
                     model from; default <run-dir>/converter.yaml.
  --out-dir <path>   Model directory to create; it must not exist. Default
                     <run-dir>/ct2. It also takes the manifest.
  --timeout <float>  Seconds after which the CTranslate2 converter is killed.
                     [default: 3600.0]
  --help             Show this message and exit.
```

### convert-script train

```text
Usage: rinchen convert-script train [OPTIONS]

  Train the character model, then the converter: the character model is
  trained and checked on the corpus words, the Eole config is rendered, and
  Eole builds the vocabulary and trains from random initialisation.

Options:
  --profile <str>        tiny: a CPU run that memorises a small fixture; full:
                         GPU.  [required]
  --data-dir <path>      Directory of the eight corpus files from build-data.
                         [required]
  --run-dir <path>       Directory for the run: converter.yaml, the
                         vocabulary, the checkpoints, the logs and the
                         manifest.  [required]
  --spm-config <path>    Character model config (vocab_size).  [default: <project>/configs/spm/converter_char.yaml]
  --spm-prefix <path>    Where the character model is written: <prefix>.model
                         and <prefix>.vocab. Default <run-dir>/converter_char.
  --threads <int range>  OpenMP and MKL threads of each Eole run.  [default:
                         2; x>=1]
  --dry-run              Check the corpus files, the configs and the run
                         directory, print the character model path, the config
                         path and the two Eole commands, and write and run
                         nothing.
  --confirm-full         Allow a real run of the full profile, which takes GPU
                         hours.
  --timeout <float>      Seconds after which each Eole command (the
                         vocabulary, then the training) is killed; no limit by
                         default.
  --help                 Show this message and exit.
```

### Example: convert-script

Check a corpus directory and a run directory, and print the two Eole commands, without training:

```bash
uv run --frozen --no-sync rinchen convert-script train --profile tiny --data-dir CORPUS_DIR --run-dir RUN_DIR --dry-run
```

## synth

`rinchen synth run` runs one synthetic-data job of `configs/data/synth.yaml` (back-translation or forward translation through a generator: a vLLM or llama.cpp server, or a CTranslate2 baseline) and writes its corpus, counts and manifest. Shards under `<out-dir>/shards-<fingerprint>/` make a rerun resume. No real generator was ever run in this project: the clients were tested against fakes. Details: [Runbook 06: synthetic data](Runbook-06-Synthetic).

```text
Usage: rinchen synth [OPTIONS] COMMAND [ARGS]...

Options:
  --help  Show this message and exit.

Commands:
  run  Run one synthetic-data job and write its corpus, counts and manifest.
```

### synth run

```text
Usage: rinchen synth run [OPTIONS] {JOB}

  Run one synthetic-data job and write its corpus, counts and manifest.

  The job's generator translates each text of the monolingual corpus, the best
  candidate of each text is kept, and a rerun resumes after the shards already
  generated (kept in <out-dir>/shards-<fingerprint>/). The monolingual rows
  are held in memory.

Arguments:
  JOB  Name of a job of the config, e.g. bt_eng_khk.  [required]

Options:
  --input <path>    Monolingual Parquet file (columns id, lang, text) to
                    translate.  [required]
  --config <path>   Synthetic-data config (YAML).  [default: <project>/configs/data/synth.yaml]
  --out-dir <path>  Output directory; default data/synth/<JOB>.
  --seed <int>      Part of the job fingerprint, which names the shard
                    directory, and recorded in the manifest.  [default: 0]
  --force           Generate every shard again instead of reusing the files.
  --dry-run         Print the job, the generator, the rows, the shards and the
                    fingerprint; build no model, write nothing.
  --no-qe           Skip the QE floor of the selection.
  --help            Show this message and exit.
```

### Example: synth

Print the plan of the job `bt_eng_khk` without building a model or writing anything:

```bash
uv run --frozen --no-sync rinchen synth run bt_eng_khk --input MONO.parquet --dry-run
```

## train

`rinchen train` holds the four training commands. `ablate` trains and scores every variant of an ablation matrix (`--prepare-only` writes the data and configs only); `launch` starts or resumes one Eole training in a run directory (`--write-only` writes `command.sh` and runs nothing; `--continue-from` starts a new run from a checkpoint of ours); `average` averages the newest complete checkpoints; `docify` cuts a corpus into document windows for the document-level continuation. Every model trains from random initialisation; `--continue-from` accepts only a checkpoint that a `rinchen` command wrote and vouched for. Details: [Runbook 07: ablations](Runbook-07-Ablations), [Runbook 08: teacher](Runbook-08-Teacher), [Runbook 09: document level](Runbook-09-Document-Level).

```text
Usage: rinchen train [OPTIONS] COMMAND [ARGS]...

Options:
  --help  Show this message and exit.

Commands:
  launch   Start or resume the Eole training of a config in a run directory.
  average  Average the weights of the newest complete checkpoints of a...
  docify   Cut a corpus into document windows for the continuation of the...
  ablate   Train every variant of an ablation matrix and score it on the...
```

### train ablate

```text
Usage: rinchen train ablate [OPTIONS]

  Train every variant of an ablation matrix and score it on the dev sets.

  Each variant gets its own mixture of the corpora, Eole config, checkpoint
  and dev scores. Variants run one after the other; a rerun reuses the ones
  already finished (variants/<id>/result.json), only scores a trained
  checkpoint whose evaluation failed (variants/<id>/train.json) and trains the
  rest. The tables are results.tsv, results.json and results.md in the output
  directory.

  With --prepare-only it writes the corpora, validation files and config.yaml
  of every variant and prints one line per variant: `prepared <id>:
  <config.yaml>`.

Options:
  --matrix <path>        Ablation matrix (YAML): the axes, the seeds and the
                         base Eole config.  [required]
  --corpus <path>        Corpus Parquet file; repeat it for more. Its train
                         rows train and its dev rows score the variants.
                         [required]
  --spm-model <path>     SentencePiece model every variant tokenises with.
                         [required]
  --out-dir <path>       Output directory: the variants, the result tables and
                         the manifest.  [required]
  --threads <int range>  OpenMP and MKL threads of each Eole run. Part of what
                         a finished variant is reused for, so a rerun needs
                         the same number. With --prepare-only nothing runs,
                         and it is only recorded in the manifest.  [default:
                         2; x>=1]
  --timeout <float>      Seconds after which each Eole command (the
                         vocabulary, the training, the translation) is killed;
                         no limit by default. Not with --prepare-only, which
                         runs none.
  --force                Train every variant again, instead of reusing
                         finished ones or only scoring ones that already
                         trained. Not with --prepare-only.
  --dry-run              Print the corpus statistics and, for each variant,
                         the corpora with their probabilities, integer weights
                         and upsampling; train and write nothing, not even the
                         output directory. Wins over --prepare-only.
  --prepare-only         Write each variant's corpora, validation files and
                         Eole config.yaml, exactly as a run would, and train
                         and score nothing. The manifest is of stage
                         train_prepare.
  --help                 Show this message and exit.
```

### train average

```text
Usage: rinchen train average [OPTIONS]

  Average the weights of the newest complete checkpoints of a run into one
  model.

  A plain mean of each floating-point tensor, written with the config and
  vocabulary of the newest checkpoint and a record of the sources
  (averaged_from.json). The result is for translating, not a checkpoint to
  resume from. A checkpoint directory with no launch.json that parses within
  three parent directories of its steps is refused (a guard against a mistake:
  that file is all that is checked).

Options:
  --checkpoint-dir <path>  The run's checkpoint directory
                           (training.model_path), which holds the step_<N>
                           directories.  [required]
  --last <int>             How many of the newest complete checkpoints to
                           average (2 or more).  [required]
  --out <path>             Directory to create for the averaged model;
                           default: 'averaged' beside the checkpoint
                           directory. An existing one is refused.
  --help                   Show this message and exit.
```

### train docify

```text
Usage: rinchen train docify [OPTIONS]

  Cut a corpus into document windows for the continuation of the teacher.

  Windows of consecutive sentences of one document, joined with <sep>, make
  one corpus per direction; the dev windows make the validation corpus;
  config.yaml is the base config with them, ready for `rinchen train launch
  --continue-from`. Train nothing.

Options:
  --corpus <path>                Corpus Parquet file with document ids and
                                 seg_idx; repeat it for more. Its train rows
                                 make the training windows and its dev rows
                                 the validation windows.  [required]
  --spm-model <path>             SentencePiece model the windows are measured
                                 and tokenised with.  [required]
  --config <path>                Base Eole config of the continuation (no
                                 corpora, no train_from, no reset_optim): the
                                 model and the optimiser options it states.
                                 [required]
  --out-dir <path>               Output directory: the corpora, the validation
                                 files, config.yaml and the manifest.
                                 [required]
  --min-size <int range>         Fewest sentences of a window the sizes are
                                 drawn from.  [default: 2; x>=1]
  --max-size <int range>         Most sentences of a window the sizes are
                                 drawn from.  [default: 4; x>=1]
  --max-pieces <int range>       Pieces a window may have on each side (the
                                 source counts the tag and <doc>). Default and
                                 ceiling: what the base config's filtertoolong
                                 keeps.  [x>=1]
  --temperature <float>          Mixing temperature over the directions: a
                                 direction weighs its window count to this
                                 power (1 is proportional, below 1 lifts the
                                 small ones).  [default: 1.0]
  --seed <int>                   Seed of the window sizes of the training
                                 windows.  [default: 1234]
  --dev-max-windows <int range>  Most validation windows of each direction
                                 (those with the smallest ids).  [default:
                                 1000; x>=1]
  --weight-total <int range>     What the integer weights of the corpora add
                                 up to.  [default: 100; x>=1]
  --dry-run                      Print the statistics, the windows and the
                                 weight of each direction; write nothing, not
                                 even the output directory.
  --help                         Show this message and exit.
```

### train launch

```text
Usage: rinchen train launch [OPTIONS]

  Start or resume the Eole training of a config in a run directory.

  A run resumes after any interruption from its newest complete checkpoint;
  the config may change only its train_steps. A finished run is not run again.
  Only one launch at a time works in a run directory. Eole runs on the CPU
  unless the config (or --world-size and --gpu-ranks) says GPUs. With
  --continue-from the run is a new one that continues a checkpoint of ours
  (give the option again to resume it).

Options:
  --config <path>               Eole training config (YAML) to launch.
                                [required]
  --run-dir <path>              Run directory: the launcher's files,
                                command.sh, launch.json and the manifest go
                                here, and the config's model_path must lie in
                                it.  [required]
  --world-size <int range>      Replaces training.world_size (the total number
                                of GPU processes).  [x>=1]
  --gpu-ranks <str>             Replaces training.gpu_ranks: distinct GPU
                                numbers separated by commas, such as 0,1,2,3
                                (spaces are fine). Independent of --world-
                                size.
  --threads <int range>         OpenMP and MKL threads of each Eole run.
                                [default: 2; x>=1]
  --timeout <float>             Seconds after which each Eole command is
                                killed; no limit by default.
  --cuda-visible-devices <str>  GPU numbers a GPU run sees (exported as
                                CUDA_VISIBLE_DEVICES), at least one per rank,
                                such as 0,1,2,3. A run without a GPU hides
                                them all.
  --write-only                  Write command.sh, the attempt's config and
                                launch.json, print the path of command.sh, and
                                run nothing.
  --continue-from <path>        Start the run from a checkpoint of ours: the
                                final step_<N> directory of a finished run, or
                                a directory `train average` wrote, each with
                                the manifest its command wrote (checked
                                against the files). The weights only; the
                                optimizer starts fresh and the config must
                                state its options.
  --help                        Show this message and exit.
```

### Example: train

Write the launch script of a config and run nothing:

```bash
uv run --frozen --no-sync rinchen train launch --config CONFIG.yaml --run-dir RUN_DIR --write-only
```

## distill

`rinchen distill` holds the distillation commands of D10. `export` converts a checkpoint of ours to CTranslate2 (the same command as `rinchen export convert`); `generate` translates the authentic training sources with the teacher into a KD corpus; `prepare` mixes KD text with the original corpora by an exact integer ratio and writes the student's config; `evaluate` scores a checkpoint on the dev rows with chrF and BLEU. Details: [Runbook 10: distillation](Runbook-10-Distillation).

```text
Usage: rinchen distill [OPTIONS] COMMAND [ARGS]...

Options:
  --help  Show this message and exit.

Commands:
  export    Export a checkpoint of ours to a CTranslate2 directory with a...
  generate  Translate the authentic training sources with the teacher...
  prepare   Prepare the data and the config of a student trained on KD...
  evaluate  Score a checkpoint on the dev rows of the corpus files: chrF...
```

### distill evaluate

```text
Usage: rinchen distill evaluate [OPTIONS]

  Score a checkpoint on the dev rows of the corpus files: chrF and BLEU per
  direction.

  The checkpoint need not have a manifest: a baseline or a foreign model may
  be evaluated. The prediction runs on the CPU with the GPU hidden, no test
  row is read, and two runs of one model with the same inputs write the same
  result.json.

Options:
  --checkpoint <path>        The model directory to score: a step_<N>
                             directory, an averaged directory or a run's ckpt
                             directory.  [required]
  --spm-model <path>         The SentencePiece model the checkpoint was
                             trained with.  [required]
  --corpus <path>            Corpus Parquet file; repeat it for more. Its dev
                             rows are scored, for the directions its train
                             rows have.  [required]
  --tag-placement <src|tgt>  Where the direction tag goes: in the source (src)
                             or as a forced prefix of the target (tgt); the
                             one the checkpoint was trained with (refused when
                             its saved config records the other).  [required]
  --out-dir <path>           Output directory: the result, the hypotheses,
                             Eole's files and the manifest.  [required]
  --max-lines <int range>    Most dev lines of each direction (those with the
                             smallest ids).  [default: 1000; x>=1]
  --threads <int range>      OpenMP and MKL threads of the prediction.
                             [default: 2; x>=1]
  --timeout <float>          Seconds after which the prediction is killed;
                             default: no limit.
  --help                     Show this message and exit.
```

### distill export

```text
Usage: rinchen distill export [OPTIONS]

  Export a checkpoint of ours to a CTranslate2 directory with a record and a
  manifest.

  The converter runs as a process of its own with the GPU hidden; the
  checkpoint is never written. The output directory holds the five files of
  the export and the manifest that vouches for them.

Options:
  --checkpoint <path>             The final step_<N> directory of a finished
                                  `rinchen train launch` run, or a directory
                                  `rinchen train average` wrote.  [required]
  --spm-model <path>              The SentencePiece model the checkpoint was
                                  trained with.  [required]
  --tag-placement <src|tgt>       Where the direction tag goes: in the source
                                  (src) or as a forced prefix of the target
                                  (tgt). The export records it; it is refused
                                  when the checkpoint's saved config records
                                  the other placement.  [required]
  --out-dir <path>                Output directory; it must not exist (the
                                  converter makes it).  [required]
  --quantization <str>            What the converter stores: float32, float16,
                                  int8, int8_float16. float32 is the parity
                                  reference, int8 the CPU product; float16 and
                                  int8_float16 are GPU products that were
                                  never run on a GPU.  [default: float32]
  --direction <str>               A direction the model was trained for,
                                  <src>-<tgt> (repeatable). The saved config
                                  names them in its corpora and a statement
                                  must equal them; needed only when it names
                                  none.
  --document-level / --no-document-level
                                  Whether the model decodes <doc> windows. The
                                  saved config says when its corpora do and a
                                  statement must equal it; default: that, else
                                  false.
  --name <str>                    The model's name: 1 to 64 characters of
                                  letters, digits, '.', '_' and '-'. Default:
                                  rinchen- and 12 hexadecimal digits of the
                                  SHA-256 of model.bin.
  --timeout <float>               Seconds the converter may run before it is
                                  killed; default: no limit.
  --help                          Show this message and exit.
```

### distill generate

```text
Usage: rinchen distill generate [OPTIONS]

  Translate the authentic training sources with the teacher into a KD corpus.

  The best hypothesis of each source is the KD target; the shards are work
  files, so a rerun resumes after the ones already written. The corpus files
  are read whole.

Options:
  --corpus <path>                 Corpus Parquet file; repeat it for more. Its
                                  authentic training rows are the sources.
                                  [required]
  --teacher <path>                The export of the teacher that `rinchen
                                  distill export` wrote.  [required]
  --out-dir <path>                Output directory: the KD corpus, the counts,
                                  the shards and the manifest.  [required]
  --direction <str>               A direction <src_lang>-<tgt_lang> to
                                  translate (repeat it for more); default:
                                  every direction that has authentic training
                                  rows.
  --beam-size <int range>         Beam size of the teacher.  [default: 4;
                                  x>=1]
  --n <int range>                 Hypotheses kept per source, at most the beam
                                  size; above 1 the selection votes among
                                  them.  [default: 1; x>=1]
  --max-decoding-length <int range>
                                  Pieces a hypothesis may have, the end token
                                  included.  [default: 256; x>=1]
  --max-source-pieces <int range>
                                  Longest source sent to the teacher, in
                                  pieces; at most 1023.  [default: 256; x>=1]
  --batch-size <int range>        Sources the library decodes together.
                                  [default: 64; x>=1]
  --shard-size <int range>        Sources per shard, the unit of resuming.
                                  [default: 512; x>=1]
  --device <cpu|cuda>             Where CTranslate2 runs; never auto, which
                                  would pick the GPU.  [default: cpu]
  --compute-type <str>            CTranslate2's compute type, such as default
                                  or int8.  [default: default]
  --threads <int range>           Intra-op threads of CTranslate2.  [default:
                                  1; x>=1]
  --seed <int>                    Names the shard directory with the other
                                  inputs; recorded in the manifest.  [default:
                                  1234]
  --name <str>                    The corpus label is ft:<name>; 1 to 64 of
                                  A-Z a-z 0-9 . _ -. Default: rinchen- and 12
                                  hex characters of the hash of model.bin.
  --selection-config <path>       Synth config whose `selection` section
                                  decides what is kept.  [default: <project>/configs/data/synth.yaml]
  --qe                            Also drop the candidates the QE scorer rates
                                  poorly; refused when the scorer cannot run.
  --force                         Translate every shard again instead of
                                  reusing the files.
  --dry-run                       Print the plan; build no teacher and write
                                  nothing, not even the output directory.
  --help                          Show this message and exit.
```

### distill prepare

```text
Usage: rinchen distill prepare [OPTIONS]

  Prepare the data and the config of a student trained on KD text mixed with
  the originals.

  The original corpora and the KD corpora of the teacher are mixed by an exact
  integer ratio; the validation corpus is cut with the student's own
  SentencePiece model and config.yaml is the student's base config with them,
  ready for `rinchen train launch`. Train nothing.

Options:
  --corpus <path>              Corpus Parquet file; repeat it for more. Its
                               train rows are the original corpora and its dev
                               rows the validation.  [required]
  --kd <path>                  KD corpus Parquet file written by `distill
                               generate`, with its manifest.json beside it;
                               repeat it for more.  [required]
  --spm-model <path>           The student's SentencePiece model (not
                               necessarily the teacher's).  [required]
  --config <path>              Base Eole config of the student (no corpora, no
                               train_from, no reset_optim): its shape and
                               recipe.  [required]
  --out-dir <path>             Output directory: the corpora, the validation
                               files, config.yaml and the manifest.
                               [required]
  --mix <str>                  K:O, two positive whole numbers: in every
                               direction K/(K+O) of the examples drawn come
                               from the KD corpus.  [default: 1:1]
  --no-kd-tag                  Leave the KD corpora without the origin tag
                               <ft> (not recommended).
  --tag-placement <src|tgt>    Where the direction tag goes: in the source
                               (src) or as a forced prefix of the target
                               (tgt).  [default: src]
  --bt-ratio <float>           Back-translated rows per authentic row of a
                               direction (D7's ratio).  [default: 0.0]
  --temperature <float>        Mixing temperature over the directions of the
                               original corpora: a direction weighs its rows
                               to this power (1 is proportional, below 1 lifts
                               the small ones).  [default: 1.0]
  --seed <int>                 Seed of the back-translated subsample and of
                               the training.  [default: 1234]
  --dev-max-lines <int range>  Most validation lines of each direction (those
                               with the smallest ids).  [default: 1000; x>=1]
  --weight-total <int range>   What the integer weights of the original
                               corpora add up to.  [default: 100; x>=1]
  --dry-run                    Print the statistics, the weights and the
                               repeat factors; write nothing, not even the
                               output directory.
  --help                       Show this message and exit.
```

### Example: distill

Print the plan of a KD generation without building the teacher or writing anything:

```bash
uv run --frozen --no-sync rinchen distill generate --corpus CORPUS.parquet --teacher TEACHER_EXPORT --out-dir KD_DIR --dry-run
```

## export

`rinchen export` makes and checks CTranslate2 exports (D11). `convert` writes `model.bin`, `shared_vocabulary.json`, `config.json`, `spm.model` and the record `rinchen.json`, then the manifest; `parity` decodes the same dev lines with Eole and CTranslate2, greedy, on the CPU, and exits 4 when the exact share is under 0.95 or, for a float32 export, the mean log-probability delta is over 1e-3 per token; `verify` checks a directory against its manifest and writes nothing. Details: [Runbook 11: serving](Runbook-11-Serving).

```text
Usage: rinchen export [OPTIONS] COMMAND [ARGS]...

Options:
  --help  Show this message and exit.

Commands:
  convert  Export a checkpoint of ours to a CTranslate2 directory with a...
  parity   Check an export against its checkpoint: the same dev lines...
  verify   Check an export directory against its manifest and print what...
```

### export convert

```text
Usage: rinchen export convert [OPTIONS]

  Export a checkpoint of ours to a CTranslate2 directory with a record and a
  manifest.

  The converter runs as a process of its own with the GPU hidden; the
  checkpoint is never written. The output directory holds the five files of
  the export and the manifest that vouches for them.

Options:
  --checkpoint <path>             The final step_<N> directory of a finished
                                  `rinchen train launch` run, or a directory
                                  `rinchen train average` wrote.  [required]
  --spm-model <path>              The SentencePiece model the checkpoint was
                                  trained with.  [required]
  --tag-placement <src|tgt>       Where the direction tag goes: in the source
                                  (src) or as a forced prefix of the target
                                  (tgt). The export records it; it is refused
                                  when the checkpoint's saved config records
                                  the other placement.  [required]
  --out-dir <path>                Output directory; it must not exist (the
                                  converter makes it).  [required]
  --quantization <str>            What the converter stores: float32, float16,
                                  int8, int8_float16. float32 is the parity
                                  reference, int8 the CPU product; float16 and
                                  int8_float16 are GPU products that were
                                  never run on a GPU.  [default: float32]
  --direction <str>               A direction the model was trained for,
                                  <src>-<tgt> (repeatable). The saved config
                                  names them in its corpora and a statement
                                  must equal them; needed only when it names
                                  none.
  --document-level / --no-document-level
                                  Whether the model decodes <doc> windows. The
                                  saved config says when its corpora do and a
                                  statement must equal it; default: that, else
                                  false.
  --name <str>                    The model's name: 1 to 64 characters of
                                  letters, digits, '.', '_' and '-'. Default:
                                  rinchen- and 12 hexadecimal digits of the
                                  SHA-256 of model.bin.
  --timeout <float>               Seconds the converter may run before it is
                                  killed; default: no limit.
  --help                          Show this message and exit.
```

### export parity

```text
Usage: rinchen export parity [OPTIONS]

  Check an export against its checkpoint: the same dev lines through Eole and
  CTranslate2.

  Both run greedy on the CPU with the GPU hidden. Exit 0 when the exact share
  reaches 0.95 and, for a float32 export, the mean log-probability delta stays
  within 1e-3 per token; exit 4 when it does not.

Options:
  --checkpoint <path>      The model directory the export was made from (the
                           weights Eole loads).  [required]
  --export <path>          The export directory `rinchen export convert`
                           wrote.  [required]
  --corpus <path>          Corpus Parquet file; repeat it for more. Its dev
                           rows are translated, for every direction of the
                           export.  [required]
  --out-dir <path>         Output directory: the result, Eole's files and the
                           manifest.  [required]
  --max-lines <int range>  Most dev lines of each direction (those with the
                           smallest ids).  [default: 50; x>=1]
  --threads <int range>    OpenMP and MKL threads of Eole, and the threads of
                           CTranslate2.  [default: 2; x>=1]
  --timeout <float>        Seconds after which the Eole run is killed;
                           default: no limit.
  --help                   Show this message and exit.
```

### export verify

```text
Usage: rinchen export verify [OPTIONS] {directory}

  Check an export directory against its manifest and print what its record
  says.

  Nothing is written. A directory that is not vouched for is refused with the
  reason.

Arguments:
  directory  The export directory `rinchen export convert` made.  [required]

Options:
  --help  Show this message and exit.
```

### Example: export

Check an export directory and print its record:

```bash
uv run --frozen --no-sync rinchen export verify EXPORT_DIR
```

## eval

`rinchen eval` measures. `robustness` scores numbers, placeholders, names, glossary terms, script purity and a traditional-script source (D12); `run` scores one system over a suite with BLEU, chrF and chrF++ and 95 % bootstrap intervals (D13); `report` builds `report.json` and `report.md` with paired comparisons; `suite fetch` is the only command of the group that reaches the network (never run in this project), `suite build` turns local files into a suite file and refuses `khk_Mong` by name, and `suite inspect` prints what a suite is. None of them has a threshold: exit 0 whenever they measured. Details: [Runbook 12: robustness](Runbook-12-Robustness), [Runbook 13: release](Runbook-13-Release).

```text
Usage: rinchen eval [OPTIONS] COMMAND [ARGS]...

Options:
  --help  Show this message and exit.

Commands:
  robustness  Measure numbers, placeholders, names, terms, script purity...
  run         Score one system over an evaluation suite: BLEU, chrF and...
  report      Write the report of runs of `rinchen eval run`: scores with...
  suite
```

### eval report

```text
Usage: rinchen eval report [OPTIONS]

  Write the report of runs of `rinchen eval run`: scores with intervals,
  paired comparisons, targets.

  The comparisons are recomputed from the suites and the outputs. It measures
  and has no threshold: exit 0 whenever it measured.

Options:
  --run <path>             A run directory `rinchen eval run` wrote
                           (repeatable, at least one).  [required]
  --suite <path>           A suite file a run scored (repeatable); matched to
                           the runs by SHA-256.  [required]
  --out-dir <path>         Output directory: report.json, report.md and
                           manifest.json.  [required]
  --baseline <str>         The system the others are compared with. Default:
                           the metrics config's baseline_system.
  --metrics-config <path>  The metrics, bootstrap settings and targets (YAML).
                           [default: <project>/configs/eval/metrics.yaml]
  --help                   Show this message and exit.
```

### eval robustness

```text
Usage: rinchen eval robustness [OPTIONS]

  Measure numbers, placeholders, names, terms, script purity and a
  traditional-script source.

  The suite is scored with what the engine writes for it (--model) or with the
  hypotheses of a file (--hypotheses). It measures and has no threshold: exit
  0 whenever it measured.

Options:
  --suite <path>                  The robustness suite file (JSON).
                                  [required]
  --out-dir <path>                Output directory: the result, the report,
                                  the hypotheses and the manifest.  [required]
  --model <path>                  The export directory `rinchen export
                                  convert` made; the engine translates.  [env
                                  var: RINCHEN_MODEL]
  --hypotheses <path>             A hypotheses file (JSON Lines) instead of a
                                  model: what some system wrote for every
                                  request of the suite.
  --system <str>                  Name of the system, 1 to 64 characters:
                                  letters, digits, '.', '_' and '-'. Default:
                                  the name of the export, or the stem of the
                                  hypotheses file.
  --beam-size 1..8                Beam width, 1 to 8 (--model).  [default: 4;
                                  1<=x<=8]
  --max-decoding-length <int range>
                                  Longest hypothesis, in pieces (--model).
                                  [default: 256; x>=1]
  --script-mask <retry|always|off>
                                  retry decodes again, with the other scripts
                                  suppressed, an output that is not in the
                                  target's script; always suppresses them
                                  throughout; off never.  [default: retry]
  --device <cpu|cuda>             Where CTranslate2 runs; never auto, which
                                  would pick the GPU.  [default: cpu]
  --threads <int range>           Threads CTranslate2 uses per batch
                                  (--model).  [default: 1; x>=1]
  --script-converter-ct2 <path>   D5's script converter, its CTranslate2
                                  directory (with the next option).
  --script-converter-spm <path>   D5's script converter, its SentencePiece
                                  model (with the previous option).
  --help                          Show this message and exit.
```

### eval run

```text
Usage: rinchen eval run [OPTIONS]

  Score one system over an evaluation suite: BLEU, chrF and chrF++ with 95 %
  intervals.

  The system is a Rinchen export (--model), a baseline generator (--generator)
  or a file of outputs (--hypotheses). It measures and has no threshold: exit
  0 whenever it measured.

Options:
  --suite <path>                  The evaluation suite file (JSON).
                                  [required]
  --out-dir <path>                Output directory: the run goes into <out-
                                  dir>/<suite>/<system>/.  [required]
  --model <path>                  The export directory `rinchen export
                                  convert` made; the engine translates.  [env
                                  var: RINCHEN_MODEL]
  --generator <str>               A baseline of the generators configuration
                                  (CTranslate2 or a server).
  --hypotheses <path>             A hypotheses file (JSON Lines): what some
                                  system wrote for the suite.
  --generators-config <path>      The generators (YAML), with --generator.
                                  Default: configs/data/synth.yaml.
  --system <str>                  Name of the system, 1 to 64 characters:
                                  letters, digits, '.', '_' and '-'. Default:
                                  the name of the export, of the generator or
                                  the stem of the file.
  --direction <str>               Run only this direction of the suite
                                  (repeatable); the others are not_selected.
  --beam-size 1..8                Beam width, 1 to 8 (--model; 4).  [1<=x<=8]
  --max-decoding-length <int range>
                                  Longest hypothesis, in pieces (--model;
                                  256).  [x>=1]
  --script-mask <retry|always|off>
                                  retry, always or off: how output in another
                                  script is suppressed (--model; retry).
  --device <cpu|cuda>             Where CTranslate2 runs; never auto, which
                                  would pick the GPU (--model; cpu).
  --threads <int range>           Threads CTranslate2 uses per batch (--model;
                                  1).  [x>=1]
  --robustness <path>             The output directory of `rinchen eval
                                  robustness` of the same system.
  --segment-scores <str>          METRIC=FILE: per-segment scores of comet22,
                                  metricx24 or metricx24_qe (--hypotheses).
  --resamples <int>               Bootstrap resamples, at least 100. Default:
                                  the metrics config's.
  --seed <int>                    Bootstrap seed. Default: the metrics
                                  config's.
  --metrics-config <path>         The metrics and bootstrap settings (YAML).
                                  [default: <project>/configs/eval/metrics.yaml]
  --help                          Show this message and exit.
```

### eval suite

```text
Usage: rinchen eval suite [OPTIONS] COMMAND [ARGS]...

Options:
  --help  Show this message and exit.

Commands:
  fetch    Fetch a benchmark from the Hub as Parquet shards, one...
  build    Build an evaluation suite from shards, text files or the...
  inspect  Print what a suite file is: name, kind, split, purpose,...
```

### eval suite build

```text
Usage: rinchen eval suite build [OPTIONS]

  Build an evaluation suite from shards, text files or the export of a human
  set.

  Every input is hashed before it is read; the manifest is written last.

Options:
  --benchmark <str>               A benchmark of the configuration, or human.
                                  [required]
  --from <path>                   Shards or text files of the benchmark (a
                                  directory), or the export of a human set (a
                                  file).  [required]
  --out-dir <path>                Output directory: the suite and the
                                  manifest.  [required]
  --split <str>                   A split of the benchmark (human: test).
  --name <str>                    Name of the suite and its file; default
                                  <benchmark>-<split>.
  --kind <benchmark|human|fixture>
                                  benchmark (default) or fixture; human for
                                  human only.
  --config <path>                 The benchmarks (YAML); not read for human.
                                  [default: <project>/configs/eval/suites.yaml]
  --help                          Show this message and exit.
```

### eval suite fetch

```text
Usage: rinchen eval suite fetch [OPTIONS]

  Fetch a benchmark from the Hub as Parquet shards, one directory per
  language.

  The only step that reaches the network; the revision must be pinned
  (--revision or the configuration) unless --unpinned.

Options:
  --benchmark <str>  A benchmark of the configuration.  [required]
  --split <str>      A split of the benchmark: dev or devtest.  [required]
  --out-dir <path>   Output directory: <split>/<language>/shard-*.parquet.
                     [required]
  --revision <str>   The commit of the dataset to fetch: 40 lowercase
                     hexadecimal characters.
  --unpinned         Fetch the dataset as it is now; the suites built from it
                     say so.
  --config <path>    The benchmarks (YAML).  [default: <project>/configs/eval/suites.yaml]
  --help             Show this message and exit.
```

### eval suite inspect

```text
Usage: rinchen eval suite inspect [OPTIONS]

  Print what a suite file is: name, kind, split, purpose, digest, rows and
  directions.

Options:
  --suite <path>  The suite file (JSON).  [required]
  --help          Show this message and exit.
```

### Example: eval

Print what a suite file holds:

```bash
uv run --frozen --no-sync rinchen eval suite inspect --suite SUITE.json
```

## release

`rinchen release` stages a release and plans its upload (D13). `stage` copies the export's files, the report, the model card (`README.md`) and the release record into one directory; `hub` lists the nine files with sizes and digests and refuses a stray file, a token-like line or an absolute local path. `hub` is a dry run unless `--upload` is given; `--upload` needs `HF_TOKEN` in the environment and creates the repository private. The upload was never run in this project. Details: [Runbook 13: release](Runbook-13-Release).

```text
Usage: rinchen release [OPTIONS] COMMAND [ARGS]...

Options:
  --help  Show this message and exit.

Commands:
  stage  Stage a release: the export's files, the report, the model card...
  hub    Plan the upload of a staged release to the Hub: a dry run unless...
```

### release hub

```text
Usage: rinchen release hub [OPTIONS]

  Plan the upload of a staged release to the Hub: a dry run unless --upload is
  given.

  The plan lists the nine files with their sizes and digests and refuses a
  stage that holds a stray file, a token or an absolute local path. With
  --upload the repository is created private and one commit holds the nine
  files; the token is read from HF_TOKEN and is never printed or written.

Options:
  --stage <path>    The directory `rinchen release stage` wrote: nine files
                    and manifest.json.  [required]
  --repo-id <str>   The repository the release is for, ORG/NAME.  [required]
  --out-dir <path>  Output directory: hub_plan.json, after an upload
                    hub_commit.json, and manifest.json.  [required]
  --upload          Upload for real. Needs the environment variable HF_TOKEN.
                    Without it nothing is sent: the command is a dry run.
  --public          Make the repository public when it is created. The default
                    is private.
  --help            Show this message and exit.
```

### release stage

```text
Usage: rinchen release stage [OPTIONS]

  Stage a release: the export's files, the report, the model card and the
  release record.

  The report must be the one of this export: a system of the kind rinchen with
  the export's digests. Nothing is uploaded.

Options:
  --export <path>      The export directory `rinchen export convert` wrote.
                       [required]
  --report-dir <path>  The directory `rinchen eval report` wrote:
                       manifest.json, report.json and report.md.  [required]
  --system <str>       The system of the report that is this export; the card
                       describes it.  [required]
  --repo-id <str>      The repository the release is for, ORG/NAME.
                       [required]
  --out-dir <path>     Output directory: the nine files of the release and
                       manifest.json (not uploaded).  [required]
  --help               Show this message and exit.
```

### Example: release

Plan the upload of a staged release (a dry run: nothing is sent):

```bash
uv run --frozen --no-sync rinchen release hub --stage STAGE_DIR --repo-id ORG/NAME --out-dir PLAN_DIR
```

## maintain

`rinchen maintain check` checks the stack: the doctor's CPU checks, `uv lock --check`, the installed packages against `uv.lock`, the dependency drift table from `uv lock --upgrade --dry-run` (the only step that queries a package index) and the parity reruns. It only reads the project and writes `maintain_report.json`, `maintain_report.md` and `manifest.json`. See [Maintenance](Maintenance) and [Runbook 14: maintenance](Runbook-14-Maintenance).

```text
Usage: rinchen maintain [OPTIONS] COMMAND [ARGS]...

Options:
  --help  Show this message and exit.

Commands:
  check  Check the stack: the doctor, the lock, the installed packages,...
```

### maintain check

```text
Usage: rinchen maintain check [OPTIONS]

  Check the stack: the doctor, the lock, the installed packages, the
  dependency drift and the parity reruns.

  Writes maintain_report.json, maintain_report.md and manifest.json, and only
  reads the project.

  Exit codes: 0 when the run is ok or drift; 4 when it fails (or drifts, with
  --fail-on-drift); 2 for a bad option or configuration; 3 for a missing or
  invalid pyproject.toml or uv.lock; 1 when the output cannot be written; 130
  when interrupted.

Options:
  --out-dir <path>      Output directory: the report, its summary, the logs
                        and manifest.json.  [required]
  --cadence <str>       Which reruns are due: `nightly` (the cheap ones) or
                        `weekly` (all of them).  [default: nightly]
  --config <path>       The pin rules, the uv argument lists and the reruns
                        (YAML).  [default: <project>/configs/maintain/maintain.yaml]
  --project-dir <path>  The project: its pyproject.toml, its uv.lock and the
                        tests the reruns select.  [default: <project>]
  --uv <path>           The uv program, as a path: `--uv uv` means `<cwd>/uv`,
                        not the one on PATH. Default: the one on PATH (the
                        variable UV is not read).
  --no-drift            Do not run the dependency drift step (it queries uv).
  --no-reruns           Run none of the parity reruns.
  --rerun <str>         Run exactly this rerun, whatever the cadence
                        (repeatable; an id of the configuration).
  --fail-on-drift       Exit 4 when the drift table is not empty.
  --export <path>       An export directory for the `parity_export` rerun
                        (with --checkpoint and --corpus).
  --checkpoint <path>   The model directory the export was made from (with
                        --export and --corpus).
  --corpus <path>       Corpus Parquet file for the `parity_export` rerun;
                        repeat it for more.
  --help                Show this message and exit.
```

### Example: maintain

The preflight: the doctor, the lock check and the environment check, with no drift step and no rerun:

```bash
uv run --frozen --no-sync rinchen maintain check --out-dir OUT_DIR --no-drift --no-reruns
```

## annotate

`rinchen annotate` runs the human test-set tool of D2: a SQLite database, a small FastAPI app for annotators (no login: names in the URL, meant for a small trusted group on the loopback address), an export into the corpus schema and agreement statistics. Every item gets two independent translations, one review and, when they disagree, an adjudication. At least three annotators are needed for an item to resolve. Details: [Runbook 02: human test sets](Runbook-02-Human-Testsets).

```text
Usage: rinchen annotate [OPTIONS] COMMAND [ARGS]...

Options:
  --help  Show this message and exit.

Commands:
  init
  import
  serve
  export
  agreement
```

### annotate agreement

```text
Usage: rinchen annotate agreement [OPTIONS]

Options:
  --db <path>  [required]
  --set <str>  [required]
  --help       Show this message and exit.
```

### annotate export

```text
Usage: rinchen annotate export [OPTIONS]

Options:
  --db <path>     [required]
  --set <str>     [required]
  --format <str>  [required]
  --out <path>    [required]
  --help          Show this message and exit.
```

### annotate import

```text
Usage: rinchen annotate import [OPTIONS]

Options:
  --db <path>    [required]
  --file <path>  [required]
  --set <str>    [required]
  --help         Show this message and exit.
```

### annotate init

```text
Usage: rinchen annotate init [OPTIONS]

Options:
  --db <path>         SQLite database file.  [required]
  --annotators <str>  Comma-separated annotator names.  [required]
  --help              Show this message and exit.
```

### annotate serve

```text
Usage: rinchen annotate serve [OPTIONS]

Options:
  --db <path>   [required]
  --host <str>  [default: 127.0.0.1]
  --port <int>  [default: 8000]
  --help        Show this message and exit.
```

### Example: annotate

```bash
uv run --frozen --no-sync rinchen annotate init --db test.sqlite --annotators alice,bob,carol
```

## doctor

`rinchen doctor` runs seven environment checks and prints one line per check, `[OK]`, `[FAIL]` or `[SKIP]`. It exits 1 when any check fails. See [Getting Started](Getting-Started) for what each check means.

```text
Usage: rinchen doctor [OPTIONS] COMMAND [ARGS]...

  Run every doctor check and print a summary; exit non-zero on any failure.

Options:
  --help  Show this message and exit.
```

### Example: doctor

```bash
uv run --frozen --no-sync rinchen doctor
```

## tiny

`rinchen tiny run` runs the tiny end-to-end pipeline of D15 on the CPU: fifteen stages from the committed fixtures to `report.json`, `report.md` and `manifest.json`. `--profile full` is refused (exit 2) because no `configs/tiny/full.yaml` exists. Exit codes are in the help text below. See [Getting Started](Getting-Started) and [Runbook 15: tiny pipeline](Runbook-15-Tiny-Pipeline).

```text
Usage: rinchen tiny [OPTIONS] COMMAND [ARGS]...

Options:
  --help  Show this message and exit.

Commands:
  run  Run the tiny pipeline: the stages from the fixtures to the report,...
```

### tiny run

```text
Usage: rinchen tiny run [OPTIONS]

  Run the tiny pipeline: the stages from the fixtures to the report, on the
  CPU.

  Writes report.json, report.md and manifest.json and a directory for each
  stage under --out-dir.

  Exit codes: 0 when the verdict is pass; 4 when it is fail; 2 for a bad
  option, profile, config or seed, a changed input or a directory with other
  entries; 3 for a missing or changed fixture, a bad uv.lock or another
  stage's manifest in the directory; 1 when the output cannot be written; 130
  when interrupted (143 for SIGTERM, 129 for SIGHUP).

Options:
  --profile <str>               The profile: selects
                                configs/tiny/<profile>.yaml (the pipeline) and
                                configs/profiles/<profile>.yaml (the seed). A
                                profile without a pipeline file is refused.
                                [default: tiny]
  --out-dir <path>              Output directory: report.json, report.md, the
                                stage directories and manifest.json.
                                [default: artifacts/tiny]
  --config <path>               The pipeline file (YAML) in place of the one
                                of the profile.
  --qe-fake / --no-qe-fake      Run the planted stand-ins for LaBSE and the QE
                                scorer (default: the profile's setting).
  --threads <int range>         Threads of each training run and of the
                                CTranslate2 runs (default: the profile's).
                                [1<=x<=64]
  --budget-seconds <int range>  The wall-time budget of the run in seconds
                                (default: the profile's).  [1<=x<=86400]
  --dry-run                     Check the inputs, list the commands of every
                                stage and write nothing.
  --help                        Show this message and exit.
```

### Example: tiny

Check the inputs and list the command of every stage without writing anything (measured here with an output directory that did not exist: exit 0, the directory was not created):

```bash
uv run --frozen --no-sync rinchen tiny run --profile tiny --dry-run --out-dir OUT_DIR
```

## translate

`rinchen translate` translates text with an export of ours, one output line per input line (or one per document with `--doc`). The model is opened before anything is read. Texts come from standard input or `--input`; translations go to standard output or `--output`; a summary goes to standard error. With `--strict` the command exits 4 after all output is written when a line is not `ok`. Exit 2 also covers a target the model does not write, an unknown language, and `--doc` without `--src`. See [Serving](Serving).

```text
Usage: rinchen translate [OPTIONS]

  Translate text with a model of ours, one output line per input line.

  The model is opened before anything is read. Texts come from standard input
  or --input and go to standard output or --output; the summary goes to
  standard error.

Options:
  --model <path>                  The export directory `rinchen export
                                  convert` made.  [env var: RINCHEN_MODEL;
                                  required]
  --tgt <str>                     Registry code of the language to write, such
                                  as khk_Cyrl.  [required]
  --src <str>                     Registry code of the language of the texts,
                                  when known (a hint, not an input of the
                                  model); required with --doc.
  --script <Cyrl|Mong>            Script of a Mongolian target: Cyrl
                                  (khk_Cyrl) or Mong (mn_Mong).
  --beam-size <int range>         Beam width.  [default: 4; x>=1]
  --n-best <int range>            Hypotheses kept per text, at most the
                                  beam's; --format jsonl lists them.
                                  [default: 1; x>=1]
  --max-decoding-length <int range>
                                  Longest hypothesis, in pieces.  [default:
                                  256; x>=1]
  --max-source-pieces <int range>
                                  Longest text that is sent, in pieces; a
                                  longer one is too_long.  [default: 256;
                                  x>=1]
  --batch-size <int range>        Lines (documents with --doc) read,
                                  translated and written at a time.  [default:
                                  32; x>=1]
  --script-mask <retry|always|off>
                                  retry decodes again, with the other scripts
                                  suppressed, an output that is not in the
                                  target's script; always suppresses them
                                  throughout; off never.  [default: retry]
  --device <cpu|cuda>             Where CTranslate2 runs; never auto, which
                                  would pick the GPU.  [default: cpu]
  --compute-type <str>            CTranslate2's compute type; default loads
                                  what the export stores.  [default: default]
  --inter-threads <int range>     Batches CTranslate2 decodes at once.
                                  [default: 1; x>=1]
  --intra-threads <int range>     Threads CTranslate2 uses per batch.
                                  [default: 1; x>=1]
  --doc                           Translate documents: blocks of lines between
                                  blank lines, one output line per document
                                  (needs --src and a document-level model).
  --format <text|jsonl>           text: the translations; jsonl: an object per
                                  line with the status.  [default: text]
  --input <path>                  Read the texts here instead of standard
                                  input.
  --output <path>                 Write the output here instead of standard
                                  output.
  --strict                        Exit 4, after all the output is written,
                                  when a line is not ok.
  --script-converter-ct2 <path>   D5's script converter, its CTranslate2
                                  directory (with the next option).
  --script-converter-spm <path>   D5's script converter, its SentencePiece
                                  model (with the previous option).
  --help                          Show this message and exit.
```

### Example: translate

```bash
uv run --frozen --no-sync rinchen translate --model EXPORT_DIR --tgt khk_Cyrl --input INPUT.txt --output OUTPUT.txt
```

## serve

`rinchen serve` serves translations over HTTP from an export of ours (uvicorn over the FastAPI app of `src/rinchen/serve/app.py`). Settings come from four layers, the last one wins: the defaults, the YAML file of `--config`, the `RINCHEN_SERVE_<FIELD>` environment variables and the command's flags. The settings and the export are checked before a port is bound: a refused setting or model is exit 2, unreadable files exit 3, any other failure exit 1. See [Serving](Serving).

```text
Usage: rinchen serve [OPTIONS]

  Serve translations over HTTP from an export of ours.

  The settings and the export are checked before a port is bound; the model is
  loaded when the server starts.

Options:
  --model <path>                  The export directory `rinchen export
                                  convert` made.  [env var: RINCHEN_MODEL;
                                  required]
  --config <path>                 A YAML file of settings
                                  (configs/serve/*.yaml).
  --host <str>                    Address to listen on (default 127.0.0.1).
  --port <int>                    Port (default 8000).
  --device <cpu|cuda>             Where CTranslate2 runs; never auto, which
                                  would pick the GPU.
  --compute-type <str>            CTranslate2's compute type; default loads
                                  what the export stores.
  --inter-threads <int>           Batches decoded at once.
  --intra-threads <int>           Threads of one batch.
  --beam-size <int>               Beam of a request that names none.
  --script-mask <retry|always|off>
                                  How a wrong-script output is handled.
  --max-batch-sentences <int>     Sentences of one engine call.
  --max-wait-ms <float>           How long a sentence waits for a fuller
                                  batch.
  --max-queue-sentences <int>     Sentences that may wait; more is a 503.
  --max-texts <int>               Texts of one request.
  --max-text-chars <int>          Characters of one text.
  --max-body-bytes <int>          Bytes of one request body.
  --request-timeout-seconds <float>
                                  How long a request may take; more is a 504.
  --shutdown-timeout-seconds <float>
                                  The whole budget of a stop, 1 or more: half
                                  of it (rounded up) for the requests in
                                  flight, the rest for the queue and the
                                  batches still running.
  --log-level <critical|error|warning|info|debug>
                                  Log level of the service.
  --script-converter-ct2 <path>   D5's script converter, its CTranslate2
                                  directory (with the next option).
  --script-converter-spm <path>   D5's script converter, its SentencePiece
                                  model (with the previous option).
  --help                          Show this message and exit.
```

### Example: serve

```bash
uv run --frozen --no-sync rinchen serve --model EXPORT_DIR --config configs/serve/tiny.yaml
```

---

Last verified against repository commit `bfe3d20`.

Numbers are toy numbers: see [Verification Log](Verification-Log).
