> Moved from `STATE.md` (repository snapshot `bfe3d20`); this page is a record and is not rewritten.

[Back to the State index](State)

**D5 (script converter) is done and merged into `main` locally; its STOP gate (tiny
converter exported and served) is met locally.** It was built on branch
`d5-script-converter`, cut from `main` at `4eac98f` on 2026-11-07, fast-forwarded into
`main` the same day (merge tip `862e176`) and deleted; `main` is not pushed and no CI run
covers it. It is a
scaffold, not a quality converter: the rule baseline spells 237 of 1,022 held-out dictionary
words exactly, the tiny model memorises a 500-word fixture (and gets 17 of 52 held-out
fixture words right), the full profile was never trained, and there is no real parallel
script data or Mongolian reader behind any of it.
Built: `rinchen.script_conv` (`alphabet`, `validate` with `is_script_word`, `segments`,
`eval`, `fallback`, `rules`, `data`, `char_model`, `config`, `train`,
`export`, `runtime`, plus the package data `lexicon.tsv` and `standardized_variants.tsv`),
the `rinchen convert-script` commands `build-data`, `train`, `export`, `apply` and `eval`
(`rinchen.cli.convert_script`; its `_subprocess` runner, `run_logged`, now lives in `rinchen.utils.logged_process`, moved by D7), the rendered Eole configs `configs/eole/converter.yaml` and
`converter_tiny.yaml`, `configs/spm/converter_char.yaml`,
`scripts/build_script_conv_fixtures.py`, the Wiktionary reference and the fixtures built from
it (`tests/fixtures/script_conv/`), `tests/integration/` with its helpers in `tests/support/`,
`manifests/ucd_standardized_variants.json`, and `docs/runbooks/05_script_converter.md` ([Runbook-05-Script-Converter](Runbook-05-Script-Converter)).
25 commits ahead of `main` at the merge (`862e176`); `ed7ead9` design and plan,
`2186b83` through `7517915` the code and its review fixes, `14e04ba` the runbook and
records, then the parked minors, the final review fixes and their docs; the last commit is the
one that records this). A whole-branch review found no Critical issue and four Important ones,
all fixed: an empty valid split is refused because `eole train` divides by its row count
(ruling V), the character model lives in the run directory and `export` checks its hash
against the train manifest (W), the harvest scripts are not shipped and the runbook says so
(X), and `run_training` takes the profile so the CPU-only checks run there. The design is
`docs/superpowers/specs/2026-11-07-d5-script-converter-design.md` ([Spec-D5-Script-Converter](Spec-D5-Script-Converter)) (updated to the finished
code); its 13 rulings and the 24 amendments A to X, made without a review round because the
user asked for no check-ins, are condensed in DECISIONS.md ("2026-11-07: D5 script
converter" and "2026-11-07: D5 final review"). Gates, run for real on Linux, CPython 3.14.10, 2026-11-07 (`just` is not
installed here, so the four gate commands were run as one chain, on the tree of the final
review fixes, before the docs commit): `ruff format --check .` -- 223 files already formatted;
`ruff check .` -- all checks passed; `mypy src` -- no issues found in 99 source files; `pytest
-m "not network" -q` -- **2833 passed, 1 skipped, 10 deselected** in 177 s (179 s for the four
commands) (1702 passed on `main`; the integration tests train real Eole models and make the
suite slower).
Numeric gates, tiny profile (2/2 layers, d64, 1000 steps, dropout 0, `--threads 2`),
CPU only: CER 0.0051 (Cyrillic to script) and 0.0128 (script to Cyrillic) on the 448
training words (gate 0.15); NNBSP, MVS and selector counts kept in 78 of the 81 words that
carry them (gate 90%); CTranslate2 against Eole on 448 of 448 words in both directions (gate
0.99); `ScriptConverter` word exact match 441 of 448 = 0.984 (gate 0.90) and 448/448
against Eole in both directions, with no rule fallback and no invalid output; training 34.8
s to 37.4 s over five runs (gate 150 s); export 2.3 s to 3.5 s; the real `rinchen` binary
ran `build-data`, `train --profile tiny`, `export`, `apply` and `eval` in a temporary
directory (CER 0.0051, word accuracy 0.9844). Rule baseline, measured once after the rules
were frozen: the fallback (one letter map and five contextual rules) spells 237 of 1,022
held-out words exactly (0.2319, CER 0.2342; development 231 of 1,005 = 22.99%, CER 0.2345),
against dictionary spellings that are not letter for letter. On the 52 fixture words the
corpus builder held out as validation the tiny model reaches CER 0.2444 and 0.2982 (17 and
14 of 52 words exact): it memorises. Throughput, CPU, a new process per run, median of ten:
`apply` takes 0.715 s for one word, 0.79 s for 500 and 0.82 s for 1,000 (about 1,200 words/s
end to end, about 10,000 words/s once the model is loaded). Length ratio of script over
Cyrillic over the 2,027 reference pairs, quantiles 0.01, 0.05, 0.5, 0.95 and 0.99: 0.83,
1.00, 1.17, 1.50 and 1.95; they are word-level and NOT wired into
`configs/data/filters.yaml`.
Findings worth knowing: two upstream defects, both worked around and recorded in
`docs/VERIFY.md` ([Verification-Log](Verification-Log)). `D-CT2-EOLE-CUDA`: the CTranslate2 `eole_ct2` converter segfaults (exit
-11, empty `model.bin`) when a CUDA device is visible, so the export always hides the GPU.
`D-EOLE-PREFIX-OVERRIDE`: Eole copies the `valid` corpus's prefix into the checkpoint and the
checkpoint overrides the prediction config, so `eole predict` ignored the requested tag
(reverse direction: 67 of 448 words wrong, CER 0.0533 against 0.0128); `predict`
pre-tokenises and runs Eole with no transforms, and D8 and D11 per-direction Eole
evaluations must do the same or their parity gate fails spuriously. Also: Eole takes one
validation corpus (the script-to-Cyrillic direction has no validation loss); the master
plan's forbidden key names are not Eole fields (the real ones are `heads_kv`,
`sliding_window`, `relative_positions_buckets` and the rotary fields); Eole expands `$` over
the config text; `python -m eole` does not run; the master plan's "300 CPU steps reach CER
<= 0.15" is false as written (the tiny profile needs 1000 steps, dropout 0).
Open gates (none can be done without real data or a reader): the audit of U+200B, U+200C,
U+200D, U+2060, U+FEFF, U+180A..U+180F and U+202F in real traditional-script text, before the
joiner-stripping policy is frozen; the render check in Noto Sans Mongolian 2.001 and 3.103;
the review of the lexicon, the golden words and the fallback by a Mongolian reader; `mn_Mong`
length-ratio bounds for the D4 filter; training the full profile on real parallel script
data. NOT verified: any output by a Mongolian reader; the Wiktionary reference's
independence of mechanical derivation and its Mongolia-only provenance; the GPU path and the
full profile (its YAML never went through Eole's own config class); Windows and macOS; the
built wheel (that the two data files ship); every threshold on real data; throughput beyond
1,000 words on one machine. [EVIDENCE: the four gate commands, the integration runs, the
worked example, the measurement scripts and the reproductions of both upstream defects
described in the runbook and in `docs/VERIFY.md`, 2026-11-07, commits `ed7ead9` through
the final review fixes.]

[Previous](State-History-D4) | [Index](State) | [Next](State-History-D6)
