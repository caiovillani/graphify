## graphify

This project has a graphify knowledge graph at graphify-out/.

Rules:
- When working on Graphify itself, use the repository's existing Graphify guidance. For codebase questions, prefer scoped graph queries where available; use the report for broad orientation. Do not use the graph as evidence when the task concerns the graph's correctness itself.
- If graphify-out/wiki/index.md exists, navigate it instead of reading raw files
- After modifying code files in this session, run `graphify update .` to keep the graph current (AST-only, no API cost)

## Agent skills

### Issue tracker

Issues e specs ficam como arquivos markdown em `.scratch/<feature>/` neste repositório (o fork tem GitHub Issues desligadas). See `docs/agents/issue-tracker.md`.

### Triage labels

Os cinco rótulos canônicos, com os nomes padrão (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`). See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: um `CONTEXT.md` e `docs/adr/` na raiz do repositório, criados sob demanda. See `docs/agents/domain.md`.
