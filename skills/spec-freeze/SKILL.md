---
name: spec-freeze
description: Convert a spec into explicit stable call surfaces, schemas, and invariants.
---

# Contract Freeze

From the approved spec, produce a frozen contract document.

Must freeze:

- exported function names
- signatures
- request/response schemas
- event names and payloads
- persistent data shape changes
- config flags and defaults
- error behavior

For each surface include:

- current shape
- final shape
- whether callers change
- compatibility risk
- migration notes

Rules:

- no implementation
- no optional redesign
- no "we can also improve..."
- once frozen, later phases must treat this as law
