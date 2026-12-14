# Bounded CI assessment

1. Confirm access with `gh auth status`. Resolve the PR and commit with `gh pr view --json number,url,headRefName,headRefOid,baseRefName`. Compare the PR's `headRefOid` with the local and remote branch tips before attributing CI to the delivered commit. If the head changes, record the change and distinguish the checks for each head.
2. Use the `gh-fix-ci` inspector for gathering evidence when available. Run `python3 "<gh-fix-ci-skill-path>/scripts/inspect_pr_checks.py" --repo . --pr "<number-or-url>" --json`. Retain its output even when the command exits nonzero. Use the stopping and repair rules in this skill for any follow-up.
3. If the helper is unavailable or cannot retrieve the necessary evidence, use `gh pr checks` and inspect GitHub Actions logs with `gh run view`. Set `pr_url` to the PR URL and `repository` to its `owner/name`. Take `run_id` from the corresponding GitHub Actions check link. Use the GitHub host from that URL when working with GitHub Enterprise.

   ```sh
   gh pr checks "$pr_url" --json name,state,bucket,workflow,link
   gh run view "$run_id" --repo "$repository" --log-failed
   ```

4. Record the state of each relevant check, including pending or missing evidence. For failing GitHub Actions checks, include the check name, run URL, concise failure snippet, and any missing logs. For external providers, record the check name, reported state, and details URL. Leave provider-side investigation to its owner.

## Wait and repair bounds

- When relevant GitHub Actions checks are pending, use one settlement window for that pushed head. Default to 15 minutes unless the repo or user supplies a bound. Poll no more often than once per minute. Recheck when the checks settle or the window expires. Report checks still pending and continue to handoff.
- Classify failures as deterministic regressions from the current change, flaky or infrastructure failures, external-provider failures, or out-of-scope defects. Make one automatic repair checkpoint only for a deterministic regression wholly within the active item's authorized scope. Use log evidence to guide the fix, run direct and affected validation, then commit and push it if authorized. Assess the new head with its own settlement window.
- Report any additional repair needed, along with flaky, external, infrastructure, and out-of-scope failures. Expanded scope, new dependencies, unrelated contracts, and CI or test policy changes require separate authorization. Handoff ends the default workflow even when checks remain pending or blocked.
