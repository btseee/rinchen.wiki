> Moved from `STATE.md` (repository snapshot `bfe3d20`); this page is a record and is not rewritten.

[Back to the State index](State)

**D10 (distillation and students) is done on branch `d10-distillation`; its STOP gate (through the real `rinchen`
commands and the real Eole and CTranslate2 on the CPU: a tiny teacher of 2,000 steps is exported, its KD corpus of the
toy training sources is generated, a tiny student of 2 encoder and 1 decoder layers trains for 2,000 steps from random
initialisation on KD text mixed 1:1 with the originals, its dev chrF is at least 95.0 and at least the teacher's minus
3.0, and its own CTranslate2 export decodes what Eole decodes on at least 95 % of 200 dev sentences) is met locally.**
The branch is stacked on `d9-document-level` (cut from it at `7d0c166` on 2026-11-09), is not merged and not pushed, and
no CI run covers it. It is 16 commits above `d9-document-level` and 94 above `main` (the design commit is `e5ff644`; the code tip
is `233ba33`, `D10: re-review minors`; the code tip before it is `cc917e2`, `D10: fix the vocabulary padding that a teacher
hypothesis could hold`; the gate is `e67b05e`; the records are `D10: runbook, spec amendments and state and decision
records` and `D10: record the re-review`). It is machinery, not a distillation result: the only data it ever ran on is the templated
toy sentences of `tests/support/tiny_parallel.py`, no real corpus and no real teacher exist, **no GPU was used** (the owner
did not authorise it; every Eole process had `CUDA_VISIBLE_DEVICES=""` and `gpu_ranks: []`, every CTranslate2 translator
was built on `device="cpu"`, the converter runs with the device hidden), and `configs/eole/student_server.yaml` and
`student_edge.yaml` are tables of unmeasured priors that Eole's schema accepts and nothing has trained. Built:
`rinchen.export.eole_ct2` (D5's converter call MOVED out of `script_conv.export`, which re-exports it),
`rinchen.train.{distill_export,distill_export_files,distill_saved_config}` (a checkpoint of ours exported to CTranslate2
with a record and a manifest; the tag placement read back from the saved config; `verify_export`),
`distill_teacher` (the teacher as D6's `Translator`; six counters), `distill_sources`, `distill_shards`,
`distill_generate` (KD generation over D6's shard store and selection, with a fingerprint that covers the teacher's
files), `distill_corpus`, `distill_mix` (the exact integer ratio) and `distill_prepare` (the student's data and config),
the commands `rinchen distill export|generate|prepare|evaluate` (`cli/distill*.py`), the configs
`configs/eole/student_{server,edge,tiny}.yaml`, one dict entry in `synth/tags.py` (generator kind `teacher` gives origin
`ft`), the keyword `kd_tag` of `eole_data.data_section` and the group `kd`, the test helpers `distill_{cli,exports,
gate,gate_refusals,gate_stages,teachers}.py`, `fake_ct2.py`, `planted_kd.py` and `planted_student.py` in `tests/support/`,
and `docs/runbooks/10_distillation.md` ([Runbook-10-Distillation](Runbook-10-Distillation)). The design is `docs/superpowers/specs/2026-11-09-d10-distillation-design.md` ([Spec-D10-Distillation](Spec-D10-Distillation))
(amended to the finished code, with section 8 listing each amendment made while building); its rulings T1 to T16 and the
controller's two rulings (partial KD coverage scales the originals of a direction without KD by K+O; the commands hash
every input once) are condensed in DECISIONS.md ("2026-11-09: D10 distillation - the rulings, made without a review
round"), made by the builders and the controller without a review round of their own (none is an approved decision, each lists
what it costs if wrong). Built task by task with tests first after a spike on the real Eole and CTranslate2 (Tasks 1 to
7, then ONE combined review, a fix wave, a scoped re-review with a small wave of its own, and the records). **The
combined review (an independent reviewer, read-only, Tasks 1 to 7,
`e5ff644..e67b05e`) found: ready with fixes, 0 Critical, 2 Important and nine groups of Minor findings.** The Important
ones: the tag placement of an export was the operator's word and never checked although the checkpoint's saved
`config.json` records it (a source-tag teacher exported with `--tag-placement tgt` exited 0 with a vouching manifest, and
`generate` over it gave 1,190 rows of which 1 matched an authentic target); and a KD hypothesis holding the unknown piece,
a reserved symbol or a direction tag decoded to literal text and passed D6's selection. The fix wave (`D10: fix the tag
placement of an export that its checkpoint contradicts`, `D10: fix the reserved and unknown pieces in a teacher
hypothesis`, `D10: review minors`, `D10: fix a placement test that read the files of other tests`, `D10: fix the
vocabulary padding that a teacher hypothesis could hold`) fixed both, the cheap Minor ones (the export is built in a
private directory beside the output and renamed into place; the vocabulary entry count is cross-checked; the student
headers; a message) and left open on purpose the ones that `docs/runbooks/10_distillation.md` lists under "Known limits"
(`generate` exits 0 with few or no rows; a resumed generation reports this process's teacher counters only; "exact" means
exact weights; memory and scale; no collision rate printed for the `tgt` placement; the gate's test file of 893 lines).
**The scoped re-review of the fix wave (an independent reviewer, read-only, `e67b05e..cc917e2`) approved it with minors: 0 Critical, 0 Important, six Minor findings and a few nits.** Its probes on real artifacts (CPU, GPU hidden): a wrong tag placement is refused with exit 2 and leaves nothing (no output directory, no private directory, no log), for `export` and `evaluate`; SIGINT during an export exits 130 and SIGTERM 143, both removing the private directory, while a SIGKILL leaves the hidden `.<name>.<random>/export/` directory; the placement rule derived the right placement of 323 launcher-written `src` configs and 8 `tgt` ones (no false refusal); ten real sources through the teacher with beam 4 and `n` 4 gave `reserved_symbol` 0. The minors fixed in ONE commit (`233ba33`, `D10: re-review minors`, tests first, 21 mutants): the converter's "exited 0 but left no `model.bin`" message now names `--out-dir`, not the private directory that is gone (`export_ct2` takes an optional `reported_dir`); the refusals of `distill_saved_config.py` quote corpus names and prefixes escaped and cut to 80 characters; and `distill export` and `distill evaluate` print one line, `tag placement: checked against the saved config` or `tag placement: stated, not recorded in the checkpoint`, and write `tag_placement_check` (`checked` or `stated`) into the manifest status (the export record is unchanged). Documented, not fixed: a hard kill (SIGKILL, an out-of-memory kill, power loss) of an export leaves a hidden `.<name>.<random>/export/` directory beside the output, as large as the model, safe to delete when no export is running and swept by nothing; exports made before the check hold no saved config and cannot be re-checked (re-export is the remedy); shards generated before `cc917e2` were made without the reserved-symbol filter and the fingerprint has no rule version, so the same inputs reuse them (delete the `shards-*` directories made before it, or use `--force`); and the nits (`saved_tag_placement` is used by tests only, the two file readers live in `distill_saved_config.py`, the reserved set is built after the model load, an interrupt between the rename and the `published` flag). 
Gates, run for real on Linux, CPython 3.14.10: `ruff format --check .`, `ruff check .` and `mypy src` clean and
`pytest -m "not network" -q` -- 8517 passed after Task 1, 8676 after Task 2, 8808 after Task 3, 9064 after Task 4, 9220
after Task 5, 9395 after Task 6, 9439 after Task 7 (21:08), 9706 passed, 1 skipped, 10 deselected after the fix
wave (`cc917e2`, 20:57) and **9750 passed, 1 skipped, 10 deselected** after the re-review wave (`233ba33`, 20:29), against 8252 at the end of D9; the D5 to D9 regression sets stayed green. Mutation checks by hand,
one mutant at a time, as recorded per task: 63, 88 (2 equivalent survivors), 95 (and 22 fingerprint mutants), 109, 87 and 65
for Tasks 1 to 6, ten classes for the gate, 23 for the placement fix and 21 for the re-review wave.
Evidence of the STOP gate, through the real `rinchen` binary on the CPU with the GPU hidden (2 threads), measured by the
gate and again for the runbook on 2026-11-09 (Intel Core Ultra 7 265K, 20 cores, 46 GiB; the machine was loaded by other
work, so the times are longer than idle; every count and score below was the same in the spike, in the gate and in the
runbook's run): the tiny teacher through `ablate --prepare-only`, `launch` (2,000 steps, 78 s) and `average --last 2`;
`distill export` (5.1 s; `model.bin` 2,034,311 bytes, SHA-256 `b7f33d88d5fa...`, `shared_vocabulary.json` 344 entries,
2/2 layers, hidden 64); `distill generate` (2.8 s): 3,600 sources, 3,599 rows (1 `no_survivor` and 1 `dropped_purity`,
both `khk_Cyrl-rus_Cyrl`), `matches reference` 3,583 of 3,599 (1,200, 1,191, 597 and 595), 10 shards, the rerun reuses 10 of
10 with the same rows, the teacher counters all 0 but `sources` 3,600 (`reserved_symbol` 0); `distill prepare --mix 1:1` (1.7 s):
original weights 22, 6, 22, 6, 15, 7, 15, 7 and KD weights 28, 28, 22, 22 (200 in all, 12 corpora, 400 validation lines,
`src_vocab_size` 641), `--mix 3:1` 84, 84, 66, 66 (exactly 3 times, a dry run writes nothing); the student through `launch`
(65 s; 2 encoder and 1 decoder layers in its saved `config.json`); `distill evaluate` (4 s each) on 100 dev lines per
direction: teacher chrF **98.20** (98.51, 98.29, 97.79, 98.20), student **98.58** (98.82, 99.30, 97.54, 98.67), no tag leak,
no dev line in training; `distill export` of the student (3.8 s; `model.bin` 1,835,438 bytes); CTranslate2 greedy against
`eole predict` greedy **200 of 200 equal**, "This is the star." gives the Mongolian "Энэ бол од."; a second student with a
500-piece SentencePiece model prepared (`src_vocab_size` 501) and trained for 200 steps; fifteen refusals, each exit 2 in 1.0
to 1.3 s with Eole and the converter not started. The thresholds (teacher chrF at least 90.0, student at least 95.0 and at
least the teacher's minus 3.0, CTranslate2 equal to Eole on at least 95 %, at least 3,550 KD rows) were not lowered. **The toy
ranks nothing**: three seeds of the student span 1.9 chrF (98.58, 98.59, 96.68), the originals-only student (97.01) is inside
the spread, and 99.6 % of the KD targets equal the authentic targets: do not read the gate as evidence that KD helps.
Findings worth knowing: upstream facts about CTranslate2 4.8.4 and Eole 0.6.4, in `docs/VERIFY.md` ([Verification-Log](Verification-Log)) ("D10 findings") and in
DECISIONS.md. CTranslate2 maps an unknown tag to `<unk>` silently, cuts a hypothesis at `max_decoding_length` and a source at
1,024 pieces silently (ask for the end token and cap the source yourself), and returns a forced target prefix as the first
token of every hypothesis; its converter keeps the whole padded vocabulary of the checkpoint, so the model can emit `<blank>`
and padding tokens that decode to their letters. **Selecting by MBR over the beam's n-best lowered the agreement of the KD
targets with the references on the toy (99.6 % to 76.4 %; ranks 2 to 4 are 41 chrF below rank 1)**, so the top hypothesis is
the default. **Eole's batch deduplication drops 5.2 % of the examples when the KD corpus is mixed untagged (798 of 15,360), and
0 % with the `<ft>` tag**, which `prepare` adds by default. A student with unequal depths (2/1) trains from random
initialisation with no code change; a 3/1 shape at the same recipe did not converge in 2,000 steps (chrF 38). The tag
placement IS in the saved `config.json` of a checkpoint our launcher wrote, which the spike had missed.
Open gates (none can be done without real data or a GPU): a real teacher's KD corpus and the measured quality of a student
distilled from it; the real mix ratio, the repeat factor that is too high, the n-best and MBR on a real teacher and the QE
thresholds (the real scorer was never loaded); the real students' training (`student_server.yaml` and `student_edge.yaml` are
priors: speed, convergence, learning rate, steps, the depth recipe); the real share of Eole's deduplication and whether `<ft>`
at inference helps; everything on a GPU or in float16 or int8, the export of a 1.1 B-parameter teacher (time, memory, a 13 GB
checkpoint's hashing); the strict parity and quantisation gates (D11); the D3 gates assigned to D4, the D5 gates that need real
text or a reader and the D6 to D9 gates stay open.
Known and open: the limits listed in the runbook (`generate` exits 0 with few or no rows; a resumed generation reports this
process's counters only and the manifest key `teacher.name` is the KD corpus name; "exact" means exact weights, `num_workers`
above 1 with weights was not run and `--mix 10000:9999` has no guard; memory and scale unmeasured; no collision rate printed by
`prepare`; `distill evaluate` on an unparseable `config.json` exits 3; the export record does not say whether the placement was
derived or stated, which the manifest and a printed line now do; the "cannot continue from" wording of `verify_source`;
the hidden directory a hard-killed export leaves; exports made before the check; shards generated before `cc917e2`);
`distill_export.py` has 775 lines, `eole_cfg.py` 860, `launch.py` 886 and the gate's test file 895 (the limit is 900); the student gate's margin (95.0 against 98.58, the lowest seed
96.68): if it flakes elsewhere raise `train_steps`, never lower the gate. NOT verified: any run on a GPU or a real corpus,
CTranslate2 on another device, float16 or int8, `num_workers` above 1 with weights, the `tgt` placement for a real student,
KeyboardInterrupt with a real CTranslate2 call, Windows and macOS. [EVIDENCE: the gate chain, the integration test module, the
real-binary runs and the measurement scripts of the runbook (`scratchpad/d10-t8/`), the spike (`spike-findings.md`) and the
review reports, 2026-11-09, commits `e5ff644` through `233ba33`.]

[Previous](State-History-D9) | [Index](State) | [Next](State-History-D11)
