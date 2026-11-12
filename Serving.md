# Serving

This page covers the three ways to translate with an export of ours: the HTTP service (`rinchen serve`), the Python class `rinchen.Translator` and the command `rinchen translate`. All three sit on one engine (`src/rinchen/infer/engine.py`), which opens an export only after its manifest vouches for every file. It also describes the container files, which were never built or run.

An export is a directory that `rinchen export convert` wrote (see [Training Pipeline](Training-Pipeline)). The only exports that ever existed are toy models of the tests; no real model has been served, and no GPU was used: `--device cuda` was never run.

## The engine in one paragraph

The engine loads the CTranslate2 model once and translates batches of rows (`text`, `src`, `tgt`, `script`). The target is given with a direction tag; `src` is a hint, since the model is told only the target. Each answer carries a status: `ok`, `empty` (no letter or digit: not sent), `too_long` (more pieces than `max_source_pieces`: not sent), `truncated` (cut before the end token) or `no_output` (every hypothesis dropped). The script mask keeps output in the target's script: `retry` decodes again with the other scripts suppressed when an output is not in the target's script, `always` suppresses them from the start, `off` never does. A script converter (D5) can be attached so that a model with no `mn_Mong` target answers a traditional-script request by translating into Cyrillic and converting (`src/rinchen/infer/engine_types.py`, `src/rinchen/cli/translate.py`).

## rinchen serve

```bash
uv run --frozen --no-sync rinchen serve --model EXPORT_DIR --config configs/serve/tiny.yaml
```

The command (`src/rinchen/cli/serve.py`) builds the settings and verifies the export before it binds a port, so a refused model or setting is an exit code (2) and nothing listens. uvicorn then runs the start of the app before it binds: the engine is opened, hashed again, loaded and warmed up with one translation, and only then does the port open. A model that fails to load ends the server with a non-zero status.

### Settings

Four layers, the last one wins (`src/rinchen/config/serve.py`): the defaults of `ServeConfig`, the YAML file of `--config`, the `RINCHEN_SERVE_<FIELD>` environment variables and the flags. The model is not a setting: it is `--model` or `RINCHEN_MODEL`. An unknown key in the file or an unknown name under the `RINCHEN_SERVE_` prefix is refused.

| Field | Default | Meaning |
| --- | --- | --- |
| `host` | `127.0.0.1` | address to listen on; the service has no authentication, so keep the loopback or put a gateway in front |
| `port` | `8000` | 1 to 65535 |
| `device` | `cpu` | `cpu` or `cuda`; `auto` is refused |
| `compute_type` | `default` | what the export stores; `auto` is refused (it quantises float32 to int8 on a CPU) |
| `inter_threads` | 2 | batches decoded at once |
| `intra_threads` | 1 | threads of one batch |
| `beam_size` | 4 | beam of a request that names none (1 to 8) |
| `max_decoding_length` | 256 | longest output, in pieces |
| `max_source_pieces` | 256 | longest input, in pieces (at most 1,023) |
| `script_mask` | `retry` | `retry`, `always` or `off` |
| `max_texts` | 64 | texts of one request (at most 64) |
| `max_text_chars` | 5,000 | characters of one text (at most 100,000) |
| `max_body_bytes` | 1,048,576 | bytes of one request body |
| `max_batch_sentences` | 32 | sentences of one engine call |
| `max_wait_ms` | 5.0 | how long a sentence waits for a fuller batch |
| `max_queue_sentences` | 1,024 | sentences that may wait (at least `max_texts`); more is a 503 |
| `request_timeout_seconds` | 30.0 | more is a 504 |
| `shutdown_timeout_seconds` | 20.0 | the whole stop budget, at least 1 |
| `log_level` | `info` | `critical`, `error`, `warning`, `info` or `debug` |
| `script_converter` | none | `ct2_dir` and `spm_model` of a D5 converter |

`configs/serve/tiny.yaml` is the toy model's file (it sets `max_texts: 16`, `max_queue_sentences: 512`, `max_text_chars: 2000`, `max_body_bytes: 262144`, `max_decoding_length: 128`); `server.yaml` (a GPU server) and `edge.yaml` (a small CPU box) are unmeasured priors.

### The stop

