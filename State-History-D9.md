> Moved from `STATE.md` (repository snapshot `bfe3d20`); this page is a record and is not rewritten.

[Back to the State index](State)

**D9 (document-level) is done on branch `d9-document-level`; its STOP gate (a tiny doc model, made by
continuing the averaged tiny teacher on windows of 2 to 4 sentences joined with `<sep>`, decodes `<sep>`-aligned
output for at least 90 % of held-out dev windows of each size, and the chunker returns exactly one translation per
input sentence for every toy test document) is met locally.** The branch is stacked on `d8-teacher-training` (cut
from it at `993f32c` on 2026-11-09), is not merged and not pushed, and no CI run covers it. It is 16 commits above
`d8-teacher-training` and 78 above `main` as of its tip (the last code commit is `135e9f9`, `D9: re-review minors`;
the earlier code tip was `c2d46b5`, `D9: review minors`; the records are `6746ac5` and, after `135e9f9`, `D9: record
the re-review`). It is machinery, not a result: the only data it ever ran on is the templated
toy documents of `tests/support/tiny_parallel.py` (documents of 4 to 8 sentences from 37 nouns), no real document
corpus exists, **no GPU was used** (the owner did not authorise it; every Eole process of D9 had
`CUDA_VISIBLE_DEVICES=""` and `gpu_ranks: []`), and `configs/eole/teacher_doc.yaml` is a table of unmeasured priors
that Eole's schema accepts and nothing has trained. Built: the vocabulary invariant (`eole_run.add_reserved_symbols`
and `run_training(reserved_symbols=)`, `vocabulary_size.py`, `src_vocab_size` = pieces + 1), `predict_tokens(max_length,
max_length_ratio)`, `rinchen.train.{docify,doc_source,doc_pack,doc_corpus}` (windows, counted exclusions, doc corpora,
validation windows, the rendered continuation config), `continuation.py` (the provenance rule and the checks of the
config), the extensions of `checkpoints` (`launch.json` version 2, `continued_from`), `launch` (`--continue-from`),
`eole_cfg` (the `continues=` rules; `eole_cfg_keys.py`) and `train_runs` (the `average` guard),
`rinchen.infer.doc_chunker`, the command `rinchen train docify` (`cli/train_docify.py`) and the option
`rinchen train launch --continue-from`, the configs `configs/eole/{teacher_doc_tiny,teacher_doc}.yaml`, the test
helpers `doc_cli.py` and `doc_rows.py` (and extensions of `step_dirs.py`, `fake_launch.py`, `tiny_parallel.py`) in
`tests/support/`, and `docs/runbooks/09_document_level.md` ([Runbook-09-Document-Level](Runbook-09-Document-Level)). The design is
`docs/superpowers/specs/2026-11-09-d9-document-level-design.md` ([Spec-D9-Document-Level](Spec-D9-Document-Level)) (amended to the finished code, with a section listing
each amendment made while building); its rulings T1 to T9 and the controller rulings, made without a review round
because the user said "Proceed. I'm going to sleep now. Don't stop until you finish everything. Commit everything."
(later "continue"), are condensed in DECISIONS.md ("2026-11-09: D9 document-level - the rulings, made without a
review round"). Built task by task with tests first after a spike on the real Eole (Tasks 1 and 2 together; 3; 4; 5,
the STOP gate; then one combined review, one fix wave and a scoped re-review, then these records). **The combined
review (an independent reviewer, read-only, Tasks 1 to 5, `993f32c..98e42d1`) found: ready with fixes, 1 Critical,
5 Important and 12 Minor findings.** The Critical one: a document was keyed without its corpus, so two corpora that
share a `doc_id` (D4 names a document after its file) were joined or interleaved into one window. The Important ones:
`read_corpus_rows` decoded the text of every split, test included; `rinchen train average` let hand-laid step
directories become a valid `--continue-from` source; the SentencePiece model of the config was never compared with
the teacher's; an empty `vocab.src` became 118 reserved symbols and nothing else; `launch` did not enforce
`src_vocab_size >= pieces + 1`. The fix wave (six `D9: fix ...` commits, each with a failing test first, and `D9:
review minors`) fixed all of them, the Minor ones that were cheap, and left open on purpose the five that
`docs/runbooks/09_document_level.md` lists under "Known limits" (only five optimiser options are checked, the
chunker's budget counts the source only, a `<sep>` in a fallback translation passes, resuming needs the source, a
literal `<doc>` in a sentence is not guarded). **A scoped re-review of the fix wave (`98e42d1..c2d46b5`, an
independent reviewer, read-only) approved it with minors: no Critical and no Important finding.** A second small fix
wave (`D9: re-review minors`) fixed: M1 (the pre-flight of `launch` skipped an unstated `src_vocab_size` and
`tgt_vocab_size`, but Eole's default is 32,768 and the reserved symbols are the last lines of the vocabulary file, so
a config with a model of more than 32,767 pieces and no size would lose them; `launch` now refuses it and names the
value to state, never setting it itself), M3 (`docify` refuses a split outside `train` and `dev`, `classify_rows`
refuses rows read without the split, `read_corpus_rows` refuses a bare string for `splits`), M6 (stale docstrings, two
over-long comment lines, the module-level import in `tests/conftest.py`) and the wording of the `average` guard, which
checks only that a `launch.json` that parses exists within three parent directories of the step directories (a
hand-made `step_<N>` inside a real run directory passes). Limits left open and documented (runbook 09, "Known limits"
15 to 17): M2 (the `average` guard and the `verify_source` lookup see only the three lexical parents: a symlinked
`ckpt` outside any run directory and a `model_path` nested three or more levels inside the run are refused; pass the
real path), M4 (C1 is fixed per `corpus` label, not per file: D4 sets `doc_id` to the stem of the source file, so two
files with the same label and stem still share a document key and only the counted `duplicate_seg_idx` signals it), M5
(the `launch` pre-flight runs on every plan, `--write-only` and a finished-run relaunch included, and needs the
SentencePiece model readable from the working directory when a size is stated). The size-4 margin of the gate stays
thin (.9406 against 0.9, one seed; 3,000 steps measured worse, .9356, so 2,500 stays; if it flakes elsewhere raise
`train_steps`, never lower the gate). Gates, run for real on Linux, CPython 3.14.10: `ruff
format --check .`, `ruff check .` and `mypy src` clean and `pytest -m "not network" -q` -- 7279 passed after Task 1,
7446 after Task 2, 7799 after Task 3, 8024 after Task 4, 8075 after Task 5 (1,090 s) and **8214
passed, 1 skipped, 10 deselected** after the fix wave (`D9: review minors`, 929 s), **8252 passed, 1 skipped, 10
deselected** after the second fix wave (`D9: re-review minors`, 1,217 s), against 7187 at the end of D8;
the D5, D7 and D8 regression sets stayed green. Mutation checks by hand, one mutant at a time, as recorded per task:
Task 1 31, Task 2 about 73, Task 3 109, Task 4 68 for the chunker and 110 for the CLI (10 survivors of the first CLI
pass got tests).
Evidence of the STOP gate, through the real `rinchen` binary and the real Eole on the CPU with the GPU hidden, on the
toy documents with `configs/eole/teacher_doc_tiny.yaml` (the tiny teacher's model, 2,500 steps, a validation and a
save every 500), measured again for the runbook on 2026-11-09 (Intel Core Ultra 7 265K, 20 cores, 46 GiB; the machine
was loaded by other work, so the times are longer than idle): the tiny teacher through `launch` (200 steps) and
`average --last 2` (1.43 s); `docify` over the toy train and dev documents (2.73 s; 4,000 rows read, 3,380 in windows,
1,194 windows of sizes 2, 3 and 4 numbering 514, 368 and 312, 220 tail rows, the 400 dev rows `not_train`, 136 dev
windows, `--max-pieces` 126, source windows of 12 to 52 pieces, weights 33 33 17 17); `launch --continue-from <the
averaged teacher>` for 2,500 steps (107 s here, 87 s idle; training `xent` 3.07 at step 50 and 0.97 at the end,
validation perplexity 7.34, 5.99, 3.63, 3.29, 3.21; the teacher's tree byte-identical afterwards; `launch.json`
version 2 with `continued_from`; two runs of the continuation gave the same weights at all five checkpoints). The
gate, the alignment of the 804 held-out stride-1 dev windows (334, 268 and 202 of the sizes 2, 3 and 4; a window is
aligned when its output has one segment per sentence and none is empty): .9641/.1716/.0000 at step 500,
.9521/.8470/.8861 at 1000, .9731/.9664/.9158 at 1500, .9880/.9664/.9109 at 2000 and **.9820/.9776/.9406 at 2500**,
at least 0.9 for every size; a 3,000-step run ended at .982/.974/.936, so the config stays at 2,500. **1,000 steps,
the spike's figure and the plan's, did NOT reach 0.9 on the non-overlapping windows `docify` cuts** (the spike
trained on 7,260 overlapping ones; docify's 1,194 gave .955/.847/.886 at 1,000): the threshold was not lowered, the
steps were raised. The chunker over the toy test split (66 document-direction pairs, 400 sentences): 106 windows, 102 aligned, 4 fallbacks,
18 singles, 0 oversize, one non-empty translation per sentence in every document, chrF 70.62 against 10.44 for pure
sentence-level translation (recorded, not gated). Real-binary refusals, each exit 2 in about a second with Eole not
started: a step directory with no run, a flipped weights byte, a vocabulary without `<doc>`, a config without an
architecture key, another SentencePiece model, `average` of hand-laid step directories, a stated `src_vocab_size` of
100, `docify --max-pieces` above the base config's limit. A SIGTERM after the first checkpoint and a second `launch`
resumed from the run's own step with `reset_optim: none` and continued at the next step. **The vocabulary invariant
changed every D7 and D8 tiny-run number** (the tiny teacher's `vocab.src` 225 to 339 lines, its checkpoint's
`vocab.json` 232 to 344 entries, the weights of `step_200` 3,289,000 to 3,318,120 bytes and SHA-256 `32a1c92e...` to
`6f5e836c...`, `xent` 5.44 and 2.14 to 5.81 and 2.13, the validation perplexities, the D7 ablation chrF of the
source-tag variant by up to 5.9 points); those records were updated with the old values kept as history (D5's
converter is identical).
Findings worth knowing: upstream facts about Eole 0.6.4, in `docs/VERIFY.md` ([Verification-Log](Verification-Log)) ("D9 findings") and in DECISIONS.md.
**Eole's vocabulary is the file of tokens the data showed, not the SentencePiece vocabulary**, so a symbol the data
never showed (`<doc>`, `<sep>`) is `<unk>` to the model and continuing it on document data is silent (alignment
0.00); hence the invariant. `reset_optim: all` loads the weights only and counts steps from 1; `none` ignores every
new optimiser option; Eole fills any key a YAML omits from the checkpoint's own config, which is why the attempts
after the first of a continuation must STATE `reset_optim: none` (a plan deviation found with the real Eole: an
omitted key restarted a "resume" at step 1). The `model:` section of a continuation is merged unchecked. An averaged
directory works as `train_from`. `eole predict` has no source-length limit and truncates the output silently
(`max_length` 250, `max_length_ratio` 2); `filtertoolong` counts pieces after `prefix` and drops silently.
Open gates (none can be done without real data or a GPU): a document model on real documents and its quality; the
real-corpus doc workflow (the mix with sentence-level data, the window sizes, the number of steps and the learning
rate: `teacher_doc.yaml` is a table of priors); everything on a GPU; the time to hash and to read a real teacher's
13 GB step directory; the CTranslate2 export of a document model and the chunker in a serving path (D11); the D3
gates assigned to D4, the D5 gates that need real text or a reader and the D6, D7 and D8 gates stay open.
Known and open: the limits listed in the runbook (five optimiser options only; the chunker's source-only budget and
the silent output truncation; `<sep>` in a fallback result; resuming needs the source; `<doc>` in a sentence; the
triple definition of `<doc>` and `<sep>` pinned equal by a test); the `average` guard and the provenance rule guard
against mistakes, not forgery; the SentencePiece comparison reads a relative path from the working directory; a
`launch` config that states no `src_vocab_size` gets Eole's 32,768; `launch.py` has 886 lines and `continuation.py`
777 (the limit is 900); the size-4 margin of the gate (.941 against .9, 202 windows, one seed) is thin and the
training is repeatable only on the machine it was measured on: if CI flakes, raise `train_steps`, never lower the
gate. NOT verified: any run on a GPU or a real corpus, a different SentencePiece model inside Eole, `read_corpus_rows`
beyond toy scale, Windows and macOS. [EVIDENCE: the gate chain, the integration test module, the real-binary runs and
the measurement scripts of the runbook, the spike (`spike-findings.md`) and the review reports, 2026-11-08 to
2026-11-09, commits `580871d` through `135e9f9`.]

[Previous](State-History-D8) | [Index](State) | [Next](State-History-D10)
