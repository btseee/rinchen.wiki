> Moved from `DECISIONS.md` (repository snapshot `bfe3d20`); this page is a record and is not rewritten.

[Back to the Decisions index](Decisions)

# 2026-11-09: D9 review - corrections and fixes

A combined review of D9's Tasks 1 to 5 (an independent reviewer, read-only, `993f32c..98e42d1`) found: ready with
fixes, 1 Critical, 5 Important and 12 Minor findings, and reproduced the STOP gate. It checked and found sound: the
held-out dev windows of the gate, a SIGTERM test that is not vacuous, a vocabulary-without-`<doc>` refusal that fires
only from the vocabulary check, the shipped configs, the layering, the D7 refactor (behaviour-preserving) and the
hygiene. The fix wave (one commit each, failing test first) fixed:

- C1 (`3838713`): a document was keyed without its corpus; two corpora sharing a `doc_id` produced a window joining
  both (`A3 <sep> B0`) or interleaving both (`B0 <sep> A1 <sep> B2`). The key is `(src_lang, tgt_lang, corpus,
  doc_id)`.
- I1 (`7d3da62`): `read_corpus_rows` decoded the text of every split, test included; the filter is in the lazy plan.
- I2 (`61fada2`): `rinchen train average` accepted any step directories and so could turn a foreign checkpoint into a
  valid `--continue-from` source; it refuses a directory with no `launch.json` within three parents and `verify_source`
  cross-checks `averaged_from.json` with the manifest. A guard against mistakes, not forgery.
- I3 (`92dddcc`): the SentencePiece model of the config is compared by SHA-256 with the copy Eole saved in the source.
- I4 (`b1c2d12`): an empty `vocab.src` became 118 reserved symbols; it is a `DataError` now (a test that pinned the
  defect was replaced by refusal tests).
- I5 (`63c97d5`): `launch` refuses a STATED `src_vocab_size` or `tgt_vocab_size` below pieces plus one; the D5
  converter configs state sizes equal to their piece count and stay off `launch`.
- Minors (`c2d46b5`): `eole_cfg_keys.py` out of `eole_cfg.py`, the gate's aligned rule is the chunker's (a window with
  an empty segment is not aligned), the chunker closes a window at a blank sentence (`docify` ends a run at any
  excluded sentence), the permission bits of the vocabulary file are kept, dead code, the plan's wording, a constant for
  a literal. A 3,000-step run was measured and not adopted.

Left open on purpose (controller decisions; each is documented in the runbook): M2, only five optimiser options are
required of a continuation config and the others are inherited from the checkpoint; M5, the chunker's budget counts
the source only and a cut inside the last segment still counts as aligned; M6, a `translate_sentence` result that
contains `<sep>` passes through; M8, resuming a continuation requires its source to exist and verify; M9, `<doc>` and
`<sep>` are defined three times and a test pins them equal; M11, a literal `<doc>` or tag in a sentence is not
guarded. Also found and not fixed: `launch.py` has 886 lines and `continuation.py` 777 (the limit is 900); the
SentencePiece comparison reads the model path as given (a relative path from the working directory). A scoped
re-review of the fix wave was running when these records were written and nothing from it is in them. The gate after
the fix wave: 8214 passed, 1 skipped, 10 deselected.

**Corrections of earlier records.** The D7 and D8 entries above quote the numbers of the tiny runs as they were
measured at the time and are left as written. D9's vocabulary invariant changed them; the same commands measured again
on 2026-11-09 (code `c2d46b5`, a machine loaded by other work) gave, for the tiny teacher of D8 (`vocab.src` 225 to 339
lines, checkpoint `vocab.json` 232 to 344 entries): the weights of `step_200` SHA-256 `32a1c92e...` to
`6f5e836c7553563b...` and 3,289,000 to 3,318,120 bytes (two uninterrupted runs, the same); `optimizer.pt` 1,490,955 to
1,549,195 bytes; `xent` at steps 10, 20, 50, 100, 150, 200 from 5.44, 5.40, 4.64, 2.81, 2.28, 2.14 to 5.81, 5.76, 4.93,
2.91, 2.33, 2.13 (a 60.7 % fall to 63.3 %); validation perplexity from 83.6869, 16.6115, 10.1611, 8.81733 to 106.851,
18.3535, 10.4948, 8.73594; the resumed run (weights cut, resumed from 150) from `7e62604f...` and 8.80908 to
`b665b997...` and 8.80202; the separate run extended from 100 to 200 from 8.60773 to 8.78357 (its weights now
`7f0b2899...`); `average --last 3` weights from `4a0c8535...` to `629aa11e...`; the run directory 19,296,131 to
19,659,478 bytes and a step directory 4,808,113 to 4,898,781 (the same arithmetic reproduces the file: 827,738
elements and 3,318,120 bytes). For the tiny ablation of D7 the dev chrF of the source-tag variant (eng-khk, khk-eng,
khk-rus, rus-khk) moved from 98.89, 99.23, 97.76, 96.25 (mean 98.03, minimum 96.25) to 95.94, 95.85, 90.89, 93.67 (mean
94.09, minimum 90.89), BLEU from 98.85, 99.01, 98.60, 96.19 to 95.91, 95.54, 93.11, 93.41; the target-tag variant from
99.72, 98.24, 98.32, 98.33 (mean 98.65, minimum 98.24) to 99.45, 99.16, 98.13, 98.24 (mean 98.75, minimum 98.13), BLEU
from 99.67, 98.01, 98.79, 98.43 to 99.52, 99.01, 98.96, 98.01; the checkpoint 3,289,000 to 3,318,120 bytes; 135.7 s on
the loaded machine against 72.7 s; the gate (chrF at least 60) still holds with a minimum of 90.89. D5's converter
numbers are identical. The spike's figure of 232 entries for a vocabulary with `<doc>` and `<sep>` held only for those
two symbols; with all 118 it is 344. The plan's and the spec's "1,000 steps" for the gate do not hold for the windows
`docify` cuts; the checked-in config trains 2,500. The runbooks 07 and 08, STATE.md and the D9 spec carry the old
values as history beside the new ones.

[Previous](Decision-2026-11-09-D9-Document-Level-Rulings) | [Index](Decisions) | [Next](Decision-2026-11-09-D9-Re-review-Verdict-Minors-Fixed-and-Limits-Recorded)