On SIGTERM uvicorn closes the listener and waits for the requests in flight for half of `shutdown_timeout_seconds` (rounded up), then the app turns readiness off and drains the micro-batcher with the rest of the budget; the process exits with the status of the signal (143 in a shell), not 0. The engine is closed last, and only when no batch is still running in it.

## The HTTP API

Four routes (`src/rinchen/serve/app.py`); there is no OpenAPI document, no interactive documentation and no redirect of a trailing slash.

| Route | Methods | Answer |
| --- | --- | --- |
| `/v1/translate` | POST | translations of the texts of one request |
| `/healthz` | GET, HEAD | 200 `{"status": "ok"}` while the process runs |
| `/readyz` | GET, HEAD | 200 with `status: ready`, `model`, `quantization`, `device`, `compute_type` once the engine is loaded and warmed up; 503 before and from the first moment of the stop |
| `/metrics` | GET, HEAD | Prometheus text |

With uvicorn, "not ready" and "draining" are both a refused connection on the wire, because uvicorn runs the start of the app before it binds and closes the listener before the stop. The 503 answers of `/readyz` and `/v1/translate` are visible only to an app driven in process (the tests, the serve stage of the tiny pipeline) or behind a server that binds first.

### The request

`POST /v1/translate` with `Content-Type: application/json` (`TranslateRequest` in `src/rinchen/serve/schemas.py`). The schema is strict: a quoted number or a boolean in the wrong place is refused, and so is an unknown field.

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `texts` | list of strings | required | 1 to `max_texts` texts of at most `max_text_chars` characters; an empty text is allowed and answered with the status `empty` |
| `tgt` | string | required | registry code of the language to write, such as `khk_Cyrl` |
| `src` | string | `auto` | registry code of the source, or `auto` (the script hint: `mn_Mong` or `und`) |
| `script` | `Cyrl`, `Mong` or null | null | the script of a Mongolian target |
| `beam_size` | integer 1 to 8 | the service's `beam_size` | the beam of this request |
| `n_best` | integer of at least 1 | 1 | hypotheses to return, at most the beam |
| `doc_mode` | boolean | false | translate the texts as documents |

Example (the shape is from the code; no server was started for this page):

```bash
curl -s -X POST http://127.0.0.1:8000/v1/translate -H "Content-Type: application/json" -d '{"texts": ["the cat sat on the mat"], "src": "eng_Latn", "tgt": "khk_Cyrl"}'
```

### The response

`TranslateResponse`, one entry per text, in order:

| Field | Meaning |
| --- | --- |
| `translations` | the translations |
| `detected_src` | the source language given, or what `auto` found |
| `model` | the export's name |
| `latency_ms` | milliseconds the request took |
| `statuses` | the engine's status of each text; a status other than `ok` is still a 200 |
| `script_purity` | share of the letters in the target's scripts, or null where there is no text |
| `alternatives` | the other hypotheses; present only when `n_best` is above 1 |

### Errors

Every error has one shape, `{"error": {"code": "...", "message": "..."}}`. A message names a field or a limit and never quotes what the client sent (an unknown key is named up to 40 characters).

