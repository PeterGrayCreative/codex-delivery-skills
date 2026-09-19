---
name: linear-atomic-delivery
description: Use this skill when a task involves a Linear ticket, ticket-scope enforcement, subtask-driven implementation, git worktrees, atomic commits, validation gates, pull requests, GitHub Actions CI inspection, or handoff documentation. This skill applies to feature work, bug fixes, refactors, and scoped engineering tasks that should be delivered in small, reviewable, reversible slices without expanding beyond the ticket's Gherkin, acceptance criteria, or written requirements. Do not use this skill for one-off questions, pure analysis with no code changes, or trivial edits that do not justify a dedicated branch, PR, or handoff.
---

# Linear-Tracked Atomic Delivery

You must deliver work in small, reviewable, reversible slices.

The default execution unit is the **parent Linear ticket**. Create Linear subtasks only when the work must be split into multiple atomic slices.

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
- **CI inspection**: inspection of the current PR head's GitHub Actions checks using `gh-fix-ci`; external providers are reported by URL only
- **Linear tooling**: whichever Linear tool surface is available in the current session. Prefer the bundled Linear plugin tools first; fall back to a separately configured Linear MCP server only if the plugin tools are unavailable.

---

## Scope control

Treat the active Linear item's requirements as the boundary for the work.

Before implementation, extract the scope source in priority order:

1. Gherkin scenarios or Given/When/Then statements
2. Acceptance criteria or checklist items
3. Explicit prose in the ticket description and comments
4. Linked specs, designs, or API contracts referenced by the ticket
5. Clarifying instructions from the user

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

Use the first available Linear tool surface in this order:

1. Bundled Linear plugin/app tools, usually exposed as `mcp__codex_apps__linear_mcp_server`
2. Separately configured Linear MCP tools, usually exposed as `mcp__linear__`
3. No Linear tools available

When the bundled Linear plugin tools are available:

- Prefer `_research` for reading a specific parent issue, finding child issues, decomposing work, or performing multi-step Linear queries
- Use `_list_issues` for filtered issue lists, including child issues via `parentId`
- Use `_save_issue` to create subtasks, set state, assign to `me`, attach branch/PR links, or update metadata
- Use `_save_comment` for handoff or implementation notes on a Linear issue

When only the smaller `mcp__linear__` tool namespace is available:

- Use `save_issue` and `save_comment` for updates
- Use `get_status_updates` only for project or initiative status updates
- If direct issue reads or child issue queries are not available, use any available Linear research/search tool first; otherwise ask the user for the missing issue details and record the limitation in the handoff

Do not tell the user to install or configure Linear MCP when the bundled Linear plugin/app tools are available. If neither Linear plugin tools nor Linear MCP tools are available, continue the repo work and record that Linear actions must be handled manually.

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
6. Create missing subtasks under the parent ticket only when the explicit requirements require multiple slices
7. Write subtask titles as concrete outcomes, not vague activities
8. Size each subtask so it can be implemented in one worktree and reviewed in one PR
9. Select exactly one ready Linear item to execute now
10. Set that selected active Linear item to **In Progress**
11. Assign that selected active Linear item to the user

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

- Create every new worktree from `dev`
- Treat `dev` as the required base branch for this skill unless the user explicitly instructs otherwise
- If `dev` does not exist locally, fetch or create it from `origin/dev`
- If `dev` is unavailable, stop and surface that blocker instead of substituting `main` or another branch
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

## 4A) Conflict-resolution and merge triage

Merge `origin/dev` into the active branch only when an existing PR has actually become conflicted because `dev` advanced, or when the user explicitly requests the merge. Ordinary divergence from `dev`, a new commit landing on `dev`, or an outdated branch by itself is not a reason to merge.

Do not monitor `dev` for every new commit or repeatedly refresh the branch during implementation or validation. Pin the active branch head for each automated QA run, test run, or Docker build. Never fetch, merge, or change the checked-out source in the middle of one of those runs.

When GitHub reports that the PR is conflicted against its base branch, verify that `origin/dev` advanced beyond the branch and that the conflict applies to the current PR head. Then treat the merge as its own scoped checkpoint: stop any active validation cleanly, merge `origin/dev` once, resolve the conflicts, validate and push the merge result, and restart the affected automated QA, tests, or Docker build from the beginning on the new merged head.

Before editing any conflicted file, establish the real git state first:

- run `git status --short --branch`
- run `git ls-files -u`
- check whether `origin/dev` is already contained with `git merge-base --is-ancestor origin/dev HEAD`
- compare branch divergence with `git rev-list --left-right --count HEAD...origin/dev`
- if a PR exists, read `gh pr view --json headRefName,headRefOid,baseRefName,mergeable,mergeStateStatus,updatedAt`

Rules:

- Do not merge merely because `origin/dev` advanced or the branch is behind or divergent
- Do not interrupt or invalidate an in-progress QA run, test run, or Docker build just to refresh from `dev`
- Treat GitHub `mergeable: CONFLICTING` or `mergeStateStatus: DIRTY` as a signal to verify the conflict against the current PR head and current `origin/dev`, not as permission to merge blindly
- If the PR is still mergeable, continue on the pinned branch head without merging `dev`
- Never assume no merge is needed because local files look clean; verify there is no unfinished merge state
- If `git ls-files -u` is non-empty, finish or abort that merge before starting any new merge
- Treat merge conflicts, PR comment cleanup, and CI debugging as separate phases. Do them in this order:
  1. finish the merge
  2. validate the merged code locally
  3. commit and push the validated merge result
  4. only then inspect PR comments and CI
- Do not start resolving GitHub review threads until the merge result is committed or the merge is aborted

When resolving conflicted files:

