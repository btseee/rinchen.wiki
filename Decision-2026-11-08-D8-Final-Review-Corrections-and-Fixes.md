> Moved from `DECISIONS.md` (repository snapshot `bfe3d20`); this page is a record and is not rewritten.

[Back to the Decisions index](Decisions)

# 2026-11-08: D8 final review - corrections and fixes

An independent review of the whole branch (`b1a8a47..90c3865`, 11 commits, read-only) found no
Critical problem, two Important ones (I-1, I-2) and seven Minor ones (M-1 to M-7). It reproduced the
gate twice (7114 passed, 1 skipped, 10 deselected in 658 s and 657 s), the STOP gate twice (every
number of the entries above, the 8-GPU `command.sh` of the runbook byte for byte, the arithmetic,
the signal exits 130, 129 and 143, the lock inheritance with the real Eole); it did not repeat the
mutation checks. This entry records what it found, how the findings were fixed (commits `D8: final
review fixes` and `D8: final review fixes, docs`), and CORRECTS in words the statements of the
entries above that the review showed false. The entries above are not rewritten.

[EVIDENCE: Corrections of earlier statements.] (1) The runbook (the "Orphans" row and "Signals"),
the spec and the entries above said that `launch` runs Eole in a session of its own and kills the
process group. The group was killed only on a timeout, Ctrl-C, SIGTERM and SIGHUP; when Eole's leader exited non-zero by
itself (a Python error, the OOM killer, `kill -9` of `eole train`) the group was left alone. Eole's
per-rank processes are `torch.multiprocessing` "spawn" children started with `close_fds=True`
(`bin/run/train.py:59`), so they do not inherit the lock descriptor either: after such a crash the
ranks of a multi-GPU run would have trained on, writing `step_N`, while `launch` reported exit 4, the
lock was free and the next `launch` started a second training into the same `model_path` (the hazard
of the first review, through another door). The review reproduced it with the real Eole on the CPU
(SIGKILL of `eole train` alone: launcher exit 4 in 0.26 s, lock free, the resource tracker and a
data-loader worker of the group alive after the launcher returned) and with a fake that starts a
`close_fds` child and exits 1 (the child alive, no lock, a second `launch` started Eole again 0.13 s
later). The ranks themselves are a source reading and a fake: no run had several ranks. (2) The
records said that the training curves of `teacher.yaml` (`tensorboard: true`) go to the run
directory, or listed the missing `tensorboard_log_dir` as open without saying what it costs. Eole's
default is the relative path `runs/eole` (`config/common.py:166`) plus a start-time subdirectory
(`utils/report_manager.py:117-119`): the events of every attempt landed in a new directory under the
working directory of whoever launched, outside the run, and from the repository root in `/runs/`,
which `.gitignore` hides. The review reproduced that with the real binary. (3) The ledger and the
runbook said that `eole_cfg.py` had "about 844 lines" (it has 837) and that the STOP gate module has
"28 tests" (28 collected from 25 functions; 30 from 27 after the fix wave). The earlier "two reviews"
of the ledger were one (Tasks 1 to 6), as the entries above already say. The comment of
`configs/eole/teacher.yaml` still cites master plan lines 511 to 514 for what is on 511 to 516; the
fix wave did not touch configs.

