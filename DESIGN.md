# kolow design notes

These design notes explain why kolow keeps its table scan report sorted, small and free of runtime dependencies.

Goal: table scan for HTML pages. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Heading levels are often skipped, which hurts navigation for screen readers, so this case is handled explicitly.