- Prefer current `dev` behavior outside the active Linear item's scope
- Reapply only the active slice's intended behavior on top of `dev`
- If a conflicted file is outside the active slice and the branch should not own behavior there, take `dev`
- If a conflicted file is inside the active slice, preserve the slice behavior and update it to fit current `dev` interfaces
- Do not rewrite unrelated tests just to make a merge easier; only update tests when interfaces, fixtures, or schemas changed and the old test is no longer valid

When validating a merge:

- Use a fresh branch-local server/port when E2E is needed; do not trust stale dev servers on reused ports
- Sync local schema/state before blaming product code for State API or Prisma-backed test failures
- When using a branch-local `next dev` server for E2E or State API validation, explicitly run the repo's schema sync command first (for example `pnpm prisma db push --accept-data-loss` when that is the repo convention) so the local runtime DB matches the merged schema
- Validate the exact surfaces touched by the merge, especially any files that conflicted
- If Prisma-backed tests or E2E fail, prefer the repo's actual documented scripts plus explicit shell setup (for example `source ~/.nvm/nvm.sh && nvm use <version>`) over stale helper wrappers or assumed script paths
- Do not assume helper scripts mentioned in old handoffs or other skills exist in the current repo; verify the actual repo commands before using them

When reconciling GitHub state after a merge:

- Compare four states explicitly before acting on failures:
  - local branch head
  - remote branch head
  - `origin/dev`
  - GitHub PR merge ref / latest required-check run
- Do not chase stale failures. Inspect the latest run tied to the current pushed head before changing code
- Use `gh-fix-ci` for failing-check inspection and log collection; do not improvise a separate CI-debugging workflow
- Resolve outdated review threads after verifying the current pushed code, not before
- If the remote branch advanced while you were working, merge the remote branch tip into your local branch rather than force-pushing by default

The goal is to minimize time spent on stale signals. Always prove whether the problem is:

- a real merge conflict
- an unfinished merge state
- a stale CI run
- a stale review thread
- or a real regression introduced by the merge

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

## 7) Push after every validated atomic commit

After each successful atomic commit:

- push the branch to the remote
- prefer normal pushes
- avoid force-push unless the branch is solely owned by the agent, force-push is safe, and the repo workflow allows it

This preserves progress and keeps the active Linear item's branch reviewable.

---

## 8) Keep Linear aligned with the active Linear item

If Linear tooling is available, keep Linear synchronized with the active Linear item.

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

When every active-item requirement has implementation and local validation evidence:

- open a pull request from that active Linear item's branch
- follow repo rules for title, description, labels, linked issues, screenshots, checklists, and draft vs ready state
- use the repo's PR template if one exists
- link the PR to the parent Linear ticket and active subtask when subtasks exist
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

## 11) Inspect PR CI with `gh-fix-ci`

After opening the PR, and whenever CI must be reinspected, load `gh-fix-ci` for check discovery, log collection, and external-provider boundaries. For this delivery workflow, the authorization and stopping rules in this section take precedence over `gh-fix-ci`'s generic requirement to obtain approval before every implementation.

1. Run `gh auth status` in the worktree. If authentication is unavailable, report the blocker and record it in the handoff.
2. Resolve the PR and current pushed head with `gh pr view --json number,url,headRefName,headRefOid,baseRefName`.
3. Confirm that the local and remote branch heads match the PR head before attributing a failure to current code.
4. Prefer the bundled inspector:
   - `python3 "<gh-fix-ci-skill-path>/scripts/inspect_pr_checks.py" --repo "." --pr "<number-or-url>" --json`
   - A non-zero exit is expected while failures remain; preserve and summarize its output.
   - Use the manual fallback documented in `gh-fix-ci` only when the script is unavailable or cannot retrieve logs.
5. For each GitHub Actions failure, report the check name, run URL, concise failure snippet, and whether logs were missing or incomplete.
6. For Buildkite or any other non-GitHub Actions provider, report only the check name and details URL. Do not inspect that provider.
7. Distinguish passing, pending, skipped, and failing checks. Never describe pending CI as green.

If relevant GitHub Actions checks are pending, perform one bounded settlement window for that pushed head:

- use a user- or repo-defined bound when present; otherwise cap the total wait at 15 minutes
- poll check status no more frequently than once per 60 seconds and keep the user informed during the wait
- inspect the same pushed head once more when the window ends or the relevant checks reach a terminal state
- if checks are still pending, record them as pending and continue to handoff; do not keep monitoring unless the user explicitly asks

If a GitHub Actions check fails:

- classify it as a deterministic regression caused by the current change, an infrastructure or flaky failure, an external-provider failure, or an out-of-scope defect
- for deterministic regressions wholly inside the active item's already-authorized scope, draft a concise log-grounded plan and implement one CI repair checkpoint without seeking additional approval
- rerun the direct and affected local validation, commit and push the repair, then inspect the new PR head once; one bounded settlement window is allowed for that new head
- do not begin a second automatic CI repair checkpoint. Request explicit approval for a second CI-driven repair or any fix that expands ticket scope, changes an unrelated public contract, adds a dependency, modifies CI or test policy, or touches an unrelated area
- report and defer infrastructure-only, flaky, external-provider-owned, and out-of-scope failures instead of changing product code to satisfy them

The bounded settlement and single repair checkpoint are stopping conditions, not a requirement to drive every PR to green.

---

## 12) Create or update the handoff after the bounded CI assessment

After opening the PR and completing the bounded CI assessment, create or update the repo's handoff document. If an automatic or approved CI repair is later pushed, update the handoff again with the new head and result.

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

After the PR is opened, the bounded CI assessment and optional single in-scope repair checkpoint are complete, and the handoff is updated:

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
