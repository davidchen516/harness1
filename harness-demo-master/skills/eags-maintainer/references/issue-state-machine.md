# Issue State Machine

## States

Use this open-issue state flow:

`todo -> in progress -> blocked -> in progress -> ready for review -> closed`

Notes:

- `blocked` is temporary. Return to `in progress` once the blocker is cleared.
- `ready for review` means implementation and validation are complete and the issue is waiting for PR review or merge.
- `closed` is the terminal state and should happen only after merge success or explicit user override.

## Representation Rule

- Prefer a dedicated status label if the repository already has one, for example:
  - `status:todo`
  - `status:in-progress`
  - `status:blocked`
  - `status:ready-for-review`
- If those labels do not exist, do not stop to create them. Use issue comments as the canonical state record.
- If labels exist, keep only one status label at a time.

## Transition Rules

### Move to `in progress`

Do this immediately after choosing the issue as the active work item.

```bash
gh issue comment <issue_number> --body "Status: in progress

Plan:
- <one-line implementation target>
"
```

### Move to `blocked`

Do this when validation, delivery, or implementation is blocked by a missing prerequisite.

```bash
gh issue comment <issue_number> --body "Status: blocked

Blocker:
- <exact dependency, secret, service, or decision that is missing>

Next step:
- <specific unblock action>
"
```

### Move from `blocked` back to `in progress`

Do this once the blocker is cleared and active work resumes.

```bash
gh issue comment <issue_number> --body "Status: in progress

Blocker cleared:
- <what changed>
"
```

### Move to `ready for review`

Do this after required validation commands pass and before the issue is closed.

```bash
gh issue comment <issue_number> --body "Status: ready for review

Validation:
- cargo fmt --all -- --check
- <targeted test command(s)>
"
```

### Move to `closed`

Use the closeout command in `references/issue-closeout.md`. Do not close directly from `todo` or `blocked`.

## Practical Rule

- If labels are available, update the label and post the matching comment.
- If labels are not available, the comment alone is sufficient.
- Every status comment should be factual, short, and based only on work actually completed.
