> Moved from `STATE.md` (repository snapshot `bfe3d20`); this page is a record and is not rewritten.

[Back to the State index](State)

**D6 (synthetic data) is done on branch `d6-synthetic-data`; its STOP gate (a tiny synth
run through the CLI with a fake generator) is met locally.** The branch was cut from `main`
at `0d534a3` on 2026-11-07, is not merged and not pushed (the overnight run made no merge
and no push), and no CI run covers it. It is 25 commits ahead of `main` as of the commit `D6: re-review minors` (the last commit
of the branch; `38297c4` was the last code commit of the final fix wave, and the re-review's
minors followed it). It is a tested
pipeline, not a pipeline that ever ran: no vLLM or llama.cpp server, no NLLB or MADLAD
CTranslate2 model and no GPU was used by any test or measurement, every client path was
tested against fakes, no real monolingual corpus exists, the prompts are the builder's
wording and were never tried on a model, and no Mongolian reader has judged anything.
Built: `rinchen.mbr` (`Utility`, `ChrfUtility`, `NegatedUtility`, `select`), `rinchen.synth`
(`tags`, `translator`, `prompts`, the shared `_chat_completions` base with the vLLM and
llama.cpp clients, `ct2_baselines` for NLLB and MADLAD, `_candidates`, `_texts`, `shards`,
`select`, `plan`, `bt`, `ft`, `run`), `rinchen.config.synth` with `configs/data/synth.yaml`,
the command `rinchen synth run` (`rinchen.cli.synth`), the test helpers `planted_synth.py`,
`synth_cli.py` and `fake_llm_server.py` in `tests/support/`, and
`docs/runbooks/06_synthetic.md` ([Runbook-06-Synthetic](Runbook-06-Synthetic)). The design is
`docs/superpowers/specs/2026-11-08-d6-synthetic-data-design.md` ([Spec-D6-Synthetic-Data](Spec-D6-Synthetic-Data)) (updated to the finished code);
its 12 rulings and the 22 amendments A to V, made without a review round because the user
said "Proceed. I'm going to sleep now. Don't stop until you finish everything. Commit
everything.", are condensed in DECISIONS.md ("2026-11-08: D6 synthetic data"). Every task was
reviewed and fixed once, a batch of parked review minors followed (`510258d`), and an independent
whole-branch review then ran (no Critical finding, three Important ones: Ctrl-C did not cancel
the queued requests in the real binary, `write_corpus` failed for an `--out-dir` containing `[`,
and a bit flip in a shard could write wrong text into the corpus on a resume); its fix wave is
`38297c4` and corrects earlier statements, in DECISIONS.md ("2026-11-08: D6 final review -
corrections and fixes"). Gates, run for real on Linux, CPython 3.14.10 (`just` is not installed
here, so the four gate commands were run as one chain), the last gate of the code, on `38297c4`
(2026-11-08): `ruff format --check .` clean, `ruff check .` clean, `mypy src` clean, `pytest -m
"not network" -q` -- **4330 passed, 1 skipped, 10 deselected** in 193 s (3 min 16 s for the four
commands; the same counts again with these records added) (4294 on `510258d`, 2833 at the D5
merge); **4331 passed** (199 s) after the re-review's one added test, the cancelled-future guard of
the polled wait.
Evidence, all through the CLI in process with planted fakes: the 40 planted rows give exactly
sources 40, candidates 60, empty 5, purity 10, QE 10, copy 0, no candidates 5, no survivor 20
and selected 15 for both `bt` and `ft` (without QE: QE 0, no survivor 10, selected 25), in 5
shards and 5 translator calls of 8 texts, 42 ms of wall time (median of 7); the corpus
validates against `CORPUS_SCHEMA`; origins `bt` and `synth_llm`; a run that dies after shard 1
exits 4, leaves two shards, and the resumed run requests only shards 3 to 5 and ends with the
rows of an uninterrupted run (identical apart from the `created` stamp). MBR cost: `n * (n - 1)`
chrF calls per segment (12, 56 and 240 for n = 4, 8 and 16), 2.2 s, 9.9 s and 43 s per 1,000
189-character segments. Input handling, 200,000 rows of about 200 Cyrillic characters:
`read_monolingual` 0.16 to 0.20 s, `plan_shards` 0.11 s (about 544 bytes per row of Python
tuples), `job_fingerprint` 0.56 s, peak RSS about 323 MiB with 65 MiB at start (an extrapolation
to ten times the rows, about 2.5 GiB, was not measured). Mutation checks done by hand during
the build, one mutant at a time, as recorded per task: MBR 42, config 110, prompts 49, clients
121, CT2 52 (and 18 more in the fix round), shards 80, selection 58 (about 45 more in the fix
round), runner 60 (40 more after the refactor), CLI about 52, end batch 35; every survivor was
shown to be an equivalent mutant.
Findings worth knowing: four upstream facts, recorded in `docs/VERIFY.md` ([Verification-Log](Verification-Log)). `D-POLARS-GLOB`:
`pl.read_parquet` and `pl.scan_parquet` expand `[`, `*` and `?` in a path as a pattern, so a
shard directory named `run[1]` made every shard unreadable and a resume silently regenerated
everything (`glob=False` everywhere, the read-back of `write_corpus` included since the final
fix wave). `D-POLARS-PANIC`: a damaged Parquet file can raise `PanicException`, a
`BaseException` (caught); in 150,000 single-bit flips of a small shard-shaped file 276 panicked,
8 aborted the process with a Rust allocation failure (not catchable) and 65,607 decoded without
error to different data; through `ShardStore.read` the structural checks alone caught 0.3% of
the flips of a 98 KB shard (63.7% decoded to different candidates), which the build had put at
about 1% and accepted, so every shard now carries a SHA-256 of its content in the Parquet
metadata that `read` checks last (no flip of three test shards, 9,888, 26,712 and 3,000
sampled, decoded to different rows without an error; the digest is not a signature and a
damaged file can still abort the process). `D-POLARS-SIGINT`: once polars is imported a SIGINT
does not wake an untimed `concurrent.futures.wait()`, so Ctrl-C did not cancel the queued
requests (through the real binary: exit 130 6.33 s after the signal with 40 of 40 requests
sent); the clients now wait in 0.2 s slices (0.27 s and 16 of 40 once; 0.77 to 1.06 s in five repeats), and the requests already in
flight still finish.
`D-CT2-NUMHYP`: libctranslate2 4.8.4 raises "The number of hypotheses cannot be greater than
beam_size * patience" at the first batch, so `Ct2Config` rejects `n > beam_size` at load. Also:
the first draft of the spec had the QE floor in the wrong direction (MetricX-QE is lower-is-
better, D4's `max_metricx_qe`); the selection compares purity and QE in float32 as D4 does (a
three-script Japanese candidate sums to 0.8999999999999999 and failed 0.9 in float64); purity
is a script check, not a language check (Kazakh and Russian Cyrillic score 1.0); the job
fingerprint covers the operational knobs and omits the prompt wording and the model weights, so
those silently reuse stale shards; `--seed` only names the shard directory and does not reach the
server's sampling seed; per-shard selection equals one global selection for scorers that depend on
the (source, translation) pair alone (746 random comparisons in review).
Open gates (none can be done without a real generator, data or a reader): running any real
generator (the servers, the NLLB and MADLAD models, their token conventions, prompt quality,
throughput, GPU memory); a Mongolian reader's judgement of any output; calibrating the QE floor,
the script share and every default; a language identifier on the synthetic side; COMET and MetricX
as MBR utilities; training-time `<bt>` and `<ft>` insertion (D7 and D8). Known and open:
concurrent runs into one out dir are not guarded; a damaged shard file can still abort the
process; the minors the final review left (a QE chunk loop that duplicates D4's, `plan.py`
importing `Kind` from `select` and the small indirections around it, a `base_url` with a space
inside the host, no CPython 3.14 assertion at the console entry except `doctor`, an `OSError` of
`scorer.release()` worded as an output write failure), listed in the runbook. NOT verified: any
real server or model, the MADLAD and NLLB token conventions, the real MetricX-QE
scorer inside D6, Windows and macOS, memory beyond 200,000 rows and of a whole `run_job` beyond the
tiny run. [EVIDENCE: the gate chain, the integration test, the worked example, the measurement
scripts and the reproductions of the four upstream facts described in the runbook and in
`docs/VERIFY.md`, 2026-11-07 and 2026-11-08, commits `8d2cd7f` through `38297c4`; the final fix
wave added 36 tests, checked 22 mutants by hand (the two that survive are equivalent: a poll
interval of 5 s, because any timed wait is interrupted at once, and a wait without
`FIRST_EXCEPTION`, which only delays noticing a failure by at most 0.2 s), and re-ran the real
binary against a loopback stand-in for a server (the interrupt, and `out[1]`, `out*`, `out?` and
`out[a-z]`).]

[Previous](State-History-D5) | [Index](State) | [Next](State-History-D7)