[DESIGN: The fixes.] I-1: after the leader of a command has exited with a non-zero code or by a
signal on its own, `run_logged` sends SIGKILL to its process group (`os.killpg`) before it reads the
log for the message, suppressing `ProcessLookupError` (nothing left, the usual case) and
`PermissionError`. The success path is unchanged on purpose: the verified hazard is a crashed leader,
a clean exit has no such survivors, and a command that leaves a process running deliberately is not
`run_logged`'s to stop. The leader has been reaped when the group is signalled: its pid stays
reserved as the group id while any member lives, and with none left the call finds no group; a pid
that the system recycled into a new group between the reap and the call (pids are handed out in
sequence, so it takes a wrap-around within microseconds) would be hit, an accepted residual risk.
D5 and D7 share `run_logged`; the one change to their tests is in `tests/support/fake_process.py`:
`FakeProcess` now has a `pid` (2**31 - 2, a number no system hands out, so a signal to its group
is `ProcessLookupError` and cannot reach a real group) where it had none on purpose, and five D5
tests that make the fake child fail needed it. After a SIGKILL of the LAUNCHER nothing sweeps the
group (unchanged known limit). The lock is held by Eole's leader only, so on a multi-GPU run it
lasts as long as the leader. I-2: `launch` adds `tensorboard_log_dir: <run directory>/tensorboard`
(an absolute path) to the effective config when `tensorboard` is true and the config names none; a
named directory is kept. It is an effective value like the others, so it is in every rendered
`launch/train-<k>.yaml` and in the identity. Checked against `training.model_path` (also a path
inside the run directory), which is in the identity as the config writes it, and done the same way:
a run directory that moved is another run for both (the config's `model_path` has to be edited and
its identity changes; the default changes with the directory), and a relative and an absolute
spelling of one run directory are one run (the default is spelled absolute; `model_path` is whatever
the config says). A run started before this change with `tensorboard: true` and no directory would be
refused as another config (none exists: no real run was ever made). The default is not validated a
second time: it is plain text of a run directory that has passed the `$` check, so a second
`validate_train_config` could not fail and would be dead code; a directory the config names is
validated with the rest of the config. M-1: Eole ignores the `model` section of the config when it
resumes and builds the model of the checkpoint's saved `config.json`, so a step directory copied in
from a run of another architecture was resumed from. `checkpoints.architecture_mismatch(saved_config,
model)` (a pure function over the parsed JSON) compares the keys both name (`architecture`,
`hidden_size`, `heads`, `transformer_ff`, the embeddings' width and position scheme, the layers,
width, heads, feed-forward size and position scheme of the encoder and the decoder; a key either side
lacks is not compared); `latest_complete(model_path, *, model=None)` passes over a complete directory
that differs, like an incomplete one, with `StepDirectory.of_another_model` set; and `launch` (and
`--write-only`) raises a `ConfigError` (exit 2) when no directory is left and some were skipped for
their model, naming the newest one's first differing key and both values, without writing or
starting anything. With a resume point the newer directories of another model are skipped like
incomplete ones (the same `incomplete step directories skipped` line, whose wording now covers them;
Eole overwrites them if the run reaches their step). Best effort: provenance cannot be proven, and a
copy of the SAME architecture from another run is not detected (operator rule: never copy checkpoints
into a run's `model_path`). The layout compared is Eole 0.6.4's, copied from a real step directory
into `tests/support/step_dirs.py`, and the fake Eole of the launcher tests writes it. Cost if wrong:
a later Eole that spells one of these keys differently would make every resume a refusal; the
integration tests resume real checkpoints, so they would fail first. M-4: `is_complete` words an
unreadable file `<name>: cannot be read (<exception class>: <reason>)`; the weights file is opened
first because `safetensors` words every failed open as `FileNotFoundError`, a refused one included.

[EVIDENCE: Tests and measurements of the fix wave.] The new tests fail on the code before the fix
(the sweep, the default, the guard and the message by assertion; the guard's module by an import
error) and pass after it. Mutants, one at a time with the caches cleared, all killed except one
equivalent: I-1 9 (no sweep, sweep on exit 0 too, each suppression dropped, SIGTERM, the leader
only, a wrong group, positive codes only, the launcher-level one), I-2 8 (one equivalent: a falsy
explicit directory replaced by the default cannot be reached, the empty value is refused by the
validator first), M-1 15 (every key of the table, the absent-key rules on each side, the flag, the
launcher's raise, its order, the resume point with and without the model, the newest directory
named), M-4 4. Real Eole on the CPU, GPU hidden (2026-11-08): I-1: a 120-step tiny launch, SIGKILL of
the `eole train` leader alone at step 60 (the group: the leader, the resource tracker, a data-loader
worker): the launcher exited 4 in 0.26 s with "eole train failed: killed by signal 9", no member of
the group was left at once or 3 s later, the lock was free, no manifest was left, and the next launch
printed `resumed from: 50`, `attempt: 2`, `status: completed`, `steps: 120`; an integration test
(scenario I of `tests/integration/test_train_tiny_teacher.py`) pins it and fails on the old code (two
survivors). I-2: a 60-step launch from a scratch working directory with `tensorboard: true`, then a
resume to 80 steps: both attempts' event files under `<run>/tensorboard/<stamp>/`, nothing under
the working directory and no `runs/` in it or in the repository root. M-1: a real 64-wide `step_50`
copied into the checkpoint directory of a 128-wide run with its launch record: exit 2 in 0.8 s,
"... step_50: config.json: model.hidden_size is 64 in the checkpoint but 128 in the config ...",
Eole not started; the same real checkpoint copied into a 64-wide run: accepted, `resumed from: 50`.
The full gate: `ruff format --check`, `ruff check` and `mypy src` clean, 7187 passed, 1 skipped, 10
deselected (baseline 7114) in 10 min 19 s of pytest (10 min 22 s with the checks). D5 and D7
regression set 1: 1839 passed (1831 before). D5 and D7 integration set (`tests/integration -k "script_conv or convert_script or tiny_ablation or train_evaluate or tiny_teacher"`): 75 passed, 1 skipped, 8 deselected in 7 min 46 s (the STOP gate module is 30 of them).

[EVIDENCE: Known and left open on purpose.] M-2: raising `train_steps` after an early stop returns
`early_stopped` at the old step (pinned by a test); to go on, start a new run directory; cost: no
note tells the operator the request was ignored. M-3: running a hand-run `command.sh` twice appends
two runs to one `attempt-<k>.log` and the NaN scan spans the whole log, so a NaN of the first run
keeps refusing a clean second one; start a new attempt or clear the log; cost: a false refusal in the
safe direction (read from `curves.py`, not reproduced with the fake). M-6: `eole_cfg.py` (837 lines)
carries key lists, value rules, the resume rule, merge, render and file I/O, and `average` imports
`manifest.stage` for `sha256_of`; cost: cohesion only. M-7: the `--write-only` look at the lock is
not a hold (documented since Task 5). Also still open: the comment of `teacher.yaml` cites master
plan lines 511 to 514; a skipped step directory of another model shares the `incomplete step
directories skipped` line of the CLI with the incomplete ones (its reason is printed only when no
directory is left); a rank process outliving a leader that died while the launcher was gone too is
covered by nothing; everything on a GPU and under NCCL. A scoped re-review of the fix wave had not
run when this entry was written.

[EVIDENCE: addendum to the D8 final review entry, from its scoped re-review (approved with minors, no Critical or Important
finding). (1) The checkpoint-shape guard compared the config's model numbers with the checkpoint's by plain equality, and Eole
accepts `hidden_size: "64"` (and the other integer keys as text) and saves 64: a run whose config quoted its numbers trained to
step_40, then every relaunch was refused as another model's checkpoint (repro: real Eole, 40 steps). Fixed in `D8: re-review
minors`: a decimal text equals the number it spells (an existing test that used the text "64" as its example of a value of another
kind now uses a list; its intent, a mismatch and not an error, is unchanged). (2) A config that omits `encoder.layers`,
`decoder.layers`, `heads` or `transformer_ff` lets a same-width checkpoint of another depth through: documented in runbook 08
(set them all; `teacher.yaml` does). (3) An explicit relative `tensorboard_log_dir` is kept as written, so its events land relative
to the launch directory: documented (give an absolute path or none). (4) The runbook 05 and 07 descriptions of `run_logged` and
the D5 spec do not mention the sweep of the process group after a non-zero leader exit; nothing in them is false. Left as is: the
documented pid-reuse window of that sweep (the pid_max is 4194304 and pids are handed out sequentially, so a reuse needs a full
wrap within microseconds; an exact fix with `waitid(WNOWAIT)` would replace the polled wait that the D5 and D7 tests record).
Cost if wrong: none beyond the documentation.]

[Previous](Decision-2026-11-08-D8-Teacher-Training-Rulings) | [Index](Decisions) | [Next](Decision-2026-11-09-D9-Document-Level-Rulings)
