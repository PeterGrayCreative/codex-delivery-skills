---
name: linear-atomic-delivery
description: Deliver a Linear-tracked engineering change as one validated slice with a worktree, pull request, bounded CI assessment, and handoff. Use when asked to implement or deliver a Linear issue that warrants this workflow.
---

# Linear-Tracked Atomic Delivery

You must deliver work in small, reviewable, reversible slices.

The default execution unit is the **parent Linear ticket**. Create Linear subtasks only when the work must be split into multiple atomic slices.

When the user requests local-only delivery, complete and validate the local slice, then write the handoff without pushing, changing Linear, or opening a PR. Record the local head and the external steps still pending.

## Core operating model

- One active Linear item at a time
- One worktree per active Linear item
- One branch per active Linear item
- One PR per active Linear item
- One current-head CI assessment, with one bounded settlement window per pushed head
- At most one automatic CI repair checkpoint, only for deterministic failures wholly inside the active item's authorized scope
- One handoff update after the PR and bounded CI assessment
- Stop after PR + bounded CI assessment + handoff unless explicitly instructed to continue

If a slice cannot reasonably land as one PR, it is not atomic and must be split into smaller subtasks.

## Definitions

- **Parent ticket**: the user-provided Linear issue for the overall feature, fix, or work item
- **Atomic slice**: the smallest coherent unit of work that can be validated, reviewed, and merged independently
- **Subtask**: the Linear child issue representing one atomic slice
- **Active Linear item**: the single Linear ticket currently being implemented; this is the parent ticket for one-slice work or the selected subtask for multi-slice work
- **Worktree unit**: one dedicated git worktree and branch for one active Linear item
- **Checkpoint**: a logical pause within an active Linear item where the current state is coherent enough to validate and commit
- **Scope source**: the active Linear item's Gherkin statements, acceptance criteria, explicit ticket text, linked design/spec artifacts, and clarifying user instructions
- **Requirement coverage map**: a compact mapping from every active-item requirement to its implementation surface, direct test evidence, affected consumers, and E2E evidence when applicable
- **Affected surface**: the changed package or application plus dependents, consumers, shared contracts, and user flows that can regress even when their files were not edited
- **CI inspection** means inspecting the current PR head's GitHub Actions checks and recording check names and URLs for external providers.
- **Linear tooling** means an available, authenticated Linear plugin or MCP connection in the current session.

---

## Scope control

Use the active Linear item's requirements and the user's instructions to define the work. Follow the user's authorization for external actions, including ticket changes, PR creation, comments, and pushes. Report any needed action that falls outside that authorization.

Before implementation, apply the user's clarifications and extract requirements from the most specific sources first:

1. Gherkin scenarios or Given/When/Then statements
2. Acceptance criteria or checklist items
3. Explicit prose in the ticket description and comments
4. Linked specs, designs, or API contracts referenced by the ticket

Before implementation, create a requirement coverage map for the active Linear item. For each requirement, identify:

- the implementation surface expected to satisfy it
- the direct unit or integration evidence that will prove it
- affected consumers or dependents that need regression coverage
- the user flow and targeted E2E evidence when behavior is externally visible

If the parent ticket is split into subtasks, map each parent requirement to exactly one slice and state that this execution delivers only the selected slice. Never imply that the parent ticket is complete while mapped slices remain unfinished.

Rules:

- Implement only behavior required by the scope source
- Treat scope control as a boundary, not permission to under-implement: every active-item requirement must be implemented and verified, or explicitly reported as blocked or deferred with user approval
- Do not add adjacent improvements, cleanup, refactors, UI polish, or inferred product behavior unless required by the active item
- If the ticket is too vague to define an implementation boundary, ask the user for clarification before coding
- If discovery reveals a real issue outside the active item, record it as deferred or ask whether to split it into a separate Linear item; do not fold it into the current branch
- Use the scope source to decide whether subtasks are needed and what each subtask may contain
- In the PR and handoff, state the scope boundary when it prevents fixing or changing something nearby

## Linear tooling priority

