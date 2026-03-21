# Command Checklist

## Rule

- Use these command groups as the default order of operations for every issue.
- Run the full group unless the issue clearly does not require a step.
- If you skip a command, say why in the working notes or issue comment.

## 1. Preflight

Run these before selecting work:

```bash
git status --short --branch
gh auth status
gh issue list --state open --limit 20
```

## 2. Issue Selection

Run these while choosing the active issue:

```bash
gh issue view <issue_number>
```

Then post the `in progress` state comment from `references/issue-state-machine.md`.

## 3. Planning

Run these before editing code:

```bash
rg -n "<symbol_or_keyword>" src docs skills
git branch --show-current
```

Then classify the issue with `references/issue-test-matrix.md` so the later validation scope is fixed before coding.
This same issue type also sets the default version bump in `references/versioning-policy.md` when a version bump is requested.

If a new issue branch is needed, create or switch to it before editing.

## 4. Development Loop

Use this as the default inner loop:

```bash
cargo fmt --all
cargo test --workspace
```

Repeat the loop after meaningful code changes until the targeted fix or feature is stable.

## 5. Pre-PR Validation

Run these in order before opening a PR:

```bash
cargo fmt --all -- --check
cargo build --workspace --all-targets
cargo test --workspace
```

After the baseline, run the additional required commands from `references/issue-test-matrix.md` for the chosen issue type. Then add any subsystem-specific regression commands from `references/validation-and-release.md`.

## 6. Delivery Finalization

Run these after validation passes:

```bash
git push
```

Post the `ready for review` status comment while the PR is pending review/merge:

```bash
gh issue comment <issue_number> --body "Status: ready for review

Validation:
- cargo fmt --all -- --check
- <targeted test command(s)>
"
```

Determine the repository default branch, then open a PR targeting it:

```bash
DEFAULT_BRANCH=$(gh repo view --json defaultBranchRef -q .defaultBranchRef.name)

gh pr create \
  --base "$DEFAULT_BRANCH" \
  --title "fix: <one-line issue title> (#<issue_number>)" \
  --body "Closes #<issue_number>

## Summary
<one-line behavior change>

## Validation
- \`cargo fmt --all -- --check\`
- \`<targeted test command>\`
- \`cargo test --workspace\`"
```

Enable auto-merge so the PR merges automatically once branch-protection checks pass:

```bash
gh pr merge --auto --squash
```

> **Note:** `--auto` requires the repository to have auto-merge enabled and any required status checks configured. If the command fails with "auto-merge is not allowed", run `gh pr merge --squash` manually after review instead.

Close the issue only **after** the PR has merged:

```bash
gh issue close <issue_number> --comment "Completed and merged via PR #<pr_number>."
```

## 7. Failure Path

If any command in the delivery path fails:

- Stop the checklist immediately.
- Follow `references/publish-failure.md`.
- Do not continue into later command groups.
