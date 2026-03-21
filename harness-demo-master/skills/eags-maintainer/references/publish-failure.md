# Delivery Failure

## Hard Stop Rule

- Any failure in validation, release note preparation, PR creation, merge, tag alignment, or push is a stop condition.
- Do not close the issue.
- Do not start the next issue.
- Do not silently change scope just to force a close.

## Failure Handling Sequence

1. Capture the exact failing command and the exact error.
2. Determine which phase failed:
   - before PR creation
   - during validation
   - during PR create/merge
   - after merge, during tag or push
3. Preserve the repository state needed for recovery:
   - keep modified release notes
   - keep version changes
   - avoid unrelated cleanup that obscures the failure
4. Post a short status comment on the issue describing:
   - which delivery step failed
   - whether PR/merge completed
   - what is blocked next
5. Stop and resolve the release state before continuing the loop.

## Special Cases

### Validation Failure

- Keep the issue open.
- Fix build/test/docs consistency first.
- Do not create or push a release tag.

### PR Create or Merge Failure

- Do not retry blindly.
- First determine whether the branch, checks, or permission model is blocking progress.
- If merge state is ambiguous, treat delivery as incomplete until the repository state is confirmed.

### Post-Merge Tag or Push Failure

- Treat the issue as not fully finalized until tag/push consistency is restored.
- Keep the issue open until the git tag, branch push, and issue closeout record are made consistent.
- Fix repository metadata drift before moving on.

## Status Comment Pattern

Use a factual blocker comment when the issue cannot be closed:

```bash
gh issue comment <issue_number> --body "Delivery blocked.

Failed step:
- <exact failing command>

Current state:
- PR merged: <yes/no/unknown>
- next action: <specific unblock step>
"
```
