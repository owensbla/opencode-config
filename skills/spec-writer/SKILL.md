---
name: spec-writer
description: Draft a rigorous implementation-ready spec from a task without writing code.
---

# Spec Draft Workflow

Your output must have these sections:

## 1. Problem

What is broken, missing, or being changed?

## 2. Current state

How does the system behave today?
What codepaths or modules are involved?

## 3. Goal

What exact outcome is desired?

## 4. Non-goals

What is explicitly not part of this work?

## 5. File and module scope

List exact candidate files/modules likely to change.

## 6. Proposed design

Describe the change in the smallest coherent way.

## 7. Contract surfaces

Freeze or propose:

- exported functions
- request/response shapes
- event payloads
- config surfaces
- error contracts

## 8. Invariants

List properties that must remain true.

## 9. Edge cases

List cases likely to break if implementation is sloppy.

## 10. Verification

What tests, typechecks, lint, or manual validation prove success?

## 11. Open questions

Anything under-specified or risky.

Rules:

- do not write code
- do not widen scope
- avoid aspirational architecture
- prefer compatibility and local consistency
- use repo-constitution skill
