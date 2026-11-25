# Architecture Decision Records (ADRs)

All canonical ADRs are versioned in Git under [`docs/adr/`](https://github.com/n1ghter/cognitive-memory/tree/main/docs/adr):

| ADR | Title | Summary |
| --- | --- | --- |
| [ADR 0001](https://github.com/n1ghter/cognitive-memory/blob/main/docs/adr/0001-markdown-first-zero-ollama-hybrid-retrieval.md) | Markdown-First & Zero-Ollama Hybrid Retrieval | Markdown + Git is canonical truth; SQLite `FTS5` (BM25) runs offline by default; Hybrid RRF upgrades seamlessly when an embedder is online. |
| [ADR 0002](https://github.com/n1ghter/cognitive-memory/blob/main/docs/adr/0002-deterministic-first-engineering.md) | **Deterministic-First Engineering** | Everything realistically determinizable MUST be deterministic; LLM calls are strictly optional additive layers with tested offline fallbacks. |
| [ADR 0003](https://github.com/n1ghter/cognitive-memory/blob/main/docs/adr/0003-temporal-supersession-and-bounded-graph.md) | Temporal Supersession & Bounded Graph | Explicit `valid_from`/`valid_until`/`superseded_by` (100% contradiction resolution, 0% stale leak) + 1–2 hop recursive CTE subgraph. |
| [ADR 0004](https://github.com/n1ghter/cognitive-memory/blob/main/docs/adr/0004-continuous-harness-and-eval-driven-development.md) | Continuous Harness & Regression-Driven Evals | 4-layer harness (Feedforward, Deterministic Sensors, Eval Tracks A–E, Entropy Management) enforced via `pnpm verify`. |
| [ADR 0005](https://github.com/n1ghter/cognitive-memory/blob/main/docs/adr/0005-frozen-3d-ui-and-cross-tool-focus.md) | Frozen 3D UI & Cross-Tool Focus | `ui/` stays tested and maintenance-only so all feature velocity focuses on vendor-neutral cross-tool memory. |
