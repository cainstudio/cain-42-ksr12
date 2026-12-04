# KSR-12 — compositional operators (mined from successful paths)

**Status:** AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED

**Verdict:** **NOT_SUPPORTED**, with a real partial. Powered at **MDE 0.035 (INT) / 0.041 (BOOL)**.

## Experiment
From 40 development tasks per salt (4 salts), 16 reusable subprograms were mined from **successful solution paths**, then tested on **200 held-out tasks per salt** (n = 800/domain).

| domain | baseline | mined | random | human | 2x compute |
|---|---|---|---|---|---|
| INT | 0.399 | **0.540** | 0.421 | 0.481 | 0.399 |
| BOOL | 0.379 | **0.529** | 0.514 | 0.499 | 0.379 |

- vs baseline: **+0.141 / +0.150**
- vs 2x compute: **+0.141 / +0.150** (identical to baseline)
- vs random operators: **+0.119 INT / +0.015 BOOL**
- vs human library: **+0.059 INT / +0.030 BOOL**

H1 (baseline) and H4 (compute) pass in both domains. H2 (random) and H3 (human) pass only on INT, so the both-domain rule makes the verdict **NOT_SUPPORTED**.

## Next bottleneck
1. Transfer INT-mined operators into BOOL without retuning.
2. Mine a second generation from the first generation's improved solutions.
3. Explain the unusually strong BOOL random control before claiming discovery there.

AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED.
