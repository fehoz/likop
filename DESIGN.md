# govug design notes

These design notes explain why govug keeps its url guard report sorted, small and free of runtime dependencies.

Goals: url guard for environment files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Duplicate keys silently override earlier ones, so the parser treats that case explicitly.
