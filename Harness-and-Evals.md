# Harness Engineering & Evals

Cognitive Memory follows **Continuous Harness Engineering** (`Agent = Model + Harness`): retrieval and consolidation changes are never merged on intuition.

## Single Verification Command
```bash
pnpm verify
```
Runs:
1. `biome ci .` (lint & formatting)
2. `tsc -b` + `pnpm build` (strict TypeScript build)
3. `vitest run` (all unit/integration tests + offline `evals` regression gate)
4. `ui` TypeScript build & Vitest suite

## Retrieval Evaluation Suite (`evals/`)
```bash
pnpm eval:ci                       # deterministic offline run (no Ollama required)
pnpm eval                          # live run against local Ollama
pnpm eval -- --k 5 --json out.json # export machine-readable scorecard
```

### Metrics Tracked
- **Ranking quality:** `Recall@K`, `Hit@1`, `MRR`, `nDCG@K` broken down by `lexical`, `paraphrase`, `cross-lingual`, and (v2.0) `contradiction` / `noise`.
- **Thresholded behavior:** Precision and `negativeAbstention` (refusing to hallucinate hits on unrelated queries).
- **Deduplication:** Consolidation precision, recall, and accuracy on near-duplicate pairs.

### Regression-Driven Rule
Whenever a real retrieval miss or false positive happens in daily multi-IDE usage, add it as a permanent case in `evals/dataset.json` before shipping the fix.
