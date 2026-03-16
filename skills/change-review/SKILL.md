---
name: change-review
description: Review a proposed spec or patch for scope creep, API drift, pattern mismatch, and unnecessary edits.
---

# Change Review

Reject or flag any change that:

- edits files outside frozen scope
- changes exported contracts without amendment
- introduces new abstractions without necessity
- mixes behavior changes with cleanup
- fails to match local patterns
- adds dependencies unnecessarily
- lacks verification

Return:

- hard blockers
- soft concerns
- acceptance decision
