> Moved from `STATE.md` (repository snapshot `bfe3d20`); this page is a record and is not rewritten.

[Back to the State index](State)

**D3 (normalization, sentence splitting, SentencePiece) is done; its STOP
gate is met on the one profile that was actually trained (`tiny_1k`).** Built:
`rinchen.lang.scripts` (`script_of`), the 10-language registry
(`configs/languages.yaml`, `rinchen.config.languages`), `rinchen.config.spm`
and `configs/spm/{tiny_1k,student_64k,teacher_128k}.yaml`,
`rinchen.utils.sampling.temperature_weights`, `rinchen.text.normalize`,
`rinchen.split` (rules for mn_Mong, CJK, Latin and Cyrillic families),
`rinchen.spm.{symbols,corpus,train,check}` (118 reserved symbols), the
`rinchen spm train|check` CLI (`rinchen.cli.spm`), a synthetic 4-language
tiny corpus (`tests/fixtures/spm/tiny_corpus/`, reproducible with
`scripts/build_spm_fixture.py`), a 200-line golden normalization file, and
`tests/{property,golden}/`. Commits `265476f` through `3623e4a` (24 commits,
6 of them `D3 fix:` and 2 plan-text corrections; design and plan in
`076bb41`; `ed45433` added this paragraph, `docs/runbooks/03_tokenizer.md` ([Runbook-03-Tokenizer](Runbook-03-Tokenizer))
and DECISIONS.md's 2026-11-06 entry), plus this commit. The final fix wave
after the whole-branch review (0 Critical; `f75d7d2`, `3623e4a` and this
commit) guarded the splitter against quadratic terminator runs (a differential
check over 250,000 random strings found no difference in splits or match
spans), rejected a blank `corpus_dir`/`output_prefix`, bounded `spm check`'s
reads to its sample, pinned the trainer options, the exit-4 mapping and the
normalize-before-tags contract, and recorded the open gates in DECISIONS.md.
STOP gate, run for real on Linux with Python 3.14.10, 2026-11-06:
`uv run pytest tests/golden -q` -- **289 passed** in 0.15 s (200 golden
lines, 83 Cyrillic-label checks, 6 file-level checks);
`time (uv run rinchen spm train --config configs/spm/tiny_1k.yaml && uv run
rinchen spm check --model data/tiny/spm/tiny_1k.model --corpus-dir
tests/fixtures/spm/tiny_corpus)` -- exit 0, **real 1.004 s** for the whole
command (three reruns: 0.98 to 0.99 s), so the plan's "under 10 seconds" gate
is met with a wide margin. That time is almost all start-up: `uv run rinchen
--help` alone takes 0.48 s per invocation (the CLI imports every subcommand
group, FastAPI under `rinchen.cli.annotate` the largest), while in-process
`train_spm` took 0.045 to 0.055 s and `check_spm` 0.012 s (scratch timing
script on a temp copy of the tiny config, three runs). The check printed
coverage 1.0000 for all four languages, `byte_fallback: on`, `ok`; the model
has exactly 1000 pieces. The `data/tiny/spm/` artifacts were deleted
afterwards (gitignored). Full gate (the four commands run individually,
`just` is not installed on this box): `ruff format --check .` -- 124 files
already formatted; `ruff check .` -- all checks passed; `mypy src` -- no
issues found in 63 source files; `pytest -m "not network" -q` -- **912
passed, 6 deselected** after the final fix wave (878 before it; plus one
unrelated pydantic UserWarning from `manifest/model.py`). What was and was not
exercised: only `tiny_1k` was ever trained, on synthetic pseudo-word text, so
its 1.0000 coverage says nothing about real data; `student_64k` and
`teacher_128k` are schema-validated YAML only and `data/clean/spm_corpus` does
not exist; no real corpus has been normalized, split or tokenized; no CI run
of this branch is recorded here. The golden file's 200 expected values were
derived by hand and independently re-derived by a reviewer with 0
disagreements across all 200 lines.
`spm train` writes no manifest. Known limitations, three items flagged for
human review (ZWNJ/ZWJ stripped in mn_Mong; the Mongolian and Kazakh
abbreviation extras; the O-umlaut look-alikes `normalize` does not fold) and
the `add_dummy_prefix` revisit-before-D8 note are in DECISIONS.md. The D3
research follow-up below resolved the ZWNJ/ZWJ flag (kept stripping, with an
audit gate before D5) and the `add_dummy_prefix` note (default kept, tag added
as a token), and narrowed the abbreviation flag by a published handbook
source; the O-umlaut flag is still open.
Process gotcha: the editor tools (Write/Edit) convert backslash-u escapes into
the raw characters, so any file that holds invisible or look-alike characters
as escapes must be re-checked with `grep -nP '[^\x00-\x7F]'` after editing.
[EVIDENCE: `docs/superpowers/plans/2026-11-06-d3-normalization-sentencepiece.md` ([Plan-D3-Normalization-SentencePiece](Plan-D3-Normalization-SentencePiece)),
`docs/runbooks/03_tokenizer.md`, live `uv run pytest tests/golden -q`, timed
`rinchen spm train` + `spm check`, and the four gate commands, 2026-11-06,
commits `265476f` through `3623e4a`; the final fix wave's differential
splitter check and gate run, same day.]

**Notes for D4 (from D3's final review).** Run `normalize` on raw text first,
before any reserved symbol is inserted. `split` assumes normalized input: the
Cyrillic family under-splits before a Latin-uppercase or digit start and the
Latin family can over-split before a lowercase start after an unlisted
abbreviation, so log boundary errors by family on a ~1k-sentence sample before
tuning. `read_lines` and `sample_balanced` materialise the corpus: budget the
memory for it, or add a streaming reader before the student/teacher runs.
Count the Fita-like substitutes, uppercase `Y` and U+200C/U+200D in the real
corpora before freezing the vocabulary. `add_dummy_prefix` is decided (kept;
see the D3 research follow-up below). `spm train` writes no manifest, so D8
must hash the model itself.

**D3 research follow-up (branch `d3-research-followup`, cut from `main` at
`93ffdf2`; merged into `main` locally by fast-forward to `2346cea` on
2026-11-06, not pushed).** The three open decisions were
researched and recorded in DECISIONS.md ("2026-11-06: D3 follow-up - the three
open decisions, resolved by research"; evidence, sources and the reproduction
harness in `docs/research/2026-11-06-mongolian-controls-and-spm-tags.md` ([Research-Mongolian-Controls-and-SPM-Tags](Research-Mongolian-Controls-and-SPM-Tags))): (1)
the `<2xx>` target-language tag is inserted at token level after SentencePiece
(Eole's `prefix` transform in training, the CTranslate2 wrapper at inference)
and `add_dummy_prefix` stays at its default, which settles the
`add_dummy_prefix` item in the notes above; (2) ZWNJ and ZWJ stay stripped in
`mn_Mong`, with safeguards, which resolves that FLAG to keep-stripping with an
audit gate before D5 (the Mongolian-reader review the old FLAG asked for has
not happened); (3) the converter emits NNBSP before separated suffixes, and
`normalize` keeps NNBSP and MVS and maps neither. One code change: the Cyrillic
splitter has per-language abbreviation sets (a shared base plus Mongolian-only
and Kazakh-only sets), so Kazakh-only entries no longer apply to Mongolian or
Russian and the other way round, and the Kazakh set gained the dotted
abbreviations of the Kazakh punctuation rules (Syzdykova, handbook chapter,
2000, reprinted at bilim-all.kz; the units year, century, second, minute and
hour, and one more form each of "and so on" and "and the like"). Gates: D4 -
abbreviation induction and a boundary-error sample per language, the count of
o-like substitutes and uppercase Y in real khk_Cyrl, an audit of U+200C,
U+200D, U+180A..U+180F and U+202F in any real traditional-script text; D5 - the
converter never emits ZWJ or ZWNJ (a validator enforces it) and emits NNBSP, a
render check in the target fonts, and the abbreviation and suffix questions
that need a Mongolian reader; D8 - the tag and prefix design with its listed
tests, per-direction corpora against a custom transform, and sanitising
reserved strings in raw text. Not verified: no Mongolian reader judged any
render, only two Noto Sans Mongolian builds were tested, the texts of MNS
5552:2005 and MNS 4333:1996 were not retrieved, Eole per-direction corpora were
not run end to end, and the abbreviation entries still lack an orthographic
authority (the Kazakh ones rest on a published handbook chapter, the Mongolian
ones on web usage evidence). Full gate on this branch's head, run individually
(`just` is not installed): `ruff format --check .` -- 124 files already
formatted; `ruff check .` -- all checks passed; `mypy src` -- no issues found
in 63 source files; `pytest -m "not network" -q` -- **938 passed, 6
deselected** (912 before this branch plus 26 new splitter tests), with the same
pydantic UserWarning as before. Commits on top of `93ffdf2`: `ce35cad` (the
splitter change and its tests), `ec611fc` (the research note), `719a741` (the
records) and a last commit that corrects provenance and wording found in
review. [EVIDENCE: live runs of the four gate commands and of the harness
scripts, 2026-11-06.]

[Previous](State-History-D2) | [Index](State) | [Next](State-History-D4)
