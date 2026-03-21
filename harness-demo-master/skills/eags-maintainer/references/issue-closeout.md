# Issue Closeout

## Closeout Policy

- Close an issue only after the PR targeting the default branch has successfully merged.
- Do not close an issue when auto-merge is still pending. Wait for the merge event, then close.
- Keep the issue comment short and factual: shipped change, validation run, and merged PR number.

## Comment Template

Use this pattern when the issue should remain open briefly after PR creation and validation:

```bash
gh issue comment <issue_number> --body "Ready for review.

Summary:
- <one-line behavior change>

Validation:
- cargo fmt --all -- --check
- <targeted test commands>
"
```

## Close Template

Use this pattern after the PR has merged:

```bash
gh issue close <issue_number> --comment "Completed and merged via PR #<pr_number>.

Validation:
- cargo fmt --all -- --check
- <targeted test commands>
"
```

## Notes

- Replace placeholders with exact commands actually run. Do not claim coverage you did not execute.
- If validation or merge is blocked, post a status comment instead of closing the issue.
- If the issue was completed under an explicit exception from the user, say that clearly in the final comment.
