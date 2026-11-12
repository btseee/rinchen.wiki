# Contributing

This page explains how a change is made in Rinchen, in more detail than the repository's [CONTRIBUTING](https://github.com/btseee/rinchen/blob/main/.github/CONTRIBUTING.md) file: the development loop, the test-first practice, the gate, the commit and pull request conventions, and where the project's history lives. Everyone who takes part follows the [CODE_OF_CONDUCT](https://github.com/btseee/rinchen/blob/main/.github/CODE_OF_CONDUCT.md).

The community files (CONTRIBUTING, CODE_OF_CONDUCT, SECURITY, the pull request template and the issue forms) are being added by a separate change and did not exist on `main` at commit `bfe3d20`; the links to them are not verified.

## Before you start

- Set up the environment as on [Getting Started](Getting-Started): CPython 3.14.x only, `uv sync --frozen --group dev`, a green `rinchen doctor`.
- Read the [State](State) page for the current status and the [Decisions](Decisions) page for what is already settled. A recorded decision is not reopened without a new decision.
- Read the hard constraints of `CLAUDE.md` in the repository. The ones that most often matter for a change: CPython 3.14 only; every model trained from random initialisation; `position_encoding_type: SinusoidalInterleaved` in every Eole model; no rotary, relative, ALiBi, sliding-window or grouped-query attention in models meant for CTranslate2; no Inner Mongolian data and no Latin-script Mongolian; no tuning on FLORES+ devtest; tests before code; numeric thresholds are gates.

## Asking and reporting

- Questions and problems go through the issue forms of the repository (bug, feature, documentation, accessibility): [new issue](https://github.com/btseee/rinchen/issues/new/choose).
- A security problem is reported privately, as [SECURITY](https://github.com/btseee/rinchen/blob/main/.github/SECURITY.md) describes, never in a public issue.

## The development loop

1. **Frame the change.** Say what behaviour changes, the smallest scope that does it, and how you will know it works.
2. **Read first.** Read the code next to the change, its tests, its error style and the matching runbook on this Wiki. Search for an existing implementation before writing a new one.
3. **Place it.** New behaviour goes into the package that owns it (see [Architecture](Architecture)): a command module parses and prints, the feature package does the work, a schema of `rinchen.config` holds a configuration.
4. **Write the test first.** Write a test that fails for the right reason, run it and see it fail, then write the code that makes it pass. For a fix, the failing test reproduces the bug.
5. **Edit surgically.** The smallest diff that does the job; nothing unrelated; remove what your change made dead. Report a smell you notice elsewhere instead of fixing it in the same change.
6. **Verify.** Run the narrowest meaningful check first (one test module), then the gate.
7. **Review your diff** against these rules, missing tests included.

### Test-first in practice

- A numeric acceptance threshold is a gate: write it as a test before the code that meets it, and never lower it to get green. A miss is investigated; for the tiny pipeline the answer to a low `train_chrf` is more `train.steps`.
- Never weaken, skip or delete a failing test.
- A fixture is a committed file (`tests/fixtures/`); an ignored file passes locally and fails in CI. Regenerate fixtures only with their generator in `scripts/`.
- A golden is produced independently of the code under test; when it moves, check every moved value against an independent reference before regenerating it, and say why in the same commit.
- Tests are deterministic: fixed seeds, the derandomised hypothesis profile, no network (`-m "not network"`), no GPU.

See [Testing and Gates](Testing-and-Gates).

## The gate

Every change passes the gate before it is merged:

```bash
just gate
```

That is `ruff format --check .`, `ruff check .`, `mypy src` and `pytest -m "not network" -q`. Format and fix only the files you changed (`uv run ruff format PATH`, `uv run ruff check --fix PATH`); the gate runs the checks over the whole tree. The pre-commit configuration runs `ruff-format` and `ruff --fix` on commit (`.pre-commit-config.yaml`). The full test run is long because the integration gates train real models; during development run the module you changed and `--ignore=tests/integration`, then the full gate once.

If the change touches the pipeline, also run `just tiny` and check that `verdict: pass` is printed.

## Commits

- One logical change per commit, with its tests.
- The subject says what the commit does in plain words. The history uses a milestone prefix for milestone work, for example `D15: fix the Markdown showing a failing value as meeting its bound` or `D15: the tiny gate`, and `fix: ...` for a fix outside a milestone.
- Never rewrite published history (no amend, rebase or force push of a shared branch).
- A change of `uv.lock` or `pyproject.toml` follows the upgrade procedure on [Maintenance](Maintenance) and is recorded as a decision.

## Pull requests

- Open the pull request against `main` and fill in the repository's pull request template: say what the change does, what kind of change it is, and what was verified (the commands you ran and their results, `just gate` included).
- Whatever the template's exact wording (it is not verified here, see above), a pull request shows a test written first, no numeric threshold lowered, fixtures committed as files, and the documentation on this Wiki updated where the change affects it.
- CI runs the `gate` and `tiny` jobs on every pull request ([CI and Workflows](CI-and-Workflows)).

## Where the history lives

| What | Where |
| --- | --- |
| the current state and the milestone history | [State](State) |
| every recorded decision | [Decisions](Decisions) |
| how to operate each stage | the runbooks, [Runbook 00: environment](Runbook-00-Environment) to [Runbook 15: tiny pipeline](Runbook-15-Tiny-Pipeline) |
| the designs and the plans of each milestone | the `Spec-...` and `Plan-...` pages, for example [Spec D15: tiny pipeline](Spec-D15-Tiny-Pipeline) and [Plan D15: tiny pipeline](Plan-D15-Tiny-Pipeline) |
| upstream facts checked against the installed packages | [Verification Log](Verification-Log) |
| the resolved package versions | [Stack](Stack) and the manifests under `manifests/` in the repository |

When your change settles a lasting question, add a decision; when it changes how a stage is operated, update the guide page and say so in the pull request.

---

Last verified against repository commit `bfe3d20`.
