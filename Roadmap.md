# Roadmap

The master plan ([the master plan D0 to D15](Research-Master-Plan-D0-D15)) has sixteen milestones. Each has tests written first, numeric thresholds, a runbook and a STOP gate that must pass before the next milestone starts. This page lists them with their status as [State](State) records it, then the gates that are still open and the work ordered next.

All sixteen milestones are built. On 2026-11-12 the branches of D6 to D15 were fast-forwarded into `main` and pushed. Every milestone after D2 met its STOP gate on toy data, on the CPU, without a GPU and without real data; the gates that need those stay open.

## The milestones

| Milestone | STOP gate (master plan) | Status |
| --- | --- | --- |
| D0 Environment, skeleton, doctor | `just gate` green locally and in CI; doctor CPU checks pass | met, including CI (2026-11-02) |
| D1 Data acquisition | all D1 tests green; `rinchen data fetch --profile tiny --all` works offline with `local://` fixtures | met; the real registry is empty on purpose |
| D2 Human test-set tooling | the app serves locally; a 20-item fixture is annotated by a scripted client and exported | met, including CI (2026-11-02) |
| D3 Normalization and SentencePiece | the 200-line golden normalisation file passes; the tiny SentencePiece model is built and checked | met on `tiny_1k`; `student_64k` and `teacher_128k` never trained |
| D4 Filtering and mining | a tiny filter run is green | met; every threshold is an unvalidated prior |
| D5 Script converter | the tiny converter is exported and served through the engine with `script="Mong"` | met on the tiny fixture; a scaffold, not a quality converter |
| D6 Synthetic data | a tiny synth run with a fake server | met on planted data; no real generator ever ran |
| D7 Multilingual ablations | a tiny ablation of 2 configs trains and evaluates | met; the toy saturates and ranks nothing |
| D8 Teacher training | a tiny teacher checkpoint is saved and averaged | met on the CPU; everything GPU-side unmeasured |
| D9 Document level | a tiny document model decodes `<sep>`-aligned output | met (0.982, 0.978, 0.941 for windows of 2, 3, 4) |
| D10 Distillation and students | a tiny student is exported | met; three seeds span 1.9 chrF |
| D11 Export, quantization, serving | `docker compose up` serves a tiny model | met in parts: the compose command ran natively; no image was built or run |
| D12 Robustness | the robustness block is populated in a tiny report | met on the toy; an instrument, not a mechanism |
| D13 Final evaluation and release tooling | tiny `report.md` and model card generated; a dry-run hub upload | met on the toy; no network, no Hub |
| D14 Maintenance loop | the nightly workflow is green on tiny | met only natively through a uv shim; the nightly workflow never ran on GitHub |
| D15 Tiny end-to-end pipeline | CI runs `just tiny` green on 3.14 | met natively; the `tiny` job then passed on the GitHub runner on 2026-11-12 (see [CI and Workflows](CI-and-Workflows)) |

The details of each are in the runbooks ([Runbook 00: environment](Runbook-00-Environment) to [Runbook 15: tiny pipeline](Runbook-15-Tiny-Pipeline)).

## The definition of done

The master plan ends with a definition of done. `just accept` is still a stub that prints a message; the items are checked by hand ([State](State)):

| Item | State |
| --- | --- |
| every module of the layout exists, typed and tested; the suite is green | met locally |
| coverage of `src/rinchen` at least 85 % | unmeasured: no coverage figure was ever recorded |
| ruff and mypy green; `ty check` runs | the gate is green; `ty` was never run |
| CI green on GitHub Actions with 3.14 | the `tiny` job passed on 2026-11-12; the `gate` job's first run failed at collection and was fixed in `bfe3d20` (a green rerun is not verified here) |
| `just tiny` at most 20 minutes on a 4-core CPU | 113.1 s on a 20-core machine; 191.646 s of wall time on the GitHub runner; a 4-core machine unmeasured |
| a runbook per operator stage | met |
| scale-up is configuration only | met as stated; a full run unmeasured |
| `rinchen doctor` passes in CI, GPU checks documented | the doctor step is part of the `gate` job |

## The open gates

None of these can be closed without real data, a GPU, a runner or a reader:

- **GPU.** Every GPU path is unmeasured: Eole on a GPU, bf16, multi-GPU training, the float16 and int8_float16 exports, the speed and memory of a real model. The GPU of the development machine was not authorised.
- **Real data.** No real corpus exists; the real source registry is empty. Every threshold of the filter, every prior of the full configurations and the real training schedules are unmeasured.
- **Real scorers and generators.** GlotLID, LaBSE, the QE scorers, the neural metrics (COMET-22, MetricX-24) and a real generator behind the synthetic stage were never downloaded or run; the stand-ins rank nothing.
- **Readers.** The checks that need a reader of the traditional script (the control-character audit, the render check, the review of the converter's lexicon) are open.
- **`just accept`.** It is a stub until the definition of done is met.
- **Determinism across machines.** The reports are byte-equal across directories, hash seeds, locales and time zones on one machine; another machine is unmeasured.
- **The real package index.** The lines `uv lock --upgrade --dry-run` prints for a real change were never recorded.
- **GitHub Actions.** The nightly and release workflows have never run on GitHub, and the minutes budget is unchecked.

## What comes next

The owner has ordered three pieces of work after D15. First, every document of the repository moves to this Wiki, `STATE.md` and `DECISIONS.md` included, while the README, `CLAUDE.md` and the community files stay in the repository. Second, every package is upgraded, the exact-pinned machine-learning stack included, with every moved digest, golden and measured number recorded as a re-measurement and no floor lowered. Third, the code is audited and then cleaned up in behaviour-preserving batches, with the full gate between batches.

---

Last verified against repository commit `bfe3d20`.

Numbers are toy numbers: see [Verification Log](Verification-Log).
