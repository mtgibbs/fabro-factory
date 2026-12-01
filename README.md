# fabro-factory

A software factory on [Fabro](https://fabro.sh): give it a problem, and it writes a spec, builds the
change, has independent judge panels and deterministic gates check both, and opens a pull request for
a person to review. Nothing merges without a human.

Requests come from research agents (through n8n) or from a person, enter through the **intake**
service, and run in Fabro in `gate_mode=auto`: no human gate mid-run, one review at the end.

Moved here from `mtgibbs/pi-cluster` on 2026-11-30 with its history
([ADR-010](docs/adr/010-factory-extraction.md)); pi-cluster keeps only the deployment.

## Layout

| Path | What |
|---|---|
| `factory/README.md` | **Start here**: the run, its rules, risk classes, earning out, judge panels, external contracts |
| `factory/mcp/` | the workflow for a Node/TypeScript MCP repo: `workflow.fabro`, `workflow.toml`, `prompts/` |
| `factory/targets/` | the repos the factory may act on, one TOML each |
| `factory/models.toml` | model profiles: who writes, builds and judges |
| `factory/steps.py`, `submit.py`, `classify.sh` | deterministic stages, submission, risk classifier |
| `factory/intake/` | the intake service (admission control, Fabro submission, result callbacks) |
| `factory/contract/` | the published contract other repos pin (`gen.py --check`) |
| `factory/test/`, `factory/evals/` | tests and judge evals |
| `docs/design/factory-intake.md` | the intake's design |

## Rules that travel with it

- **The factory is never its own target.** A run that could edit this repo could edit what judges it;
  `submit.py` refuses `mtgibbs/fabro-factory` (tested).
- **A model can only raise a gate, never lower one**, and judges never see or edit what judges them.
- Every change here goes through a pull request; `main` requires the `factory` check.

## Where it runs

Deployed by [`mtgibbs/pi-cluster`](https://github.com/mtgibbs/pi-cluster): Fabro in
`clusters/pi-k3s/fabro/`, the intake in `clusters/pi-k3s/fabro/intake/` (image
`ghcr.io/mtgibbs/fabro-factory/intake`, rolled by Flux image automation when `factory/intake/VERSION`
changes), and the n8n workflows that feed it. pi-cluster reads this repo only through a pinned copy of
`factory/contract/`.

## Tests

```bash
python3 factory/contract/gen.py --check
python3 factory/test/panel.test.py
python3 factory/test/intake.test.py
bash factory/test/classify.test.sh
```

CI runs all four on every pull request (`.github/workflows/factory.yml`).
