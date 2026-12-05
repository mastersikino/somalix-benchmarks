# Somalix™ Reproducible Code Benchmark Scorecard

- **Run ID**: `bmk-59a2f343`
- **Timestamp**: `2026-12-05T13:50:30.706Z`
- **Runtime**: Node `v22.23.5` | Python `Python 3.11.2` | esbuild `0.25.12`
- **Generator Backend**: `offline-ast`
- **Reproducibility SHA-256**: `b194bf57406a3f487830554528c50052e27f923790985c7370b72ceb82a2e254`

## Methodology Disclosure (Important for Leaderboard Integrity)

- **One-Shot (`pass@1`)**: Raw single-attempt output with no compiler or test feedback.
- **Somalix™ Closed-Loop**: Iterative AST + sandbox compiler/stderr repair loop (`maxRetries <= 2`).
- Leaderboards comparing pure `pass@1` (e.g., EvalPlus base) evaluate single-shot mode; agentic/scaffold leaderboards (e.g., SWE-bench Agentic) evaluate closed-loop repair.

## Built-In Verification Suites (One-Shot `pass@1` vs Somalix™ Closed-Loop)

| Suite | Tasks | One-Shot `pass@1` | Somalix™ Closed-Loop | Gain | Avg Latency |
|---|---:|---:|---:|---:|---:|
| `humaneval-plus` | 5 | 20% (1/5) | **100%** (5/5) | +80% | 154.2 ms |
| `livecodebench` | 5 | 20% (1/5) | **100%** (5/5) | +80% | 492.6 ms |
| `swe-bench-verified` | 5 | 20% (1/5) | **100%** (5/5) | +80% | 468.6 ms |

**Overall Score**: `20%` one-shot → **`100%`** closed-loop (+80% gain) in 5583 ms.
