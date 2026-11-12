# Home

Rinchen is an open-source machine translation project with Mongolian (Khalkha, Cyrillic script) as its central language. Every model is trained from random initialisation with Eole, exported to CTranslate2 for fast CPU inference, and served through a command line, a Python API and an HTTP service. The language registry holds ten languages: Khalkha Mongolian in Cyrillic (`khk_Cyrl`), Mongolian in the traditional script (`mn_Mong`), English, Russian, Chinese, Korean, Japanese, German, Kazakh and Turkish (`configs/languages.yaml`).

## Status

Rinchen is pre-release: no real model, no real corpus and no released artifact exist yet. The machinery of every milestone (D0 to D15) is built and was measured on toy data only: templated fixture sentences that a tiny model memorises, so every number on this Wiki is a toy number and ranks nothing. No GPU was used anywhere in the project: every measurement ran on the CPU.

## Where to start

| If you want to | Read |
| --- | --- |
| install the project and run the checks | [Getting Started](Getting-Started) |
| understand how the code is organised | [Architecture](Architecture) |
| look up a command and its options | [CLI Reference](CLI-Reference) |
| change a configuration file | [Configuration](Configuration) |
| know which data the project may use | [Data Policy](Data-Policy) |
| follow a model from data to export | [Training Pipeline](Training-Pipeline) |
| measure a model and stage a release | [Evaluation and Release](Evaluation-and-Release) |
| translate with an export or run the HTTP service | [Serving](Serving) |
| run the tests and the gates | [Testing and Gates](Testing-and-Gates) |
| read the GitHub workflows | [CI and Workflows](CI-and-Workflows) |
| check the package stack and upgrade it | [Maintenance](Maintenance) |
| fix a failing command | [Troubleshooting](Troubleshooting) |
| look up a term | [Glossary](Glossary) |
| see what is done and what is open | [Roadmap](Roadmap) |
| contribute a change | [Contributing](Contributing) |

## The guide pages

These pages are written from the code and the configuration of the repository:

- [Getting Started](Getting-Started): requirements, installation, the doctor, the tiny pipeline and the gate.
- [Architecture](Architecture): the package map, the data flow and the design rules.
- [CLI Reference](CLI-Reference): every `rinchen` command with its real help text.
- [Configuration](Configuration): every file under `configs/`, the closed schemas and the environment variables.
- [Data Policy](Data-Policy): the data rules, the acquisition tools and the human test sets.
- [Training Pipeline](Training-Pipeline): milestones D3 to D11 as pipeline stages.
- [Evaluation and Release](Evaluation-and-Release): metrics, suites, robustness, the report, the model card and the release tools.
- [Serving](Serving): `rinchen serve`, the HTTP API, `rinchen.Translator` and `rinchen translate`.
- [Testing and Gates](Testing-and-Gates): the test layout, the markers, fixtures and goldens, and the gate.
- [CI and Workflows](CI-and-Workflows): `ci.yml`, `nightly.yml` and `release.yml`.
- [Maintenance](Maintenance): `rinchen maintain check`, the drift table, upgrades and rollback.
- [Troubleshooting](Troubleshooting): failures, their causes and their remedies.
- [Glossary](Glossary): the terms used in the code and the documents.
- [Roadmap](Roadmap): the milestones, their STOP gates and the open gates.
- [Contributing](Contributing): the development loop and the conventions.

## The history pages

These pages are faithful copies of the documents that used to live in the repository. They are records and are not rewritten:

- Runbooks, one per milestone: [Runbook 00: environment](Runbook-00-Environment), [Runbook 01: acquisition](Runbook-01-Acquisition), [Runbook 02: human test sets](Runbook-02-Human-Testsets), [Runbook 03: tokenizer](Runbook-03-Tokenizer), [Runbook 04: filtering and mining](Runbook-04-Filtering-Mining), [Runbook 05: script converter](Runbook-05-Script-Converter), [Runbook 06: synthetic data](Runbook-06-Synthetic), [Runbook 07: ablations](Runbook-07-Ablations), [Runbook 08: teacher](Runbook-08-Teacher), [Runbook 09: document level](Runbook-09-Document-Level), [Runbook 10: distillation](Runbook-10-Distillation), [Runbook 11: serving](Runbook-11-Serving), [Runbook 12: robustness](Runbook-12-Robustness), [Runbook 13: release](Runbook-13-Release), [Runbook 14: maintenance](Runbook-14-Maintenance), [Runbook 15: tiny pipeline](Runbook-15-Tiny-Pipeline).
- Specs and plans: one `Spec-...` and one `Plan-...` page per design and plan document, for example [Spec D15: tiny pipeline](Spec-D15-Tiny-Pipeline) and [Plan D15: tiny pipeline](Plan-D15-Tiny-Pipeline). The sidebar lists all of them.
- Research: [the master plan D0 to D15](Research-Master-Plan-D0-D15), [the Python 3.14 stack and prompt](Research-Python-314-Stack-and-Prompt) (superseded, kept as evidence) and [Mongolian controls and SentencePiece tags](Research-Mongolian-Controls-and-SPM-Tags).
- [Stack](Stack): the resolved package versions as a hand snapshot.
- [Verification Log](Verification-Log): the upstream facts checked against the installed packages.
- [State](State): the project state, milestone by milestone.
- [Decisions](Decisions): every recorded decision, one page each.

## In the repository

- [The repository](https://github.com/btseee/rinchen)
- [README](https://github.com/btseee/rinchen/blob/main/README.md)
- [CONTRIBUTING](https://github.com/btseee/rinchen/blob/main/.github/CONTRIBUTING.md)
- [SECURITY](https://github.com/btseee/rinchen/blob/main/.github/SECURITY.md)
- [ACCESSIBILITY](https://github.com/btseee/rinchen/blob/main/ACCESSIBILITY.md)
- [CODE_OF_CONDUCT](https://github.com/btseee/rinchen/blob/main/.github/CODE_OF_CONDUCT.md)

The community files are being added by a separate change and did not exist on `main` at commit `bfe3d20`, so these four links are not verified.

---

Last verified against repository commit `bfe3d20`.
