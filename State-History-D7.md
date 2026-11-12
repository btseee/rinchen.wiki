> Moved from `STATE.md` (repository snapshot `bfe3d20`); this page is a record and is not rewritten.

[Back to the State index](State)

**D7 (multilingual ablations) is done on branch `d7-multilingual-ablations`; its STOP gate (a tiny
ablation of 2 variants trains and evaluates through the real CLI) is met locally.** The branch is stacked
on `d6-synthetic-data` (cut from it at `9973319` on 2026-11-08), is not merged and not pushed (the
overnight run made no merge and no push), and no CI run covers it. It is 21 commits ahead of
`d6-synthetic-data` and 48 ahead of `main` as of the commit `D7: re-review minors` (the last
commit of the branch; `cbd2365` was the last code commit of the final fix wave, and the re-review's
minors follow its documents). It is machinery, not a result: the only data it
ever ran on is a templated toy set that the model saturates (chrF 96.25 to 99.72 in every direction of
both variants when D7 was built; 90.89 to 99.45 after D9's vocabulary invariant changed the vocabulary, see
below), no real corpus exists, no GPU was used, and `configs/eole/multilingual_proxy.yaml` and
`ablation_priors.yaml` are unmeasured priors that Eole's schema accepts and nothing has trained. Built:
`rinchen.train` (`eole_cfg` with the per-level allow-lists and `validate_train_config`, `merge`, `render`;
`eole_run` with `run_training` and `predict_tokens`; `sampling` with `mixing_probabilities` and
`integer_weights`; `variants`; `mixture`, `corpus_files`, `eole_data` and `validation_corpus`, the training
mixture; `evaluate`; `ablation_layout`, `ablation_config`, `ablation_plan`, `ablation_prepare`,
`ablation_records`, `ablation_report` and `ablation`, the run), `rinchen.config.ablation`,
`rinchen.utils.logged_process` (D5's runner, moved), `corpus_scores` in `rinchen.metrics.bleu_chrf`,
the command `rinchen train ablate` (`rinchen.cli.train`, a D0 stub until now), the four configs
`configs/eole/{multilingual_tiny,ablation_tiny,multilingual_proxy,ablation_priors}.yaml`, the test
helpers `tiny_parallel.py`, `tiny_variant.py`, `train_cli.py`, `fake_ablation.py`, `corpus_rows.py` and
`eole_train_config.py` in `tests/support/`, and `docs/runbooks/07_ablations.md` ([Runbook-07-Ablations](Runbook-07-Ablations)). The design is
`docs/superpowers/specs/2026-11-08-d7-multilingual-ablations-design.md` ([Spec-D7-Multilingual-Ablations](Spec-D7-Multilingual-Ablations)) (amended to the finished code, with
a section listing each ruling and decision made while building); its rulings R1 to R12 and the controller
rulings, made without a review round because the user said "Proceed. I'm going to sleep now. Don't stop
until you finish everything. Commit everything.", are condensed in DECISIONS.md ("2026-11-08: D7
multilingual ablations - the rulings, made without a review round"). Every task was implemented with
tests first and reviewed once (Task 1; Task 2; Tasks 3 to 5 together; Tasks 6 to 8 together with the
`run_logged` fix), two interludes applied the reviews' pure moves and minors, and a spike on the real
Eole preceded the design. A whole-branch review (an independent reviewer, read-only, `9973319..87cabe2`)
ran after the records and found 0 Critical, 1 Important and 7 Minor findings; it reproduced the gate and
every number the records claim. The Important one: `run_logged` replaced an inherited ignore of SIGHUP, so a
`nohup rinchen train ablate` was ended (exit 129, `eole train` killed) by the hangup that `nohup` absorbs;
it is fixed (an ignored SIGTERM or SIGHUP now stays ignored; through the real binary a SIGHUP 4 s into
`eole train` of a `nohup` run now lets it finish with exit 0, and without `nohup` it still exits 129 with
no stray `eole`). The Minor ones: the `ablation_layout` docstring and runbook 07 (`train` imports `spm`)
were wrong and are corrected, `bt_ratio` is capped at 1000, a non-finite score is an `UpstreamError`
and `results.json` is written with `allow_nan=False`, and runbooks 05 and 07 and `D-LOGGED-TERM` now
record the stale variant directories of an earlier matrix, the glob refusal in D5's `run_training` and
`predict` (`export_ct2` is still unguarded), `nohup` and the SIGINT that a shell background job ignores.
Corrections of earlier statements are in DECISIONS.md ("2026-11-08: D7 final review - corrections and
fixes"). Gates, run for real on Linux, CPython
3.14.10 (`just` is not installed here, so the four gate commands were run as one chain), the gate of the
build, on `f7d1bd0` (2026-11-08): `ruff format --check .` clean, `ruff check .` clean, `mypy src` clean,
`pytest -m "not network" -q` -- **5944 passed, 1 skipped, 10 deselected** in 6 min 33 s (4331 on D6's last
commit, 4435 after Task 1, 4861 after Task 2, 5278 after Task 5, 5446 after Task 6, 5655 after Task 7,
5769 after Task 8, 5776 after the `run_logged` fix); the D5 regression set (1,245 unit tests and 23
integration tests with 1 skipped, as of the `run_logged` fix) stayed green after every move. After the
final-review fixes, on `cbd2365`: `ruff format --check .`, `ruff check .` and `mypy src` clean, `pytest -m
"not network" -q` -- **5966 passed, 1 skipped, 10 deselected** in 6 min 37 s; the D5 regression sets green;
**5968 passed** (7 min 43 s on a loaded machine) after the re-review's two added tests (a signal handled
outside Python is left alone, a failed second install restores the first).
Evidence of the STOP gate, through the real `rinchen` binary and the real Eole on the CPU with the GPU
hidden, on the toy set of `tests/support/tiny_parallel.py` (en-mn 1,200 and ru-mn 600 training pairs in
both directions, 300 back-translated pairs per language pair, 100 dev lines per direction) with
`configs/eole/ablation_tiny.yaml` (temperature 0.5, bt ratio 0.5, tag on the source and on the target,
1000 steps of 2048-token batches, 2 threads): the whole command takes 72.7 s (training 33.7 s and 33.0 s,
evaluation 2.6 s each); the integer weights are 22 6 22 6 15 7 15 7 = 100 over 1200, 300, 1200, 300, 600,
300, 600 and 300 rows; the dev chrF of eng-khk, khk-eng, khk-rus and rus-khk is 98.89, 99.23, 97.76 and
96.25 for the source tag (mean 98.03, minimum 96.25) and 99.72, 98.24, 98.32 and 98.33 for the target tag
(mean 98.65, minimum 98.24), BLEU 96.19 to 99.67, no direction tag in any hypothesis (**after D9 added every
reserved symbol to the vocabulary, the same command on 2026-11-09, code `c2d46b5`, gave 95.94, 95.85, 90.89 and
93.67 for the source tag (mean 94.09, minimum 90.89) and 99.45, 99.16, 98.13 and 98.24 for the target tag (mean
98.75, minimum 98.13), BLEU 93.11 to 99.52, no tag leak, 135.7 s on a loaded machine, the checkpoint 3,318,120
bytes where it was 3,289,000: the model has another vocabulary, so another initialisation; the values above stay
as the record of D7's build**); the saved
`config.json` of both checkpoints has a `valid` corpus without prefix keys; a rerun reuses both variants
in 0.76 s; with one `result.json` deleted the rerun only evaluates (3.37 s); with one checkpoint cut in
half the rerun trains that variant again (37.75 s), reuses the other, and the retrained checkpoint has the
same SHA-256 as the first. Those scores rank nothing: the model memorises a templated grammar of 37
nouns, one seed each. A dry run reads the same inputs in 0.71 s and creates nothing. The reviews
re-ran the gate for real and got identical numbers, and checked: a differential probe of D5's runner
and prediction against the old code over 84 scenarios (byte-identical but for two error paths), a 40,000
configuration fuzz of the validator (only `ConfigError`), real Eole accepting what `render` wrote for both
placements, a 240,000-row probe of the mixture (0.16 s load, 413 MiB), the real signals (Ctrl-C exit 130
in 0.17 to 0.36 s, SIGTERM 143 in 0.26 s, SIGHUP 129 in 0.16 s, no stray `eole`). Mixture cost, measured
for this record on synthetic rows of about 175 characters a side: 1,000,000 rows load in 0.32 s with a
peak of 1,550 MiB and build the corpus files in 2.27 s (634 MB); 4,000,000 rows load in 1.09 s with a peak
of 4,758 MiB and build in 11.43 s (2.7 GB); extrapolated, 46 GiB would be reached near 44M rows.
Mutation checks done by hand during the build, one mutant at a time, as recorded per task: Task 1 30,
Task 2 122 (one equivalent survivor), Tasks 3 and 4 every mutant killed except 3 equivalent ones, Task 5 about 135, Interlude A
about 45, Task 6 34 and more, Task 7 about 190, Task 8 54 for the CLI (52 killed at once, 1 by a new test, 1
dead code removed), the `run_logged` fix all but one equivalent, Interlude B about 95, the final-review fixes 17 (all killed); the reviewers' own
mutants: 19 of 20, 17 of 17, 29 of 29.
Findings worth knowing: upstream facts about Eole 0.6.4 and the subprocess wait, recorded in
`docs/VERIFY.md` ([Verification-Log](Verification-Log)) ("D7 findings") and in DECISIONS.md. `D-EOLE-WEIGHT-SEMANTICS`: a corpus `weight` is the
number of consecutive examples per round of a round robin, so the share is `w / sum(w)` whatever the size.
`D-EOLE-UNKNOWN-KEYS`: `eole train` rejects unknown keys at every level and `build_vocab` ignores some, so
the validator carries per-level allow-lists. `D-EOLE-SUFFIX-KEYERROR`: the `suffix` transform raises
`KeyError: ''`, so a suffix tag is not supported. `D-EOLE-BATCH-DEDUP`: Eole silently drops a training
example whose tokenised source equals one in the same minibatch, which loses 1.94%, 35.6% and 50.0% of the
examples of multi-parallel toy data at 1024, 4096 and 16384 tokens when the tag is on the target (0.00%
with the tag on the source); each variant records `source_collision_rate`. The `valid` prefix leak is
`D-EOLE-PREFIX-OVERRIDE` again (a prefix-free, pre-tokenised `valid` corpus avoids it).
`D-EOLE-GLOB-CKPT`: Eole globs the checkpoint directory, so `--out-dir 'out[1]'` trained a whole variant
and then failed, and `out*` scored a sibling's weights (found in review, now refused in the plan).
`D-LOGGED-TERM`: SIGTERM and SIGHUP left `eole train` running (now handled). `D-POLARS-SIGINT` again:
Ctrl-C without `--timeout` was raised only when `eole train` ended, 25.9 s after the signal (now 0.2 s). Same
seed and same thread count give byte-identical checkpoints, different thread counts do not; the default
uniform initialisation shows a plateau until step 600 to 1000 that `xavier_uniform` removes on the toy.
Open gates (none can be done without real data or a GPU): any ablation on real corpora; a measured proxy
config (the priors are untested); the throughput and memory of a real training; Eole-native prediction
and the CTranslate2 export of a tag-on-target model; the weight resolution for many directions (at
`weight_total` 100, half of 32 corpora sit at the minimum weight 1 at temperature 1.0); a streaming
loader for hundreds of millions of rows; the D3 gates assigned to D4, the D5 gates that need real text or
a reader and the D6 gates above stay open. Known and open: concurrent runs into one out dir are not
guarded; SIGKILL of `rinchen` leaves the child running; D5's `export_ct2` fails for an out dir with glob
characters (D5 was not changed); the value types of known Eole keys are not validated; Eole's
`filtertoolong` drops are not counted; the parked review minors are listed in the runbook. NOT verified: any
run on a real corpus or a GPU, `num_workers` above 1 with weights, `xavier_uniform` at scale, Windows and
macOS, the mixture beyond 4,000,000 rows. [EVIDENCE: the gate chain, the integration tests, the runs of the
real binary and the measurement scripts of the runbook, the spike (`spike-findings.md`) and the review
reports, 2026-11-08, commits `c2db16b` through `f7d1bd0`.]

[Previous](State-History-D6) | [Index](State) | [Next](State-History-D8)
