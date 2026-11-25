# Engineering Board, Milestones & Contributing

We run **Cognitive Memory** openly on GitHub so every decision, roadmap item, and benchmark gate is transparent to collaborators and AI agents alike.

## Live Navigation
- **Public Engineering Board:** [Cognitive Memory — Engineering Roadmap](https://github.com/users/n1ghter/projects/1)
- **Milestones:** [All Milestones](https://github.com/n1ghter/cognitive-memory/milestones) (`v2.0.0` shipped, `v2.1.0` active, `v2.2.0` next)
- **Discussions (RFCs & Q&A):** [GitHub Discussions](https://github.com/n1ghter/cognitive-memory/discussions)
- **Full Contributing Guide:** [CONTRIBUTING.md](https://github.com/n1ghter/cognitive-memory/blob/main/CONTRIBUTING.md)

## Curated Issue Views
- [Active `v2.1.0` Queue](https://github.com/n1ghter/cognitive-memory/issues?q=is%3Aopen+is%3Aissue+milestone%3A%22v2.1.0+%E2%80%94+Cross-Tool+Portability+%26+Hooks%22)
- [Help Wanted (Collaborator Queue)](https://github.com/n1ghter/cognitive-memory/issues?q=is%3Aopen+is%3Aissue+label%3A%22help+wanted%22)
- [Good First Issues](https://github.com/n1ghter/cognitive-memory/issues?q=is%3Aopen+is%3Aissue+label%3A%22good+first+issue%22)
- [Determinism & Evals](https://github.com/n1ghter/cognitive-memory/issues?q=is%3Aopen+is%3Aissue+label%3Adeterminism)
- [Security & Dependencies](https://github.com/n1ghter/cognitive-memory/issues?q=is%3Aopen+is%3Aissue+label%3Asecurity)

## Local Verification (Zero Ollama Needed)
```bash
pnpm install
pnpm rebuild better-sqlite3 sqlite-vec
pnpm verify
```
