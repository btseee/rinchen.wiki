> Moved from `DECISIONS.md` (repository snapshot `bfe3d20`); this page is a record and is not rewritten.

[Back to the Decisions index](Decisions)

# 2026-11-12: D6 to D15 merged into main and pushed

[DECISION. The owner ordered it in one sentence ("merge and push everything to main branch") after the records of D15 were handed back; every earlier entry of this file that says a stacked branch is not merged or not pushed describes the state when it was written.] `main` (`0d534a3`, the commit that records the D5 merge, 82 commits above `origin/main`) was fast-forwarded to `3260d1a`, the tip of `d15-tiny-pipeline`: the tips of `d6-synthetic-data` to `d14-maintenance` are all ancestors of it, so there is no merge commit and the history of each milestone stays as it was built (305 commits above `origin/main` at `9e7b0ec`, which held no commit that `main` lacked when it was fetched on 2026-11-12, so the push is a fast-forward of the remote). No blob over 20 MB is in the range and the repository has no active git hook. The branch refs `d6-synthetic-data` to `d15-tiny-pipeline` stay in the local repository, each equal to `main` or an ancestor of it, and were not pushed. What stays the owner's: the `GracefulRunner` decision (D15's subclass as built, or the one-line root fix in D14's `SubprocessRunner`), every run on a GPU, real data and scorers, and `just accept`.

[EVIDENCE.] Before the merge: `git merge-base --is-ancestor` of `main` and of each of the nine earlier branches against `d15-tiny-pipeline`; `git fetch origin main`, the one network step besides the push; the full gate at the code tip `08848c1` (25,243 passed, 1 skipped, 10 deselected) and the 1,500 tests that read a document, rerun at `3260d1a`. GitHub Actions had never run for D3 to D15: its first run is the one this push starts, and the result of the `tiny` job (its 45 minutes, loopback sockets, `hashFiles` in a step condition, the upload) is UNMEASURED at the time of this entry.

[Previous](Decision-2026-11-12-D15-Review-Fix-Wave-and-Re-review) | [Index](Decisions)
