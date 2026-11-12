> Moved from `DECISIONS.md` (repository snapshot `bfe3d20`); this page is a record and is not rewritten.

[Back to the Decisions index](Decisions)

# 2026-11-09: D10 review - corrections and fixes

A combined review of D10's Tasks 1 to 7 (an independent reviewer, read-only, `e5ff644..e67b05e`) found: ready with fixes, 0 Critical,
2 Important and nine groups of Minor findings, and reproduced the STOP gate (44 tests passed in 240 s, the numbers as above). It
checked and found sound: the move of the converter, the hashes taken before anything is parsed, the SentencePiece comparison, the
stripping of the target prefix, the alignment when sources are skipped, `auto` refused, the lazy imports, the completeness of the
fingerprint, a truncated shard regenerated, the QE orientation, the mix through the real CLI (partial coverage 33, 66, 34, 34 and KD
33, sum 200; 3:2 giving KD 99 against 66; a back-translated mix at 2:1 with KD 62 = 2 x 31 and 38 = 2 x 19), the `tgt` rendering
(`src_prefix` `<ft>`, `tgt_prefix` the direction tag), the foreign manifests, the dry runs, KeyboardInterrupt (exit 130), the
independence of the gate's tests, the shapes and the arithmetic, the hygiene and the edits to existing files. The fix wave (one
commit each, failing test first) fixed:

- I1 (`95a28c8`): the tag placement of an export was the operator's word and never checked although the checkpoint's saved
  `config.json` records it; a source-tag teacher exported with `--tag-placement tgt` exited 0 with a vouching manifest and
  `generate` over it gave 1,190 rows of which 1 matched an authentic target, Cyrillic garbage that passed the script rule. The new
  `distill_saved_config.py` reads the placement back and `export` and `evaluate` refuse a statement that disagrees (exit 2, before
  anything is made); a saved config without a `data` section or a direction tag keeps the statement; contradictory saved data is a
  `DataError` (exit 3). The export record is unchanged: it does not say derived or stated. 23 mutants; real artifacts: source-tag
  teacher + `tgt` exit 2, + `src` exit 0; target-tag teacher + `src` exit 2; student + `tgt` exit 2.
- I2 (`46c160e`, `cc917e2`): a KD hypothesis holding the unknown piece, the end token inside it, a reserved symbol or a direction tag
  decoded to literal text and passed D6's selection (`dropped_purity 0`); the teacher now drops it before decoding and counts it
  under the new counter `reserved_symbol` (counts file, manifest metrics, result line); the second commit extended the rule to the
  vocabulary entries that are no SentencePiece piece (`<blank>`, `averyunlikelytoken0`). 800 real hypotheses gave 0, so the rule has
  no real positive. The wrong-placement export produces garbage with no reserved symbol, so I2 would not have caught it: I1 prevents it.
- Minors (`6eb778a`): M1 the export cleanup could remove a directory another process made at the output path (the converter now
  writes into a private directory beside the output, renamed into place; a rename onto an empty directory appearing in the last
  instant would still replace it, stated in the code); M2 the record's vocabulary entry count is checked against the converter's
  `shared_vocabulary.json` and a saved config with two SentencePiece models is refused (the converter reads the weights after the
  digest: stated); M6 the student headers say that `attention_dropout: [0.1]` differs from `teacher.yaml`; M9 the glob refusal of
  `generate --out-dir` no longer talks about Eole. `d3ed47f`: a test of the fix wave digested a directory shared with other tests.

Edits to existing tests, all forced: the counter key set in five files, three assertions on the converter's output directory. Gate
after the fix wave: 9706 passed, 1 skipped, 10 deselected (20:57), against 9439 before it and 8252 at the end of D9; the integration
module 44 passed (180 to 190 s) twice.

Left open on purpose (controller decisions; each is documented in the runbook): M3, `generate` exits 0 with few or no rows
(`load_kd_rows` refuses an empty corpus later); M4, a resumed generation reports the teacher counters of this process only and the
manifest key `teacher.name` holds the KD corpus name; M5, "exact" means exact weights (`num_workers` above 1 with weights was not
run, `--mix 10000:9999` gives a weight sum near 2 million above `bucket_size` with no guard); M7, memory and scale (the references
frozensets, the plan and the fingerprint computed twice, all KD rows in memory); M8, `prepare` prints no `source_collision_rate`,
although `D-EOLE-BATCH-DEDUP` applies to multi-parallel sources under `--tag-placement tgt`; the gate's test file has 893 lines.
Also found and not fixed: an export made before I1 cannot be re-checked (the saved config is not in the export directory);
`distill evaluate` on an unparseable or non-Eole `config.json` exits 3 (it was 4); `verify_source`'s refusals say "cannot continue
from"; the student gate's margin (95.0 against 98.58 measured). A scoped re-review of the fix wave (`e67b05e..cc917e2`) was
dispatched at the same time as the records were written; its verdict is not recorded here.

[Previous](Decision-2026-11-09-D10-Distillation-Rulings) | [Index](Decisions) | [Next](Decision-2026-11-09-D10-Re-review-Verdict-Minors-Fixed-and-Limits-Recorded)