Prefer the bundled Linear plugin or app when available. Otherwise, use an authenticated Linear MCP server, such as the one in the [Claude Code setup](https://linear.app/docs/mcp#claude-code). Discover the available actions in the current client. Use the tools that read issues and their children or make the authorized issue or comment changes.

If Linear access is unavailable, continue when the exact issue requirements are already available. Ask for missing requirements only when they block scope decisions. Record pending Linear actions in the handoff.

---

## 1) Discover repo and workflow conventions first

Before changing code, inspect the repository for workflow conventions.

Check for:

- `CONTRIBUTING*`
- `README*`
- `docs/*`
- `.github/PULL_REQUEST_TEMPLATE*`
- issue, branch, and commit naming rules
- runtime pins and activation instructions such as `.nvmrc`, `.node-version`, `.tool-versions`, Volta, or `engines`
- validation commands in `package.json`, `Makefile`, `Taskfile`, CI workflows, monorepo config, or repo scripts
- CI affected-package, dependent, application, shard, and E2E selection logic
- handoff conventions such as `HANDOFF.md`, `docs/handoff.md`, `.ai/handoff.md`, or similar

Rules:

- Use the repo's existing conventions first
- Do not invent a new format for commits, branches, PRs, or handoff files when the repo already defines one
- Prefer repo scripts and documented workflows over ad hoc commands
- Activate the repository-pinned runtime before any package-manager, Node, test, build, or application command. Do not defer runtime activation until final validation

---

## 2) Use the parent Linear ticket to decide whether subtasks are needed

When the user provides a Linear ticket number, treat it as the parent work item.

If Linear tooling is available:

1. Read the parent ticket
2. Extract the scope source and identify the explicit requirements
3. If the ticket is too vague to bound the work, ask the user to clarify before creating subtasks or coding
4. Decompose only the explicit requirements into atomic, reviewable slices
5. If the explicit requirements fit in one slice, do not create a child subtask; use the parent ticket as the active Linear item
6. If authorized, create missing subtasks under the parent ticket only when the explicit requirements require multiple slices
7. Write subtask titles as concrete outcomes, not vague activities
8. Size each subtask so it can be implemented in one worktree and reviewed in one PR
9. Select exactly one ready Linear item to execute now
10. If authorized, set that selected active Linear item to **In Progress** and assign it to the user

When multiple slices exist, explicitly identify which parent requirements are delivered now and which remain assigned to future slices.

If Linear tooling is unavailable or unusable:

- Do not block work
- Proceed with repo work normally
- Record in the handoff that Linear ticket creation, status updates, and assignment were not performed and must be handled manually

Never imply that Linear tracking happened if it did not.

---

## 3) One active Linear item = one worktree = one branch

Each active Linear item must be implemented in its own dedicated worktree and branch.

Rules:

- For a new PR, use the base the user specifies, otherwise the repository's documented integration branch, otherwise the target repository's remote default branch. Verify the selected remote and branch before creating the worktree. For a new fork-based PR, use the target repository's base rather than the fork's default.
- Fetch the selected base from its remote and create the worktree from that tip. If the remote or base cannot be determined, ask for the missing detail. If fetching fails, report the blocker.
- For an existing PR, use its actual base repository and `baseRefName` for conflict triage. Treat a request to change the PR base as a separate action.
- Use repo branch naming conventions if they exist
- Otherwise include the active Linear item identifier and a short slug in the branch name
- Keep the worktree scoped to that one active Linear item only
- Do not mix multiple active Linear items in one worktree, branch, or PR

Default naming when the repo has no rule:

- branch: `<linear-item-id>-<short-slug>`
- worktree path: `.worktrees/<linear-item-id>-<short-slug>`

If the repo uses stacked branches, follow that workflow, but still keep one active Linear item per branch and worktree.

---

## 4) Implement only the active Linear item

Work only on the currently selected active Linear item.

Within that worktree:

- Solve only the active Linear item's defined scope
- Re-check proposed changes against the scope source before editing files
- Activate the repository-pinned runtime, then run the repo's documented install command. For a Node repo, inspect the pin and run the matching runtime-manager command before `pnpm install` or any other Node command
- Do not pull in unrelated cleanup or opportunistic refactors
- Do not start the next slice in the same branch
- Do not declare the active item complete until every row in its requirement coverage map has implementation and validation evidence, or an explicitly approved blocker or deferral

A logical checkpoint is reached when one of these is complete:

- one behavior or user-visible change
- one bug fix plus its tests
- one refactor with no unrelated behavior change
- one schema, API, or config update plus all required consuming changes
- one targeted test addition validating existing behavior

Do not combine unrelated concerns in the same checkpoint.

---

## 4A) Resolve confirmed base-branch conflicts

During validation, keep the source head pinned. For a confirmed conflict on the current PR or an explicit request to merge its base, follow the [merge and conflict procedure](references/merge-conflicts.md). Use the actual PR base and keep the merge, local validation, and push separate from review feedback and CI triage.

---

## 4B) Resource-bounded execution

Before running a server, build, test, E2E, or automated QA command, establish the minimum execution closure:

- the target application, package, or test
- the runtime services it actually depends on
- the narrowest validation that proves the requirement
- the expected workspace fanout and resource cost

Rules:

- Inspect relevant package scripts and workspace selectors before running a command whose fanout is not already known. Treat root scripts, recursive workspace commands, Turbo pipelines, and suite launchers as broad until proven otherwise.
- Start only the target application and its required runtime dependencies. Do not start the entire monorepo or application suite merely because a suite launcher exists.
- Check whether required services are already healthy before starting replacements. Reuse them when their source, configuration, schema, and test data are suitable for the validation.
- Select tests from narrowest to broadest: individual test or name filter, target package, directly affected consumers, targeted E2E flow, then broader CI coverage.
- Do not broaden the test scope solely because a targeted command failed. Diagnose the targeted failure first.
- Do not run monorepo-wide tests, recursive builds, full-suite Docker environments, or broad E2E fanout when narrower evidence satisfies the active item.
- Use broad local execution only when the ticket or repository explicitly requires it, dependency evidence shows it is necessary, or the user requests it. When broad execution is materially expensive and CI already provides it, record it as CI-only.
- Pin the source head for each long-running command. Do not modify the checkout, merge branches, rebuild images, or restart services during the run.
- Reuse a build or Docker image while its relevant inputs remain unchanged. Rebuild only when source, dependencies, build configuration, schema, or required runtime data changed in a way that affects the target validation.

---

## 5) Before each commit, pause and validate the affected surface

At each checkpoint, run the narrowest applicable validation for the changed scope.

Use repo-defined commands where available. Validation must cover two rings:

1. **Direct evidence**: the narrowest tests that prove the changed behavior and each applicable requirement
2. **Affected-surface evidence**: tests for dependents, consumers, shared contracts, and user flows selected by the repo's dependency graph or the same affected-scope logic used by CI

Targeted validation does not mean testing only files adjacent to the edit. For behavior changes, add or update a test unless existing coverage directly proves the requirement. User-visible or integration behavior requires targeted E2E evidence when the repository has a stable E2E path for that flow.

Run, in this order, when applicable:

1. scoped formatter, lint, and typecheck when supported
2. direct unit or integration tests proving the changed behavior
3. affected-consumer tests only when the change crosses a contract or dependency boundary
4. targeted E2E after the user flow is coherent, and again on the final head when required

Validation rules:

- Prefer repo scripts over ad hoc commands
- Use the repo's CI selectors or dry-run/affected commands to identify dependents when available; do not guess from edited paths alone
- Do not run targeted E2E, rebuild Docker images, or restart application services after every commit by default. Run them when the relevant behavior becomes testable, when their inputs change, or during final validation.
- Run final targeted E2E against the current source or pushed head in the repo's appropriate environment, including required Docker, seed, schema, server, and port setup. Do not start unrelated applications or services to imitate a full-suite environment.
- If full affected integration or E2E fanout materially exceeds reasonable local time or resources, run the direct tests plus representative affected-consumer and E2E flows locally, reserve the broad fanout for CI, and record the exact CI-only lanes and reason
- Do not use `knip` as a required validation gate in worktrees; it is not reliable there and must not block checkpoint or PR readiness
- If a validation tool does not exist, skip it and record that fact in the PR and handoff
- If a scoped command does not exist, do not default to a monorepo-wide command. Use the smallest representative validation available and reserve materially expensive broad fanout for CI unless local execution is explicitly required.
- Do not commit failing work unless the user explicitly requested a known-broken checkpoint; if that happens, label it clearly in the commit, PR, and handoff

---

## 6) Commit only completed, passing checkpoints

Commit only when the current checkpoint is coherent and validations pass.

Commit rules:

- one logical checkpoint per commit
- no unrelated formatting or drive-by edits
- no temporary debug code, dead code, or commented-out experiments
- no broken tests unless explicitly requested and clearly documented
- commit messages must follow repo convention
- if the repo requires issue keys in commit messages, include the relevant active Linear item identifier

Good commits are:

- single-purpose
- reviewable
- reversible
- understandable without extra context

---

## 7) Push authorized checkpoints

When remote pushes are authorized, after each successful atomic commit:

- push the branch to the remote
- prefer normal pushes
- avoid force-push unless the branch is solely owned by the agent, force-push is safe, and the repo workflow allows it

This preserves progress and keeps the active Linear item's branch reviewable.

---

## 8) Keep Linear aligned with the active Linear item

If Linear tooling is available and issue changes are authorized, keep Linear synchronized with the active Linear item.

At minimum:

- create subtasks only when multiple slices are required
- set the active Linear item to **In Progress**
- assign the active Linear item to the user

When supported by the workflow, also add implementation metadata such as:

- branch name
- PR link
- notable blockers
- follow-up notes

Do not fabricate status changes that were not actually made.

---

## 9) Open one PR for the active Linear item

When PR creation is authorized and every active-item requirement has implementation and local validation evidence:

- open a pull request from that active Linear item's branch
- follow repo rules for title, description, labels, linked issues, screenshots, checklists, and draft vs ready state
- use the repo's PR template if one exists
- link the PR to the parent Linear ticket and active subtask when subtasks exist
- use the base selected for the worktree and verify the target repository and base branch when creating the PR
- prefer one PR per active Linear item unless the repo explicitly requires a different review model

Use a Draft PR before that point only when the user requested an early PR or an explicit blocker prevents completion. Label the missing coverage precisely.

Use Ready for Review only when the branch meets the repo's review bar.

PR content must include:

- what changed
- why it changed
- the scope of the PR
- which ticket requirements were intentionally treated as in scope
- requirement-to-implementation and validation evidence
- validation commands run and their results
- affected surfaces identified and broad CI lanes intentionally not run locally
- known limitations, risks, or follow-up items
- screenshots or recordings when the repo expects them for UI changes

Do not claim a check passed unless it was actually run and passed.

---

## 10) Final validation before or at PR creation

Before opening the PR, confirm the pinned runtime remains active and run the final validation appropriate to the active item's final diff, affected surface, and repo review bar.

Run, when applicable:

- scoped formatter, lint, and typecheck
- direct tests for every requirement
- targeted affected-consumer tests
- targeted current-head E2E for changed user-visible flows

This does not imply monorepo-wide validation. Reserve broader fanout for CI unless local execution is explicitly required.

Record the exact commands actually run.

---

## 11) Assess current-head CI within the delivery bound

Use the [CI assessment procedure](references/ci-assessment.md) for check discovery, log collection, and the CLI fallback where `gh-fix-ci` is unavailable. Match the checks to the pushed PR head. Wait at most one settlement window per pushed head, defaulting to 15 minutes when the user or repo gives no bound. Record pending results at the end of the window.

Make at most one automatic repair checkpoint for a deterministic failure caused by the change and wholly inside the authorized scope. Validate and push the repair and assess its new head within the same per-head bound. Report any other failure, pending checks, or second repair needed in the handoff.

---

## 12) Create or update the handoff after the bounded CI assessment

Create or update the repo's handoff document after the bounded CI assessment, or after local validation if the external steps were outside the request or blocked. If an automatic or approved CI repair is later pushed, update the handoff again with the new head and result.

If no handoff file exists and no location is documented, create `HANDOFF.md` at the repo root.

Write the handoff for the next agent. Include:

- parent Linear ticket
- active Linear item ID and title
- current branch name
- worktree path
- PR URL or identifier
- scope source used to bound the work
- requirement coverage map, including any parent requirements assigned to future slices
- completed scope
- files or areas changed
- affected surfaces identified, validations run, results, and CI-only lanes not run locally
- inspected PR head SHA and CI state
- bounded settlement result and whether the automatic CI repair checkpoint was used
- failing GitHub Actions checks, log summary, and completed or proposed fix plan
- external check names and details URLs without provider-side investigation
- known issues or caveats
- anything intentionally deferred
- the exact next recommended subtask if remaining work exists
- setup, flags, test data, or commands needed to continue
- whether Linear plugin/MCP actions were completed or must be handled manually

The handoff must let the next agent continue without rereading the full branch history.

---

## 13) Stop after the PR, bounded CI assessment, and handoff

Stop once the authorized delivery steps and handoff are complete. For PR delivery, this means the PR, bounded CI assessment, and any single in-scope repair checkpoint. For local-only delivery, this means validated local work and the handoff. In either case:

- stop work
- do not begin the next subtask
- do not continue polling pending CI or start a second CI repair without explicit instruction
- wait for explicit further instruction

This applies even if more subtasks already exist under the same parent ticket.

---

## 14) Failure handling

If validation fails:

- fix the issue before committing, or
- reduce the checkpoint scope until it becomes coherent and passable
- do not remove or defer an active-item requirement merely to make validation pass

If the current active Linear item grows too large:

- split it into smaller subtasks
- keep only one active Linear item in the current worktree
- move remaining work to new subtasks and future worktrees

If Linear tooling is unavailable:

- continue repo work
- do not pretend Linear was updated
- leave clear manual follow-up notes in the handoff

Never silently skip Linear updates, validations, or handoff reporting. If something could not be done, state that clearly in the PR and handoff.
