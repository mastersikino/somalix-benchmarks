# Somalix™ Reproducible Code Benchmark Scorecard

- **Run ID**: `bmk-60ca952e`
- **Timestamp**: `2026-12-05T10:32:13.235Z`
- **Runtime**: Node `v22.23.5` | Python `unavailable` | esbuild `0.25.12`
- **Generator Backend**: `offline-ast`
- **Reproducibility SHA-256**: `ed173fa0262c2ebc1bffe36e6b7e37476af29a91192771104ec1f911c29843cc`

## Methodology Disclosure (Important for Leaderboard Integrity)

- **One-Shot (`pass@1`)**: Raw single-attempt output with no compiler or test feedback.
- **Somalix™ Closed-Loop**: Iterative AST + sandbox compiler/stderr repair loop (`maxRetries <= 2`).
- Leaderboards comparing pure `pass@1` (e.g., EvalPlus base) evaluate single-shot mode; agentic/scaffold leaderboards (e.g., SWE-bench Agentic) evaluate closed-loop repair.

## Built-In Verification Suites (One-Shot `pass@1` vs Somalix™ Closed-Loop)

| Suite | Tasks | One-Shot `pass@1` | Somalix™ Closed-Loop | Gain | Avg Latency |
|---|---:|---:|---:|---:|---:|
| `humaneval-plus` | 5 | 0% (0/5) | **0%** (0/5) | +0% | 15.8 ms |
| `livecodebench` | 5 | 0% (0/5) | **0%** (0/5) | +0% | 18.6 ms |
| `swe-bench-verified` | 5 | 20% (1/5) | **100%** (5/5) | +80% | 226.5 ms |

**Overall Score**: `6.7%` one-shot → **`33.3%`** closed-loop (+26.6% gain) in 1310.2 ms.
