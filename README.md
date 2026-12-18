# halden-01a27ed8

Built by the factory harness (harness commit 81c8139) from the logged discovery conversation of run `01a27ed8-f4c2-753f-b3d9-7fac4b73a445`.

- `mold.yaml` / `mold.json`: every decision with value, source (quoted line) and reason; DEFAULTs marked.
- `policy/<version>.json`: the engine's parameters for each version, generated from the mold.
- `engine/`: the deterministic decision engine (money in integer cents; no model decides an amount).
- `tests/`: generated from the mold; run `python -m pytest -q tests`.

Versions: 1.0.0, 1.1.0. Issues: `.factory/issues.json` (published to GitHub issues with the same numbers).
