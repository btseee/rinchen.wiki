> Moved from `DECISIONS.md` (repository snapshot `bfe3d20`); this page is a record and is not rewritten.

[Back to the Decisions index](Decisions)

# 2026-10-30: `expected_sha` narrowed to single-file registry kinds

D1's final whole-branch review found that `expected_sha` was accepted by
the `SourceEntry` schema for every registry kind but silently never
checked for `opus`/`hf`/`commoncrawl` in `registry.fetch_source` —
a config author could set it on those kinds and it would do nothing.

[DESIGN: `expected_sha` verification now applies to `http`, `local`, and
`opus` (each produces exactly one output file, so a single sha256 is
meaningful). `HfSourceEntry` and `CommonCrawlSourceEntry` reject
`expected_sha` at pydantic validation time with a `ConfigError`, since
`hf.fetch` writes multiple Parquet shards and `commoncrawl.fetch_records`
writes multiple WARC records — there is no single file for one sha256 to
describe. A future milestone that needs integrity-checking for
multi-file fetches should design a per-shard/per-record manifest rather
than overload this single-hash field.]

[Previous](Decision-2026-10-30-D1-Candidate-Parallel-Corpus-QA-6-of-7-Rejected) | [Index](Decisions) | [Next](Decision-2026-11-02-D2-Human-Annotation-Design-Decisions)
