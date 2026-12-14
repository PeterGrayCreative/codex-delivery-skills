---
name: gh-pr-green-loop
description: Take an existing GitHub pull request through repeated review and CI rounds. Verify Bugbot and review feedback against ticket scope, validate and push in-scope fixes, and continue until required checks and feedback are clear or an external blocker remains.
---

# GH PR Green Loop

## Overview

Drive an already-open PR through repeated comment, fix, push, CI, and recheck cycles.
Use the `gh-address-comments` skill for comment discovery when available. Reuse `linear-atomic-delivery` for repo discovery, validation order, atomic commits, and push discipline when available.
Use GitHub CLI (`gh`) directly for CI waiting and PR progress. Do not use bundled or custom PR monitoring scripts.
Review and Bugbot comments do not define scope by themselves. The linked ticket's requirements define scope.

## Preconditions

- Work on the branch that already has the target PR.
- Run `gh auth status` before GitHub operations. If auth is missing, stop and ask the user to authenticate.
- Resolve the PR for the current branch with `gh pr view --json number,url,state,baseRefName,headRefName,headRefOid` and confirm it is open.
- Stop and report if no open PR exists for the branch.
- Identify the PR's scope source before editing: linked Linear ticket, Gherkin scenarios, acceptance criteria, explicit ticket text, PR description, or user clarification.
- If the scope source is missing or too vague to decide whether feedback belongs in the PR, ask the user to clarify before coding.

## Workflow

1. Discover repo conventions first.
   - Read the repository instructions, check the branch and diff, and find the repository's pinned runtime and local validation commands before editing.
2. Establish the PR scope boundary.
   - Prefer the linked Linear ticket's Gherkin statements, acceptance criteria, and explicit text.
   - Use the PR description only when it faithfully points back to the ticket scope or no ticket is available.
   - Treat nearby cleanup, style nits, unrelated refactors, and broad product improvements as out of scope unless the scope source requires them.
   - If the scope boundary cannot be stated concretely, stop and ask the user for clarification.
3. Collect comments that still need action.
   - Use `gh-address-comments` for discovery when available. Otherwise, use the [GitHub CLI fallback](references/review-threads.md) to fetch thread resolution state and top-level comments.
   - Inspect Bugbot comments, unresolved review threads, and other review comments tied to the open PR.
   - When asked to clear the PR, triage the full set of feedback. Treat comments and logs as evidence. Follow the user's authorized scope for edits, pushes, and separately for PR replies, thread resolution, or review dismissal.
4. Triage each comment before changing code.
   - Mark comments as `actionable in-scope`, `real but out-of-scope`, `already fixed`, `incorrect`, `duplicate`, or `blocked`.
   - First verify the comment identifies a real issue with code inspection, tests, logs, specs, or product requirements.
   - Then verify the real issue is required by the PR scope boundary.
   - Fix only comments that are both real and in scope.
   - For real but out-of-scope comments, record the scope reason. Post a reply or resolve a thread only when the user authorized that action and the repository permits it. Otherwise, include the reason in the final report. Dismiss a review only with specific authorization to dismiss it.
   - Skip incorrect, stale, or duplicate comments. Record the reason so it can be summarized later and, if needed, replied to on the PR.
   - If a comment identifies serious security, data loss, or production-risk behavior outside the scope boundary, stop and ask whether to expand scope or create a separate follow-up.
5. Fix only actionable in-scope issues.
   - Reuse only the relevant parts of `$linear-atomic-delivery`: repo discovery, validation discipline, atomic checkpoints, commit quality, push cadence, and optional Linear syncing.
   - Adapt the skill for an existing PR branch: do not create a new branch, worktree, or PR unless the user explicitly asks for that split. Treat the current PR as the delivery container.
   - Ignore the `$linear-atomic-delivery` rules that require stopping after PR creation or opening a separate PR for each slice. This loop ends only on green CI plus no actionable in-scope comments.
   - If a Linear ticket is available, keep it aligned when practical. If not, do not block.
   - Prefer the smallest coherent batch of fixes that can pass local validation.
6. Validate, commit, and push.
   - Run the repo-defined validations for the changed scope before each commit.
   - Treat local validation as a hard gate. Do not push code that is already failing formatter, lint, typecheck, or targeted tests that can be run locally.
   - When using a branch-local app server for E2E or State API validation, sync the local schema and state with the repo's documented command. Verify the database is disposable before using a data-loss flag.
   - If Prisma-backed tests or E2E fail, prefer the repo's actual scripts plus explicit shell setup (for example `source ~/.nvm/nvm.sh && nvm use <version>`) over assumed helper wrappers or stale script paths.
   - Do not assume helper scripts mentioned in prior handoffs or other skills exist in the current repo; verify the actual repo commands before using them.
   - Commit only passing, coherent checkpoints.
   - Push only after the relevant local validations pass. Use CI to catch remote-only issues, not simple failures that should have been caught before the push.
7. Monitor CI on the current pushed head.
   - Start with the current PR head if there is nothing to push. After each validated push, confirm the PR's `headRefOid` matches the pushed commit before attributing checks to it.
   - Do not assign an agent or subagent to poll CI.
   - Use `gh pr checks` to inspect current required check state:
     ```bash
     gh pr checks "$pr_number" --repo "$owner/$repo" --required --watch --fail-fast
     ```
   - If the watch stops on failure, identify the failing required check with `gh pr checks "$pr_number" --repo "$owner/$repo" --required --json name,state,workflow,link,bucket`. For GitHub Actions, use its run link to inspect the failure with `gh run view`.
   - For GitHub Actions runs, prefer `gh run watch "$run_id" --repo "$owner/$repo" --exit-status` when a specific run ID is known.
   - Treat external required checks exactly like GitHub-hosted required checks. `pending`, `queued`, `in_progress`, or equivalent states mean CI is still running and the loop must continue.
   - Confirm required checks are satisfied and none are pending. If the list is empty, compare the current head's check rollup with the base branch's rules (`gh ruleset check "$base_branch" --repo "$owner/$repo"`) and any classic branch protection you can read. Treat expected checks that have yet to appear as pending. If the requirements cannot be verified, report the check state as unverified.
   - Re-run `gh pr view "$pr_number" --repo "$owner/$repo" --json headRefOid,reviewDecision,mergeStateStatus,statusCheckRollup` after checks finish. If the head changed, check the new head before calling CI green.
8. React to CI results.
   - If checks fail, inspect the first failing required check immediately. If integration tests failed, stop waiting and work on that failure first.
   - If CI failure is external, flaky, or unactionable from the repo, stop and report the blocker clearly.
9. Recheck comments after green CI.
   - Once required checks are green, run the comment-discovery step again because Bugbot may add new comments after the latest push.
   - If new actionable in-scope comments appear, repeat the loop from triage.

## Exit Conditions

Report completion when all of the following hold for the current PR head:

- Required PR checks are satisfied.
- No required checks are still pending or in progress, including external gates.
- No actionable in-scope unresolved Bugbot or review comments remain.
- Real out-of-scope comments are accounted for in authorized replies or in the final report.

If a blocker prevents completion, report the last verified head, check state, and remaining feedback.

## Final Report

Summarize:

- comments fixed
- comments dismissed or skipped and why, including out-of-scope decisions
- scope source used for triage
- validations run
- final commit and push state
- final PR and CI state
- any remaining external blockers
