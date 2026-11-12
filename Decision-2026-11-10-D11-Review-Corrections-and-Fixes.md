> Moved from `DECISIONS.md` (repository snapshot `bfe3d20`); this page is a record and is not rewritten.

[Back to the Decisions index](Decisions)

# 2026-11-10: D11 review - corrections and fixes

A combined review of D11's Tasks 1 to 11 by two independent read-only reviewers (R1 on `17549f8..6ed0e72`, R2 on `6ed0e72..b6d57a4`) found: ready with fixes, 0 Critical and 7 Important findings (3 and 4). They checked and found
sound: the record's strictness, the hash once before any parse, the staging and cleanup on every failure path, the layering (by an independent grep), the deleted D10 tests having successors, the alignment of the forced prefix,
truncation and counters, the lazy imports, the translate contract, the packaging (offline wheel and sdist), the parity method, the error shape on 404, 405, 413, 422 and 500, shared-batch isolation, the batcher under a 400-round
seeded stress, closed metric label sets, per-app registries, the precedence of the settings, the command's order, the skip list against the lock, the health check's JSON parse, the honesty of the gates (S3 signals only when
queued, S5 not vacuous, S6 with a control) and that no request text reached a log or a message (about 40 request shapes with a planted marker). The fix wave (nine commits, `b6d57a4..4bfaa5e`, failing test first, mutation-checked)
fixed:

- I-1 (`966387a`): a document-level export returned `no_output` for every sentence not decoded inside an aligned window; a hypothesis is now cut at its first `<sep>` (see the evidence block "the document cut"; 5 failing tests, 9
  mutants and a control).
- I-2 (`266dbea`): a literal reserved symbol in a request text became a control piece; refused with a `RequestTextError` that names the row or document and the symbol (27 failing tests, 11 mutants); it closes the item the ledger had deferred to D12.
- I-3 (`814b57d`): `torch` was dropped from the tool versions of the export and parity manifests; restored in both (3 failing tests, 4 mutants). The Task 2 report had called the removal "what the spec says"; the hard constraint wins.
- I1 (`a291106`): the stop budget (see the evidence block; 10 mutants). Decided differently from the brief: the budget is split in two, not passed as a remaining time to the batcher (that needs a `uvicorn.Server` subclass and
  would lose `uvicorn.run` and its exit status).
- I2 (`f464cc0`): `n_best` is judged against the configured beam when the request names none, with a 400 in API terms (8 mutants).
- I3 (`784361d`): unknown `RINCHEN_SERVE_*` names are refused with a "did you mean", the layer of a refused value is named (16 failing tests, 14 mutants).
- I4 (`38c490b`): the docstrings and comments of readiness and the stop made honest (they are not observable over HTTP); the in-process tests renamed.
- The minors of the export and the engine (`765c63c`, 30 mutants): M-1 the target is validated before the output file opens, also for an empty input; M-3 a broken pipe is exit 1; M-4 the parity binds the checkpoint by the weights, `config.json` and
  `vocab.json` digests; M-5 error mapping (no piece, unreadable Eole output); M-6 the converter's message is not repeated; M-8 one `MAX_SOURCE_PIECES` import and one `document_status`; M-10 `TeacherOptions` refuses `auto`; M-12 the remedy
  for a language missing from the registry; M-13 the warm-up builds every suppression list.
- The minors of the service (`4bfaa5e`, 23 mutants): `redirect_slashes` off, HEAD on the probes, a bounded unknown key, a fixed message for a `DataError`, the single `document_status`, the public `ServingEngine`, a probe at debug level,
  `platform: linux/amd64`, the Dockerfile's disclosures and the corrected skip-list count (22, not 21).

The full gate after the wave: 11768 passed, 1 skipped, 10 deselected (24 min 1 s), `ruff` and `mypy` clean; the integration modules once each and D10's gate with every number unchanged. A first optional run of the committed tree after Part A had one
failure, `tests/unit/test_train_launch_orphan.py::test_a_crashed_eole_leaves_no_rank_running_and_the_next_launch_is_accepted` (a D8 process-lifetime wait that timed out at a load average of about 12; it passes alone in 4.7 s, is D8 code untouched
by D11, and did not recur in the final gate).

Left open on purpose (the controller's decisions; each is in the runbook's "Known limits"):

- M-2: a line of `rinchen translate` is read whole with no cap (an 11.5 MB line took 4.9 s and 1.3 GB); a safe pre-encode bound needs the vocabulary's longest piece.
- M5: `rinchen serve` hashes the export twice, and a swap between the engine's hash and CTranslate2 reading `model.bin` is not caught; M6: an engine that fails to open exits with uvicorn's status 3 after a raw traceback; M7: no body read timeout and no
  cancellation of a disconnected client's work (a gateway in front); M8: the body is validated before the readiness check; no operator cap on a client's `beam_size` or `n_best`; `tests/unit/conftest.py` imports FastAPI in every unit session.
- uvicorn's own plain-text errors cannot be shaped; a blank converter path from the environment is accepted; `rinchen translate` names `DecodeOptions.n` in its own error (a test pins it); `doc_chunker._refuse_separators` still raises a plain `DataError` (unreachable).
- M-7 (`effective_compute_type` is used by tests only), M-9 (`engine_types.py` mixes public and working types), M-11 (the checkpoint's manifest is not among the export manifest's inputs), M-14 (`ModelRecord` is not hashable), the duplicated private
  helpers (`_load_processor`, `_require_no_directory`, `_hashed`).
- Docker: the image is amd64 only; the build needs the network (`uv sync`, `hatchling`, the `kiwipiepy-model` sdist); a `README.md` edit reinstalls every dependency; `cap_drop` and `no-new-privileges` are not set.

**The scoped re-review of the fix wave (`b6d57a4..4bfaa5e`) was RUNNING when these records were written and its verdict is NOT recorded here.** A follow-up edit adds it, as D9 and D10 did.

Disclosed process slips of the wave, one line each: the design agent ran `ctranslate2.get_cuda_device_count()` once without hiding the GPU (a driver query, no model, no kernel); Task 10 ran `docker compose version` (read-only, outside the allowed list) and
issued a `pkill -f` against its own crashed harness (the permission classifier denied it; nothing was killed); Task 11 dispatched a trivial subagent with the prompt "noop" against the rule that implementers dispatch none (it did nothing).

[Previous](Decision-2026-11-09-D11-Export-Quantisation-Serving-Rulings) | [Index](Decisions) | [Next](Decision-2026-11-10-D11-Re-review-Verdict-Separator-Fix-Minors-and-Limits)
