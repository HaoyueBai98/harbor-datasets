# StressWeb parity experiments

[Adapter PR](https://github.com/harbor-index/adapters/pull/30) · [Reproduction code](https://github.com/HaoyueBai98/adapters/tree/38b9b5bf13275b7297e39aed11e360fa518d1019/src/stressweb/scripts/parity)

| Metric | Original (mean ± sample SEM) | Harbor (mean ± sample SEM) |
|---|---:|---:|
| overall_success | 0.611111 ± 0.073493 | 0.777778 ± 0.100154 |
| checkpoint_pass_rate | 0.854167 ± 0.024056 | 0.909722 ± 0.038665 |

Each side has three formal runs. Scores are fractions. The per-task measurement files in `original_parity/` and `harbor_parity/` include the separate sanity phase. The oracle directory contains verification evidence and a terminal capture.

These runs compare the original Note site and its Harbor adaptation for document creation and folder creation. Both workflows cover the six published website variants. A task succeeds only if all four checkpoints pass. `parity.json` records each checkpoint, grouped by variant. The six-case paired sanity check and the supplementary Codex CLI run are excluded from the formal means. The two browsers use the same local Note icon assets. The paired policy collects DOM observations but only sends images, task instructions, page metadata and action history to the model. The protocol uses the provider alias `deepseek-v4.1-flash` for both sides.
