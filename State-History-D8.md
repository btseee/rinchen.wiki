> Moved from `STATE.md` (repository snapshot `bfe3d20`); this page is a record and is not rewritten.

[Back to the State index](State)

**D8 (teacher training) is done on branch `d8-teacher-training`; its STOP gate (a tiny teacher trains 200
CPU steps without NaN, the loss falls by at least 30 %, it resumes, completes and is averaged) is met
locally.** The branch is stacked on `d7-multilingual-ablations` (cut from it at `b1a8a47` on 2026-11-08), is
not merged and not pushed (the overnight run made no merge and no push), and no CI run covers it. It is 12
commits ahead of `d7-multilingual-ablations` and 60 ahead of `main` as of the commit `D8: final review fixes`
(`0378265`, the last commit before the one that carries these records: with it 13 and 61; at `3e357ae`, the
last commit of the build, it was 10 and 58). It is machinery, not a
result: the only data it ever ran on is the templated toy set of D7, no real corpus exists, **no GPU was
used** (this machine has a GeForce RTX 5070 Ti that the owner did not authorise for a run; every Eole process
of D8 had `CUDA_VISIBLE_DEVICES=""` and `gpu_ranks: []`), and `configs/eole/teacher.yaml` is a table of
unmeasured priors that Eole's schema accepts and nothing has trained. Built: `rinchen.train.checkpoints` (step
directories, `is_complete`, the run identity, `launch.json`), `curves` (`parse_train_log`, `loss_gate`),
`average` (`average_checkpoints`), `launch` (`launch`, the resumable launcher), `gpu_rules`, `launch_command`
(`command.sh`), `run_lock` (an exclusive `flock` that the Eole processes inherit), additions to `eole_cfg` (the
teacher keys, the `resumes` flag), `eole_run` and `corpus_files`, `rinchen.utils.integers` and
`run_logged(inherit_fds=)`, the commands `rinchen train launch` and `rinchen train average` and the option
`rinchen train ablate --prepare-only` (`rinchen.cli.train_runs`, `train_common`, `train`), the configs
`configs/eole/{teacher,teacher_tiny}.yaml`, the test helpers `step_dirs.py`, `fake_launch.py`,
`fake_eole_process.py`, `launch_cli.py` and `signal_handlers.py` in `tests/support/`, and
`docs/runbooks/08_teacher.md` ([Runbook-08-Teacher](Runbook-08-Teacher)). The design is `docs/superpowers/specs/2026-11-08-d8-teacher-training-design.md` ([Spec-D8-Teacher-Training](Spec-D8-Teacher-Training))
(amended to the finished code, with a section listing each ruling and decision made while building); its
rulings S1 to S10 and the controller rulings, made without a review round because the user said "Proceed. I'm
going to sleep now. Don't stop until you finish everything. Commit everything.", are condensed in DECISIONS.md
("2026-11-08: D8 teacher training - the rulings, made without a review round"). Built task by task with tests
first after a spike on the real Eole (Tasks 1 and 2; 3 and 4; 5; 6, the STOP gate; an interlude; Task 7, the
optional two-rank CPU gloo test, was SKIPPED and the runbook says so). One review ran (an independent
reviewer, Tasks 1 to 6, `ab405e7..7c57d76`): no Critical finding, three Important ones, each reproduced and
fixed in the interlude (a SIGKILL of the launcher released the run lock while Eole kept training, so the next
launch started a second Eole into the same checkpoint directory; a run started by hand from `command.sh` left
no log, so a later launch saw neither a NaN nor an early stop; `is_complete` raised for a damaged zip central
directory), and eleven Minor ones (four fixed, the rest documented in the runbook). **A second, independent review of the
whole branch (`b1a8a47..90c3865`, read-only) then ran: Ready with fixes, no Critical finding, two Important
ones and seven Minor ones; it reproduced the gate twice and every number of the STOP gate.** Its fix wave (the
commits `D8: final review fixes` and `D8: final review fixes, docs`) fixed I-1 (`run_logged` did not kill the
process group when Eole's leader exited non-zero on its own, so the spawned rank processes of a multi-GPU run,
which hold no lock, would have trained on and the next `launch` started a second training into the same
checkpoint directory; the group is now killed after a failed leader, a clean exit is left alone), I-2 (the
TensorBoard events of `tensorboard: true` landed in the working directory of whoever launched: `launch` now
defaults `tensorboard_log_dir` to `<run directory>/tensorboard` in the effective config, so it is in every
attempt config and in the run identity), M-1 (a step directory copied in from a run of another architecture
was resumed from, because Eole ignores the config's `model` section on a resume: `launch` now compares the
saved model with the config's and refuses, best effort, a copy of the same architecture is not detected) and
M-4 (the real exception class in the `is_complete` message). Left open on purpose: M-2 (raising `train_steps`
after an early stop does nothing), M-3 (two hand runs appended to one attempt log: the NaN scan spans it), M-6
and M-7 (design notes); the records in `DECISIONS.md` ([Decisions](Decisions)) ("2026-11-08: D8 final review - corrections and fixes")
correct the statements the review showed false (the group was NOT always killed; the TensorBoard events did NOT
stay in the run directory; `eole_cfg.py` has 837 lines, not "about 844"). **A scoped re-review of the fix wave
ran afterwards: approved with minors (a quoted number in a config was taken for a foreign checkpoint: fixed in
`D8: re-review minors`, gate 7194 passed, 1 skipped, 10 deselected in 10 min 23 s; the other minors are documented in
the runbook).** Gates, run for real on Linux, CPython 3.14.10: `ruff format --check .`, `ruff check .` and
`mypy src` clean and `pytest -m "not network" -q` -- 6148 passed after Task 1, 6485 after Task 2, 6588 and 6829
after Tasks 3 and 4, 6853 and 7020 after the two commits of Task 5, 7048 after Task 6 (10 min 36 s on a loaded
machine), 7085 and then **7114 passed, 1 skipped, 10 deselected** after the interlude (10 min 10 s and 10 min 50
s; 5968 on D7's last commit) and again, with the build's records in the tree (only documents had changed), 7114
passed, 1 skipped, 10 deselected in 10 min 34 s of pytest (10 min 37 s with ruff and mypy, which were clean), and
**7187 passed, 1 skipped, 10 deselected** after the final review's fix wave (`D8: final review fixes`, 10 min 19 s
of pytest, 10 min 22 s with ruff and mypy, clean); the D5 and D7 regression sets stayed green (1284 passed at the
interlude, 1839 passed (1831 before) after the fix wave), as the plan required. Mutation checks by hand, one
mutant at a time, as recorded per task: Task 1 36, Task 2 70 (one equivalent removed), Task 3 about 145, Task 4
about 110, Task 5 14 and about 74 (three equivalent survivors), the interlude about 50, the final review's fix wave
36 (one equivalent); the first reviewer's own 25 of 25.
Evidence of the STOP gate, through the real `rinchen` binary and the real Eole on the CPU with the GPU hidden,
on the toy set of `tests/support/tiny_parallel.py` with `configs/eole/teacher_tiny.yaml` (64 wide, 2+2 layers,
2048-token batches, 200 steps, a validation and a save every 50, 2 threads), measured again for the runbook on
2026-11-08 (Intel Core Ultra 7 265K, 20 cores, 46 GiB): `ablate --prepare-only` 0.78 s; `launch` from nothing
25.61 s, `completed`, training `xent` 5.44, 5.40, 4.64, 2.81, 2.28, 2.14 at steps 10, 20, 50, 100, 150, 200 (a
60.7 % fall; the gate asks 30 %), validation perplexity 83.6869, 16.6115, 10.1611, 8.81733, no NaN, the weights
of `step_200` SHA-256 `32a1c92e...` (the spike's value for an uninterrupted run; **after D9's vocabulary
invariant, 2026-11-09: `xent` 5.81, 5.76, 4.93, 2.91, 2.33, 2.13, a 63.3 % fall, validation perplexity 106.851,
18.3535, 10.4948, 8.73594, the weights `6f5e836c7553...`, 3,318,120 bytes, in 34.5 s on a loaded machine; the
values of 2026-11-08 stay as the record of D8's build**); a second `launch` 0.73 s,
`already_complete`, the run directory unchanged; with the weights of `step_200` cut in half, `launch` resumed
from step 150 (9.60 s, `incomplete step directories skipped: [200]`, the log starting at `Step 160/  200`,
`launch.json` unchanged) and finished with other weights (`7e62604f...`, after D9 `b665b997...`: a resumed run is not the
uninterrupted one, because the data stream restarts at line 1 of every corpus), a separate run of 100 steps
extended to 200 resumed from step 100 (`Step 110/  200`, 13.50 s) and lowering `train_steps` or changing the
learning rate was refused (exit 2, nothing written); `average --last 3` (steps 100, 150, 200) 0.74 s, 58 of 62
tensors averaged; a real SIGTERM ended the launcher with 143 in 0.21 to 0.26 s with no Eole process left and
the next launch finished the run; a SIGKILL of the launcher left the Eole running, which kept the lock, so the
next launch was refused (exit 2) and the one after the orphan ended said `already_complete`. Those numbers
rank nothing: the model memorises a templated grammar. ARITHMETIC, not measurement (the formula reproduces the
real tiny checkpoint exactly, 820,458 tensor elements and 3,289,000 bytes; 827,738 elements and 3,318,120 bytes
after D9, with a vocabulary of 344 instead of 232): the teacher shape (24+12 layers,
hidden 1536, feed-forward 4096) has 1,004,601,868 parameters with a 64,000-piece vocabulary and 1,102,969,868
with 128,000, a step directory of 12.1 and 13.3 GB (fp32 weights plus 8 bytes per parameter of Adam state), and
the config's batch is 8 x 8 x 16384 = 1,048,576 padded tokens per update.
Findings worth knowing: upstream facts about Eole 0.6.4, in `docs/VERIFY.md` ([Verification-Log](Verification-Log)) ("D8 findings") and in
DECISIONS.md. A resume is `training.train_from: <model_path>/step_N` with an absolute `train_steps`; the data
stream restarts, the RNG and the EMA are not restored, scheduled lists restart, the optimiser options come from
the checkpoint (a new learning rate is silently ignored, hence the identity rule); Eole's saver is not atomic
(a kill mid-save leaves a silent mix of two steps when resumed through `model_path`); Eole has no averaging tool
and `average_decay` saves the EMA in place of the live weights; a NaN loss does not stop Eole (exit 0, NaN
checkpoints); `eole train` spawns the per-GPU processes itself (no torchrun), `world_size` 2 with no `gpu_ranks`
is a silent no-op, `timeout` (60 s) is the collective timeout and must be hours because rank 0 alone validates
and saves, early stopping runs on rank 0 only and a multi-process job then dies with exit 1 after the timeout,
the statistics gather has a 4096-byte buffer (about 100 corpora), the loss is divided by `world_size` twice
(`max_grad_norm` acts `world_size` times looser), and the wheel ships no training recipes. The checks of
`is_complete` catch every truncation (800 of 800) but not a flipped byte in the tensor data (random single-byte
flips flagged: weights 3 of 200, optimizer 1 of 200, `config.json` 138 of 200, `vocab.json` 179 of 200).
Averaging neither helps nor hurts beyond noise on the toy and hurts in the steep part of the curve.
Open gates (none can be done without real data or a GPU): everything on a GPU (bf16, NCCL, flash attention,
multi-GPU, multi-node, the tokens per second, the memory and the 13 GB checkpoint write of the teacher shape,
a one-GPU smoke test that the owner has to authorise); the quality of the teacher shape and every value of
`teacher.yaml`; whether averaging helps a real teacher; the real two-rank early stop (only unit fakes and the
spike's CPU shim); a live abort on NaN (it is detected when an attempt ends); `flock` on network file systems;
the D3 gates assigned to D4, the D5 gates that need real text or a reader and the D6 and D7 gates stay open.
Known and open: `--write-only` leaves an existing manifest with a stale `command.sh` digest; an
`already_complete` rerun re-hashes the final step directory (GB scale); a hand-run `command.sh` is not guarded
by the lock; the lock is held by Eole's leader only (the rank processes of a multi-GPU run hold none), so a rank
can outlive a leader that died while the launcher was gone too; the comment of `teacher.yaml` cites master plan
lines 511 to 514 where the teacher block is 511 to 516 (configs were not touched); M-2, M-3, M-6 and M-7 of the
final review (above); the parked minors are listed in the runbook. NOT verified: any run on a GPU or a real corpus, the multi-process path under NCCL, Windows and
macOS. [EVIDENCE: the gate chain, the integration test module, the real-binary runs and the arithmetic script of
the runbook, the spike (`spike-findings.md`) and the review reports, 2026-11-08, commits `36559a1` through
`0378265`.]

[Previous](State-History-D7) | [Index](State) | [Next](State-History-D9)
