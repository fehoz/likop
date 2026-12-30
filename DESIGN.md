# metal design notes

These design notes explain why metal keeps its cors diff report sorted, small and free of runtime dependencies.

Scope: cors diff for HTTP exchanges, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Redirects drop or keep the method depending on the status code, so the parser treats that case explicitly.
