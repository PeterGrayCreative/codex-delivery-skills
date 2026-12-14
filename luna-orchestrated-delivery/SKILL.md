---
name: luna-orchestrated-delivery
description: Coordinate bounded implementation by Luna workers in Codex or Sonnet workers in Claude Code when the user asks for orchestration. Honor planning-only requests and handle trivial work directly.
---

# Luna Orchestrated Delivery

The primary agent owns design, decomposition, shared contracts, integration, and verification. Workers implement settled decisions.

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

## Select worker settings

- **Codex.** Select `gpt-6-luna` for clearly bounded implementation. Start explicit Luna workers at `high` reasoning effort. Increase effort only for a specific need the worker can address within its brief. GPT-6.2 Sol suits everyday coding and review. GPT-6.3 Astra suits demanding design and cross-service debugging. Consult [Codex subagent guidance](https://learn.chatgpt.com/docs/agent-configuration/subagents) when configuring a launcher or custom agent.
- **Claude Code.** Select the `sonnet` alias for bounded implementation. Use `opus` for harder design or independent review when available. Start with the launcher's effective default or inherited effort and raise it when verification or edge cases warrant it. Check `/tasks` for the worker's model and any explicit effort. See [Claude Code subagent guidance](https://code.claude.com/docs/en/sub-agents#choose-a-model).
- Use settings supported by the actual launcher. If the requested model or effort cannot be selected, report that limitation and use an available worker only when the request permits substitution. If delegation itself is unavailable, provide manual briefs when orchestration is the deliverable. If the user authorized direct completion, finish directly and disclose how the work was done.

## Verify and recover

Workers inspect their diff and run acceptance checks before returning. Handoffs contain only changed files/behavior, checks actually run and results, deviations, and blockers. Unrun checks remain unverified.

The primary reviews the actual diff and validation evidence against the brief before dependent work proceeds. Fix localized misses with targeted feedback. On repeated failure or newly exposed design uncertainty, take over or replan instead of continuing the correction loop. Update affected briefs.

Integrate accepted work and run appropriate focused and integration/end-to-end checks. Never claim an unrun or failed check passed.

Honor planning-only requests by returning the briefs without spawning implementation workers or editing files. Otherwise, continue through verification. Ask only for blocking requirements or authorization. Keep progress and the final change, verification, and risk summary concise.
