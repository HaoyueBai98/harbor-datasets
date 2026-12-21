# StableToolBench parity experiments

[Adapter PR](https://github.com/harbor-index/adapters/pull/31) · [Reproduction code](https://github.com/HaoyueBai98/adapters/tree/e6eda565b3c05663a1de6be4df8e02ae15af72ea/src/stabletoolbench)

| Metric | Original (mean ± sample SEM) | Harbor (mean ± sample SEM) |
|---|---:|---:|
| SoPR | 0.844444 ± 0.044444 | 0.933333 ± 0.038490 |

Each side has three formal runs. Scores are fractions. The per-task measurement files in `original_parity/` and `harbor_parity/` include the separate sanity phase. The oracle directory contains verification evidence and a terminal capture.

The original comparison used 608, 1073, 23982, 66018 and 79620. Its full scores are in `parity-original-plan.json`. The catalog lookup for 66018 did not supply the requested movie listings. Both sides and the revised reference scored zero on that request. The release comparison retains four tasks and adds separately paired runs for 88193, aligned by phase and run number. The six files in `results_collection/` use this revised scope. Each query contributes the average of three StableToolEval votes, with Solved worth 1, Unsure 0.5 and Unsolved 0.

Both sides used the same Claude Judge in place of GPT-4.1. The project endpoint exposed the agent as `deepseek-v4.1-flash`. A compatibility check returned `deepseek-v4-1-flash-261214`. The recorded request alias is used here. The supplementary Codex CLI scores and the task-facing transcript for 1073 are separate. `oracle/oracle-release.json` covers the release, while the two other oracle files preserve earlier measurements on the initial IDs.