| Status | Code | When |
| --- | --- | --- |
| 400 | `bad_request` | the engine refused a text or the options (for example `n_best` above the service's beam) |
| 404 | `not_found` | an unknown path |
| 405 | `method_not_allowed` | a wrong method |
| 413 | `payload_too_large` | a body over `max_body_bytes` (by `Content-Length`, or counted for a chunked body) |
| 422 | `validation_error` | a body that fails the schema, or a content type other than `application/json` |
| 500 | `internal` | anything else; the log gets the type of the exception only |
| 503 | `not_ready`, `draining`, `overloaded` | before the start finished, after the stop began, or a full queue; with `Retry-After: 1` on a translate request |
| 504 | `timeout` | the request took longer than `request_timeout_seconds` |

### Metrics

`/metrics` exposes one registry per app (`src/rinchen/serve/metrics.py`):

| Metric | Type | Labels |
| --- | --- | --- |
| `rinchen_requests_total` | counter | `route`, `status` |
| `rinchen_request_duration_seconds` | histogram | `route` |
| `rinchen_translated_sentences_total` | counter | `status` |
| `rinchen_batch_size` | histogram | none |
| `rinchen_queue_depth` | gauge | none |
| `rinchen_inflight_batches` | gauge | none |
| `rinchen_script_retries_total` | counter | none |
| `rinchen_engine_events_total` | counter | `event` |
| `rinchen_ready` | gauge | none |
| `rinchen_draining` | gauge | none |
| `rinchen_model_info` | gauge (always 1) | `name`, `quantization`, `device`, `compute_type` |

Recorded on the toy model ([Runbook 11: serving](Runbook-11-Serving)): 64 concurrent requests all answered 200 with a p95 far below 2 s, counted on `/metrics`, and the service drained on SIGTERM with exit 143. These figures describe a toy on one machine.

## The Python API

```python
import rinchen

with rinchen.Translator("EXPORT_DIR", device="cpu") as translator:
    result = translator.translate("the cat sat on the mat", tgt="khk_Cyrl")
    print(result.text, result.status)
```

`rinchen.Translator(directory, *, device="cpu", compute_type="default", inter_threads=1, intra_threads=1, script_converter=None)` opens one export (`src/rinchen/infer/translator.py`). Construction raises `ConfigError` for a refused device, compute type or export and `DataError` for an unreadable file.

- `translate(texts, *, tgt, src=None, script=None, beam_size=4, n=1, max_decoding_length=256, max_source_pieces=256, script_mask="retry")` returns a `Translation` for a string and a list of them for a sequence. A `Translation` has `text`, `status`, `alternatives`, `src`, `tgt`, `script_purity`, `retried` and `zero_shot` (whether the pair is one the model was not trained for).
- `translate_document(document, *, tgt, src, ...)` translates documents; `src` is required because a document is cut into sentences by the rules of its language.
- `info` describes the model; `counters()` returns the engine's counters; `close()` unloads it, and the class is a context manager. It is thread-safe as the engine is.

`import rinchen` is cheap: the engine, CTranslate2 and SentencePiece load only when a `Translator` is made.

## rinchen translate

```bash
uv run --frozen --no-sync rinchen translate --model EXPORT_DIR --tgt khk_Cyrl --src eng_Latn --input INPUT.txt --output OUTPUT.txt
```

The model is opened (and verified) before any input is read. The input is UTF-8 text split at LF; there is exactly one output line per input line, in order, whatever the statuses (a line that is not translated gives an empty line). `--format jsonl` writes one object per line with `text`, `status`, `alternatives`, `src`, `tgt` and `script_purity`, and is the only format that writes `--n-best` hypotheses. `--doc` reads documents, blocks of lines separated by blank lines, and needs `--src` and a document-level model. The summary on standard error reads `translated N lines: ok A, empty B, too_long C, truncated D, no_output E`. With `--strict` the exit code is 4 when a line is not `ok`, after all the output is written. The other exit codes are on [CLI Reference](CLI-Reference).

## The container files

`docker/Dockerfile.cpu` and `docker/compose.serve.yaml` describe a CPU image of `rinchen serve` over an export mounted read-only. Nobody built the image or ran the compose file: everything about the image itself (its size, its start time, the stop behaviour of PID 1, the health check inside a container) is unmeasured. What the tests check by reading the files (`tests/unit/test_docker_files.py`, `tests/unit/test_compose_file.py`):

- The base image is `python:3.14-slim`, uv comes from a pinned uv image, and `uv sync --frozen --no-dev` skips the torch and CUDA packages of the lock, which serving does not import.
- The vendored wheels are copied before the sync; the user is not root; the GPU is hidden (`CUDA_VISIBLE_DEVICES: ""`); the image is `linux/amd64` only (the vendored pyonmttok wheel is x86_64).
- The compose file publishes the host's loopback only (`127.0.0.1:8000:8000`), mounts the model read-only from `RINCHEN_MODEL_DIR` (default `models/tiny`), keeps the root file system read-only, has no restart policy, a health check on `/readyz` and a stop grace period of 30 s, longer than the 20 s shutdown budget of `configs/serve/tiny.yaml`.

The `justfile` has two recipes for them, `serve-tiny` (build and start) and `docker-check` (`docker compose config -q`, read only); CI runs neither.

---

Last verified against repository commit `bfe3d20`.

Numbers are toy numbers: see [Verification Log](Verification-Log).
