# dujom design notes

These design notes explain why dujom keeps its frontmatter guard report sorted, small and free of runtime dependencies.

Scope: frontmatter guard for Markdown files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases, so the parser treats that case explicitly.
