> Moved from `STATE.md` (repository snapshot `bfe3d20`); this page is a record and is not rewritten.

[Back to the State index](State)

**D2 (human test-set annotation app) is done; its STOP gate is fully met,
including a whole-branch post-hoc review pass and a green CI run.**
Pushed to `origin/main` 2026-11-02 (commit `d7e0248`); CI run `41473011127`
passed clean on `ubuntu-24.04` with no further fixes needed. See the full D2
paragraph below for the original build (commits `3f94ca9` through
`8d9beab`). A subsequent whole-branch review found and fixed 6 Important
and 6 worthwhile Minor findings (commits `7ace665`, `ed9ce04`, `79edb74`,
`d86dced`, `b7e7771`, and this commit): a real data-loss bug where
concurrent requests crashed with `sqlite3.ProgrammingError` and returned
HTTP 500 (`db.connect()` now passes `check_same_thread=False`); a
permanently-orphaned-claim bug where a refresh/double-click/back-button
abandoned an in-progress task forever (`claim_next_task` now re-serves an
annotator's existing `assigned` task); a non-atomic claim race that could
let two annotators claim the same task (the claiming `UPDATE` now checks
`status='pending'` and `cursor.rowcount`, retrying once on a lost race); a
missing traditional-script export round-trip test (added, passed on
first run); two fixtures and one test file that mislabeled
Latin-transliterated ("galig") Mongolian text as Cyrillic, a direct
violation of CLAUDE.md's permanent "NEVER: Use galig/Latin informal
Mongolian" rule (replaced with genuine Cyrillic Mongolian text, Unicode
block U+0400-U+04FF); a vertical-script toggle button that changed
nothing because no CSS defined the class it toggled, present on only one
of three task templates (now flips the element's own inline
`writing-mode` style directly, on all three templates); and a UI dead end
after every task submission (submit routes now re-render the annotator's
next task instead of a static "Submitted." page). Also fixed: `slots=True`
added to `models.py`'s dataclasses (convention match), a stale
`annotation_app/` line in `README.md`, a misattributed docstring citation
in `agreement.py`, and this file's/`CLAUDE.md`'s/the runbook's own
staleness (D2 was previously undocumented here as done; the runbook's
queue-priority note described pre-fix behavior; see DECISIONS.md's
2026-11-02 entry and the full D2 paragraph below for detail). Full gate after all fixes: `uv run
ruff format --check .` -- 93 files already formatted; `uv run ruff check
.` -- all checks passed; `uv run mypy src` -- no issues found in 50 source
files; `uv run pytest -q -m "not network"` -- **161 passed, 6 deselected**;
`uv run pytest -q` -- **167 passed**. [EVIDENCE: live `just gate` /
`uv run pytest -q` runs, 2026-11-02, commits `7ace665` through this one.]

[Previous](State-History-D0-D1) | [Index](State) | [Next](State-History-D3)
