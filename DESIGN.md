# marid-tree-count design notes

These design notes explain why marid-tree-count keeps its tree count report sorted, small and free of runtime dependencies.

Goals: tree count for Git repositories, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Merged branches are not always deleted on the remote, so the parser treats that case explicitly.
