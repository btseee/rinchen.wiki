> Moved from `STATE.md` (repository snapshot `bfe3d20`); this page is a record and is not rewritten.

[Back to the State index](State)

**D4 (filtering and mining) is done and merged into `main` locally; its STOP
gate ("tiny filter run green") is met locally.** It was built on branch
`d4-filtering-mining`, cut from `main` at `2346cea`, which was fast-forwarded
into `main` on 2026-11-07 (merge tip `b38eaae`) and then deleted. `main` is not
pushed and no CI run covers D4.
Built: the corpus Parquet contract (`rinchen.corpus`: `CORPUS_SCHEMA`,
`corpus_frame`, `scan_corpus`, `write_corpus`), `rinchen.config.filters` and
`configs/data/filters.yaml`, the seven filter stages and `run_pipeline`
(`rinchen.filter`: `script_ratio`, `numbers`, `length`, `lid` with the B7
`GlotLID` wrapper, `minhash`, `labse`, `qe` with the MetricX-QE adapter
`qe_eole.py`), `rinchen.mine` (`Embedder` and LaBSE, the B6 `align`,
`match_documents`, `pairs`), `rinchen filter run` and `rinchen mine align`
(`rinchen.cli.{filter,mine}`, with the error-to-exit-code mapping shared with
`rinchen spm` in `cli/errors.py`), `Manifest.status`, test helpers in
`tests/support/`, and `docs/runbooks/04_filtering_mining.md` ([Runbook-04-Filtering-Mining](Runbook-04-Filtering-Mining)). 22 commits before
this one (`fb8c6d7` design and plan; `e882113` through `102509a` the code, its
review fixes and the test hardening), then the records commit and a final
review-fix commit (below). The design is
`docs/superpowers/specs/2026-11-06-d4-filtering-mining-design.md` ([Spec-D4-Filtering-Mining](Spec-D4-Filtering-Mining)) (updated to
the finished code); the 17 rulings, made without a review round because the
user asked for no check-ins, are condensed in DECISIONS.md ("2026-11-07: D4
filtering and mining"). STOP gate and gates, run for real on Linux, CPython
3.14.10, 2026-11-07 (`just` is not installed here, so the four gate commands
were run individually; the figures are those after the final review-fix
commit): `ruff format --check .` -- 176 files already formatted;
`ruff check .` -- all checks passed; `mypy src` -- no issues found in 85 source
files; `pytest -m "not network" -q` -- **1702 passed, 10 deselected** (1656
before the final review fixes, 938 on the branch point; the end-to-end test in `tests/unit/test_cli_filter.py` runs
the CLI on the 50-row planted corpus and gets 28 kept rows with the planted
reason counts exact, `qe` skipped). Numeric gates, on
synthetic planted data: MinHash recall 0.98 and precision 1.0 (gate 0.95);
aligner F1 0.989 on seed 11, mean 0.993 and minimum 0.978 over seeds 11 to 30,
with `merge_penalty` 0.3 (0.906 without it; gate 0.95); numbers filter handles
`1,5` and `1.5`; QE stage skipped cleanly without a scorer or CUDA. `network`
checks, run with `uv run pytest -m network -q` on the RTX 5070 Ti machine
(Intel Core Ultra 7 265K, 46 GiB RAM, driver 595.99.02, models in the local
caches): **10 passed** (13.3 s and 12.6 s on two runs); four are D4's and ran against the real models
-- GlotLID parity (wrapper top-1 label equals the raw fastText label for 200
of 200 fixture lines; the 20 `mn_Mong` golden entries are synthetic) and the
default-config check (no fixture line flagged), LaBSE (cosine 0.90 for a
translation pair against 0.11 for an unrelated one) and MetricX-QE (0.0 and
0.09 for good pairs against 9.9 and 25.0 for a mismatched pair); the other six
are the older D0 checks (PyPI, the torch index, `uv lock`, the fasttext shim),
which also passed. None could not run. Measured throughput and memory
(`docs/runbooks/04_filtering_mining.md`, "Estimates"): GlotLID on CPU 77,000
lines/s on all cores and 6,500 on one core (38-character lines; 55,000 and
5,900 at 116 characters); LaBSE about 5,500 sentences/s at batch 128 (2,400 at
117 characters), 2,091 MiB of GPU memory; MetricX-QE 500 pairs/s at batch 32
(226 at 127/156 characters), 4,935 to 5,041 MiB. Real-model integration run
(not a validation): 24 `khk_Cyrl` -> `eng_Latn` rows through `rinchen filter run`
with the real GlotLID, LaBSE and MetricX-QE, 9.5 s wall; the 16 natural pairs
were kept and the 8 planted bad rows (2 Russian sources, 2 changed numbers, 2
mismatched translations, 1 exact duplicate, 1 very long target) were rejected as
`lid_src`, `numbers`, `labse`, `duplicate`, `len_ratio_char`; one natural pair
was close to a floor (`lid_src` 0.623, Buryat 0.377, floor 0.5). The Mongolian
sentences were written by the assistant and not reviewed by a Mongolian
reader. A 12-line `rinchen mine align` run gave 12 correct 1-1 rows in 6.3 s.
Findings worth knowing: GlotLID v3 labels Chinese `cmn_Hani` or `wuu_Hani`,
never `zho_Hans`, and has no `mn_Mong` (the default accept table and the
wrapper's pre-detector handle both; Simplified versus Traditional is not
checked); LaBSE used to stay on the GPU while the QE model ran (6,665 MiB
allocated in all, against a `run_pipeline` docstring that said otherwise): the
pipeline now releases the embedder after the `labse` stage and the QE stage runs
with 4,866 MiB allocated (6,387 MiB used on the device, 1,068 idle; measured in
the real `filter run` command over the 24-row smoke corpus, not tried on an 8
GiB card); the installed `huggingface_hub` ships `hf`, not `huggingface-cli`, and the download
writes `models/lid/model_v3.bin` while the default config reads
`models/lid/glotlid_v3.bin`. NOT verified: every threshold on real data (none
exists), the aligner on real embeddings (calibrated on synthetic additive data
only), the no-GPU path with the real adapter, LaBSE on CPU, `filter run` on more
than 24 rows. The D3 gates assigned to D4 stay OPEN because they need real
text: abbreviation induction and a boundary-error sample per language; counts
of o-like Latin substitutes and uppercase `Y` in real khk_Cyrl; an audit of
U+200C, U+200D, U+180A..U+180F and U+202F in real traditional-script text
before D5. `match_documents` is a library function with no command yet, and
there is no CometKiwi adapter. [EVIDENCE: the four gate commands, `uv run
pytest -m network -q`, the scratch measurement scripts and the smoke runs
described in the runbook, 2026-11-07, commits `fb8c6d7` through `102509a`.]

Final review fixes (whole-branch review of `2346cea..8cbd39f`, one commit after
`8cbd39f`): both commands refuse a run that would overwrite its own input
(`filter run --corpus` equal to `scored.parquet` or `kept.parquet` of the out
dir, `mine align --out` or its manifest equal to `--src` or `--tgt`; exit 2),
and an out dir that holds another stage's manifest (exit 3); the pipeline
releases the LaBSE embedder after the `labse` stage and its docstring is true
(`Releasable`, `SentenceTransformerEmbedder.release`); the skip and commit
protocol of the two commands lives in `manifest/stage.py`; Parquet and manifest
writes go through a uniquely named temporary file; `fasttext-wheel` is recorded
in the manifest's `tool_versions`; the wall-clock assertion of the aligner test
is gone; the filter config shares its path validators with the SentencePiece
config; the runbook and the spec were corrected. The 24-row smoke run was
repeated with the release in place (exit 0, `kept 16 of 24 rows`), and `uv run
pytest -m network -q` passed again (10 passed, 12.4 s).

[Previous](State-History-D3) | [Index](State) | [Next](State-History-D5)
