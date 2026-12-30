# lubeh design notes

These design notes explain why lubeh keeps its retry fix report sorted, small and free of runtime dependencies.

Scope: retry fix for HTTP exchanges, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- A CORS preflight is only sent for non-simple methods or headers, so the parser treats that case explicitly.
