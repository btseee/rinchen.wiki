# Glossary

The terms used in the code and the documents of Rinchen, in alphabetical order. Where a term names code, the module is given.

| Term | Meaning |
| --- | --- |
| ablation | a set of training runs that differ in one setting at a time (mixing temperature, back-translation ratio, tag placement) to choose a recipe; `rinchen train ablate` (D7) |
| alternatives | the other hypotheses of a translation, distinct and in order; returned when more than one is asked for |
| averaging | the plain mean of each weight over the newest complete checkpoints of a run; `rinchen train average` (Eole 0.6.4 has no averaging command) |
| back-translation (BT) | synthetic data where real monolingual text is the target and a generator writes the source; origin `bt`, tagged `<bt>` at training time (`rinchen.synth.bt`) |
| baseline | an external system a Rinchen model is compared with (NLLB-200, MADLAD-400 or an LLM server); used for evaluation or synthetic data only, never as the start of a Rinchen model |
| BLEU | a word n-gram precision metric; computed with sacrebleu, kept for comparison with published numbers |
| blocked | a row of the drift table whose package a pin rule names: run the reruns the rule requires before taking it; information, not a failure |
| bootstrap | resampling the units of a test set to get a 95 % interval of a score; 1,000 resamples with the project's own splitmix64 generator and the seed 20261110 (`rinchen.eval.bootstrap`) |
| chrF | a character n-gram F-score (sacrebleu, `nc:6`) |
| chrF++ | chrF with word bigrams added (`nw:2`); the primary metric of the release targets |
| closed configuration | a configuration schema that refuses any key it does not know (`extra="forbid"`); every schema of `rinchen.config` is closed |
| closed reason | a reason taken from a fixed list in the code (`rinchen.tiny.states`, `rinchen.maintain.states`), so that a report never holds free text |
| COMET-22 | a neural evaluation metric; enters only through score files, no scorer is built |
| continuation | a new training run that starts from the weights of a checkpoint of ours (D9's document-level model); `rinchen train launch --continue-from` |
| control | a run of a gate with a defect planted on purpose (too few steps, a flipped byte, a short budget) to show that a bound can fail |
| corpus | a Parquet file of sentence pairs in the schema of `rinchen.corpus.schema` |
| coverage | the denominators of a measurement (`scored` of `total`), or in a report the list of which system and direction ran |
| CT2, CTranslate2 | the inference engine models are exported to; `ctranslate2==4.8.4` |
| determinism | the same inputs give the same bytes: fixed seeds, sorted output, no timestamp or path in a report |
| dev, devtest, test | the splits of a suite: `dev` is for model selection, `devtest` and `test` for reports only |
| direction | a source and target language pair written `<src>-<tgt>` with registry codes, for example `eng_Latn-khk_Cyrl` |
| direction tag | the token that tells a model which language to write, for example `<2khk_Cyrl>`; placed in the source (`src`) or as a forced target prefix (`tgt`) |
| distillation, KD | knowledge distillation: a student is trained on the teacher's translations of the training sources (sequence-level KD); `rinchen distill` (D10) |
| docify | cutting a corpus into document windows of 2 to 4 consecutive sentences joined with `<sep>` and prefixed with `<doc>`; `rinchen train docify` |
| doctor | `rinchen doctor`: seven environment checks (`D-PY`, `D-WHEELS`, `D-EOLE-PY`, `D-EOLE-CLI`, `D-CT2-CONV`, `D-CT2-IMPORT`, `D-TORCH-CUDA`) |
| drift | the state of the maintenance check when newer package versions exist; information, exit 0 |
| Eole | the training framework (`eole==0.6.4`), run as a subprocess |
| engine | `rinchen.infer.engine.Engine`: a verified export loaded once, translating batches |
| evidence banner | the first lines of `report.md` and the model card, saying which kinds of suites the figures come from |
| export | a directory `rinchen export convert` wrote: `model.bin`, `shared_vocabulary.json`, `config.json`, `spm.model`, `rinchen.json` and `manifest.json` |
| fixture | a committed input file of the tests under `tests/fixtures/`; generated or hand-written, never real data |
| float32, int8, float16, int8_float16 | the quantizations of an export: float32 is the parity reference, int8 the CPU product, the other two GPU products that never ran |
| FLORES+ | a multi-way parallel benchmark; `dev` for selection, `devtest` for reports; its `khk_Mong` is never used |
| forward translation (FT) | synthetic data where real monolingual text is the source and a generator writes the target; origin `ft`, tagged `<ft>` |
| FVS | the Mongolian free variation selectors (U+180B to U+180F) of the traditional script |
| galig | Mongolian written informally in Latin letters; never used |
| gate | a check that must pass: `just gate` (format, lint, types, tests), or a milestone's integration test module (its STOP gate) |
| GlotLID | a fastText language-identification model used by the `lid` filter stage; never downloaded here |
| golden | an expected output, produced independently of the code under test and committed, that a test compares with byte for byte |
| greedy decoding | beam size 1; what the parity checks and the tiny pipeline's thresholded decodes use |
| Hub | the Hugging Face Hub, the target of `rinchen release hub --upload` (never run) |
| hypotheses file | a JSON Lines file of outputs (`direction`, `id`, `status`, `text`) that `eval run --hypotheses` scores |
| khk_Cyrl | the registry code of Khalkha Mongolian in Cyrillic script, the central language |
| khk_Mong | a code the project refuses by name everywhere a language is read |
| LaBSE | a multilingual sentence embedding model used by the `labse` filter stage and the miner; replaced by a planted stand-in in the tiny pipeline |
| LID | language identification |
| manifest | `manifest.json`, written last by every stage command: inputs and outputs with SHA-256, config digest, seed, code version, tool versions, status |
| MBR | minimum Bayes risk selection: of several candidates, pick the one that agrees most with the others (`rinchen.mbr`) |
| MetricX-24, MetricX-24-QE | neural metrics (reference-based and reference-free); enter only through score files |
| mining | finding parallel sentences in documents of two languages; `rinchen mine align` |
| mn_Mong | the registry code of Mongolian in the traditional script |
| NNBSP | U+202F narrow no-break space, which joins a suffix to its stem in the traditional script; kept by normalisation |
| normalisation | NFC, zero-width clean-up, whitespace, quotes, Cyrillic homoglyph repair and the Fita fold, applied before splitting and tokenising (`rinchen.text.normalize`) |
| NTREX | a news benchmark listed in `configs/eval/suites.yaml` |
| paired comparison | a comparison of two systems on the same rows with one set of bootstrap draws; the verdict is the p-value against alpha 0.05 |
| parity | Eole and CTranslate2 decode the same output from the same weights: at least 95 % exact and, for float32, a mean log-probability difference of at most 1e-3 per token; `rinchen export parity` |
| pin rule | a rule of `configs/maintain/maintain.yaml` that labels a package `blocked` and names the reruns it requires |
| placeholder | a reserved symbol that a translation must copy unchanged: an index from 0 to 99 between the brackets U+27E6 and U+27E7 (`rinchen.spm.symbols`) |
| profile | a named set of configuration: `tiny` (runs on the CPU in minutes) or `full` (the real scale, priors only) |
| prior | a number written before it could be measured; most numbers in `configs/` are unvalidated priors |
| QE | quality estimation: scoring a translation without a reference (MetricX-24-QE or CometKiwi); a GPU stage that never ran here |
| `--qe-fake` | the tiny pipeline's switch for the planted stand-ins of LaBSE and the QE scorer |
| record | `rinchen.json` of an export (schema `rinchen.model/1`) |
| rerun | a test selection or the parity command that `rinchen maintain check` runs again (`numerics`, `parity_tiny`, `parity_export`, `robustness_tiny`, `evaluation_tiny`, `serving_tiny`) |
| robustness block | D12's six values: `numbers_acc`, `placeholder_acc`, `entity_acc`, `term_acc`, `script_purity`, `mong_source_retention` |
| sacrebleu | the library that computes BLEU, chrF and chrF++ (`sacrebleu==2.6.0`) |
| script converter | the Eole character model of D5 that converts Cyrillic Mongolian to the traditional script and back (`rinchen.script_conv`) |
| script mask | suppressing output tokens of the wrong script: `retry`, `always` or `off` (`rinchen.infer.script_mask`) |
| script purity | the share of the letters of an output that are in the target language's scripts |
| signature | sacrebleu's description of how a score was computed; compare two scores only when their signatures are equal |
| SinusoidalInterleaved | the position encoding every Eole model must use; rotary, relative, ALiBi, sliding-window and grouped-query attention are refused |
| SPM, SentencePiece | the subword tokenizer (`sentencepiece==0.2.1`); every model keeps 118 reserved symbols as single pieces |
| stage | one step of a pipeline with its own output directory and manifest |
| stand-in | a small planted model or fake that replaces an unavailable one in tests and the tiny pipeline; it ranks nothing |
| statuses | the answer kinds of the engine: `ok`, `empty`, `too_long`, `truncated`, `no_output` |
| STOP gate | the check a milestone must pass before the next one starts |
| student | a smaller model trained from random initialisation on KD text mixed with the original data (server and edge students) |
| suite | a JSON file of sentences in several languages with a kind (`benchmark`, `human`, `fixture`) and a split |
| synthetic data | training text written by a generator (`rinchen synth run`, D6) |
| teacher | the largest model, trained first and used to make KD data for the students (D8) |
| temperature sampling | weighting each corpus, direction or language by its size raised to a power, the temperature: 1 is proportional, below 1 lifts the small ones (`rinchen.utils.sampling`) |
| tiny profile | the smallest configuration of the pipeline, run on the CPU on fixtures; `just tiny` |
| toy number | a figure measured on templated fixture data: it proves the machinery works and ranks nothing |
| uv | the package manager and runner of the project (uv 0.13.7 here) |
| UNMEASURED | the documents' tag for something nothing was run for |
| zero_shot | a translation for a pair the model was not trained for |

---

Last verified against repository commit `bfe3d20`.
