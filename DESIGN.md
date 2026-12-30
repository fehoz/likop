# pizif design notes

These design notes explain why pizif keeps its export count report sorted, small and free of runtime dependencies.

Goals: export count for environment files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Multi-line values need quotes and are often mishandled, so the parser treats that case explicitly.
