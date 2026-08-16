---
name: test-driven-development
description: Use when fixing a reproducible bug or implementing high-risk core logic where a test-first check materially reduces regression risk
---

# Lightweight Test-Driven Development

## Purpose

Use tests as a safety guardrail, not as a ceremony. Match the amount of testing to the risk and keep the feedback loop short.

## Choose the Smallest Useful Workflow

| Change | Default approach |
|---|---|
| Reproducible bug or regression | Write one failing regression test, fix the bug, verify it passes |
| High-risk core logic | Test the important behavior first, then implement in small slices |
| Ordinary feature | Implement it, then add focused tests for key behavior |
| Large or complex feature | Work module by module; verify each meaningful boundary |
| UI styling, docs, config, generated code, prototype, or trivial edit | Do not require automated tests; use an appropriate targeted check |

User instructions and repository conventions take precedence. If the project has no practical test harness, do not build one unless its value clearly justifies the cost.

## Bug-Fix Loop

1. Reproduce the bug.
2. Add one focused regression test when practical.
3. Run it and confirm it fails for the expected reason.
4. Make the smallest sensible fix.
5. Run the focused test and nearby relevant tests.

If an automated regression test would be disproportionately expensive or brittle, document the reproduction and perform a targeted manual or integration check instead.

## Feature Loop

1. Identify the highest-risk behavior and the key acceptance path.
2. Implement a small coherent slice.
3. Add or update focused tests for important behavior and likely regressions.
4. Run the narrowest relevant test command.
5. Repeat only for meaningful boundaries—not every line or implementation detail.

Strict test-first development is optional for ordinary features. Prefer it when the API or behavior is uncertain and an executable example will clarify the design.

## Testing Rules

- Test observable behavior, not implementation details.
- Prefer a few valuable tests over exhaustive low-value cases.
- Avoid mocks unless isolation is necessary.
- Do not delete working implementation merely because its test was written afterward.
- Do not expand scope just to satisfy a testing ritual.
- Fix unrelated failures only when they block verification; otherwise report them clearly.
- Before completion, run targeted checks appropriate to the changed area.

## Stop Conditions

Stop adding tests when the important behavior and realistic regression risks are covered. Do not force a full RED-GREEN-REFACTOR cycle for every change.

## Completion Report

State briefly:

- what was verified,
- which command or check was used,
- any important testing gap or unrelated failure.
