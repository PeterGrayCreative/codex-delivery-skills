# PR review discovery with GitHub CLI

Use this read-only fallback when `gh-address-comments` is unavailable or does not return thread resolution state. Set `owner`, `repo`, and `pr_number` from the target PR URL. Use the PR's GitHub host if it differs from `github.com`.

```sh
gh api graphql --paginate \
  -f owner="$owner" -f repo="$repo" -F number="$pr_number" \
  -f query='query($owner: String!, $repo: String!, $number: Int!, $endCursor: String) {
    repository(owner: $owner, name: $repo) {
      pullRequest(number: $number) {
        reviewThreads(first: 50, after: $endCursor) {
          pageInfo { hasNextPage endCursor }
          nodes {
            id isResolved isOutdated path line originalLine
            comments(first: 10) {
              totalCount
              nodes { author { login } body url }
            }
          }
        }
      }
    }
  }'

gh api --paginate "repos/$owner/$repo/issues/$pr_number/comments?per_page=100"
gh api --paginate "repos/$owner/$repo/pulls/$pr_number/reviews?per_page=100"
```

If a thread has more than 10 comments, fetch its full conversation by ID before triage:

```sh
gh api graphql --paginate -f thread="$thread_id" \
  -f query='query($thread: ID!, $endCursor: String) {
    node(id: $thread) {
      ... on PullRequestReviewThread {
        comments(first: 100, after: $endCursor) {
          pageInfo { hasNextPage endCursor }
          nodes { author { login } body url }
        }
      }
    }
  }'
```

Use `isResolved` to identify open threads. `isOutdated` means the inline location moved, so verify the underlying claim against the current code. Include top-level bot comments and review summaries in triage and use comment URLs to identify duplicates. Treat authentication, GraphQL errors, and missing pages as incomplete discovery.

See the [GitHub CLI API manual](https://cli.github.com/manual/gh_api) for host selection and pagination.
