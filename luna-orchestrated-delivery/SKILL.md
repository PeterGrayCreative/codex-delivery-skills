---
name: luna-orchestrated-delivery
description: Coordinate bounded Luna implementation with primary-agent design, review, and verification. Use when asked to orchestrate Luna workers; honor planning-only requests and simplify trivial work.
---

# Luna Orchestrated Delivery

Optimize for verified completion, not delegation volume. The primary agent owns design, decomposition, shared contracts, integration, and verification. Luna implements settled decisions.

## Decide before delegating

Inspect repository instructions, worktree state, relevant code, and tests. Resolve material uncertainty before assigning implementation.

Delegate only when the approach, interfaces, invariants, and pass/fail cases are clear. The primary handles unresolved architecture, cross-cutting reasoning, and difficult debugging; delegate the resulting bounded changes. Do trivial work directly.

## Give a self-contained brief

Include only task-relevant evidence and decisions:

- **Outcome/scope:** Required behavior, owned files or symbols, dependencies, and boundaries.
- **Approach:** Settled implementation strategy, existing patterns to reuse, contracts to preserve, and prohibited shortcuts. Specify consequential details, not every coding step.
- **Acceptance:** Concrete success, failure, and boundary cases; regression risks; exact checks and expected results.
- **Escalation:** Pause affected work on contradictory evidence, missing decisions, or required scope/contract changes. Report evidence; do not guess or redesign. Preserve others' edits.

Parallelize only independent work with nonconflicting ownership. Pass relevant context explicitly; a small or empty history fork must not omit required evidence.

Select `gpt-5.6-luna` when available. For nontrivial tasks, request the highest reasoning effort the launcher supports and verify the setting when exposed; never invent parameters or claim unconfirmed selection. If delegation or model selection is unavailable, disclose it and provide manual briefs.

## Verify and recover

Workers inspect their diff and run acceptance checks before returning. Handoffs contain only changed files/behavior, checks actually run and results, deviations, and blockers. Unrun checks remain unverified.

The primary reviews the actual diff and validation evidence against the brief before dependent work proceeds. Fix localized misses with targeted feedback. On repeated failure or newly exposed design uncertainty, take over or replan instead of continuing the correction loop. Update affected briefs.

Integrate accepted work and run appropriate focused and integration/end-to-end checks. Never claim an unrun or failed check passed.

Continue through verification unless planning-only was requested. Ask only for blocking requirements or authorization. Keep progress and the final change/verification/risk summary concise.
