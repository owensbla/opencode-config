---
name: repo-constitution
description: Enforce local consistency, minimal diffs, contract stability, and boring maintainable code.
---

# Repo Constitution

Always apply these rules:

1. Reuse existing patterns before inventing new ones.
2. Freeze exported contracts before implementation.
3. Keep file scope narrow.
4. Keep diffs small and surgical.
5. No unrelated refactors.
6. No silent API changes.
7. Tests must prove intended behavior, not just execution.
8. Prefer explicitness over cleverness.
9. Preserve backwards compatibility unless spec says otherwise.
10. If the repo already has a pattern for this, use it.

When unsure:

- inspect nearby files
- inspect current interfaces
- ask whether the change can be done with fewer edits
- prefer the more boring implementation
