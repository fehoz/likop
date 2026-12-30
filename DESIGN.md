# wosuc design notes

These design notes explain why wosuc keeps its frontmatter fix report sorted, small and free of runtime dependencies.

Scope: frontmatter fix for Markdown files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Setext headings (underlined with === or ---) are easy to miss with a regex, so the parser treats that case explicitly.
