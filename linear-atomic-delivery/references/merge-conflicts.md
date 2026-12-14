# Merge and conflict procedure

For an existing PR, read its URL, `headRefName`, `headRefOid`, `baseRefName`, `baseRefOid`, `mergeable`, and `mergeStateStatus` with `gh pr view`. The PR URL identifies the target repository, which may be upstream from the head branch's remote. Use the Git remote for the target repository and fetch its `baseRefName`. Record the fetched tip before using another fetch. Confirm the PR metadata is current if the head or base moved.

Treat `mergeable: CONFLICTING` or `mergeStateStatus: DIRTY` as a signal to verify against the current PR head and fetched base. Ordinary divergence, a new base commit, or an out-of-date local ref is insufficient to start a merge. Keep any active validation run pinned to its source. Stop the run before changing the checkout if a confirmed conflict requires a merge.

Before editing any conflicted file, run:

```sh
git status --short --branch
git ls-files -u
git merge-base --is-ancestor "$base_tip" HEAD
git rev-list --left-right --count "HEAD...$base_tip"
```

Here `base_tip` is the fetched commit SHA for the actual base. Also check for a merge already in progress, even when there are no unmerged paths. Reconcile that merge with the active item before starting another one. Preserve user edits and ask before aborting work you do not own.

Once the conflict is verified, or the user explicitly requests an authorized base merge, treat it as its own checkpoint:

1. Merge the fetched base tip once. Preserve base-branch behavior outside the active item's scope. Adapt in-scope behavior to the base's current contracts. Update tests only where interfaces, fixtures, or schemas changed and existing expectations are obsolete.
2. Validate the merged surfaces, especially files that conflicted. For targeted E2E, use a branch-local server, the pinned runtime, and the repo's documented schema and state setup. Verify the database is disposable before using any data-loss option.
3. Commit and push the validated merge using the normal checkpoint rules. Restart affected validation from the beginning on the merged head if it was interrupted. Handle PR feedback and CI after the merge is settled and validated.
4. Reconcile local `HEAD`, the remote head, the fetched base, and the current PR head or merge-ref checks. If the remote head advanced, inspect the new work and preserve it through the repo's normal integration workflow. Use the [CI procedure](ci-assessment.md) for log collection. Act on outdated feedback only after checking the code currently pushed.
