# Validation and Release

## Fast Iteration Checks

- Format the workspace: `cargo fmt --all`
- Run targeted tests first:
  - `cargo test <test_name_or_filter>`
  - `cargo test --workspace`

Use the narrowest command that proves the issue is fixed before moving to broader validation.

## Pre-PR Baseline

Run these before opening a PR:

```bash
cargo fmt --all -- --check
cargo build --workspace --all-targets
cargo test --workspace
```

## CI-Aligned Regression Commands

Run these when the changed issue touches the matching subsystem:

- API contract changes:

```bash
cargo test --workspace
```

- Security-sensitive behavior:

```bash
cargo test --workspace
```

- Config, deployment, or runbook changes:

```bash
cargo test --workspace
```

For docs-impacting changes, also confirm updates in the affected docs files under:

- `docs/specs/`
- `docs/domains/`
- `docs/runbooks/`

## Release Sequence

1. Choose the next version with `references/versioning-policy.md`.
2. Update and confirm `version` in `Cargo.toml` (only when a formal release is requested).
3. Confirm the worktree is intentional and clean enough for a release.
4. Run final validation:

```bash
cargo fmt --all -- --check
cargo test --workspace
```

5. If a versioned release is required, create a tag:

```bash
git tag -a "v<version>" -m "release v<version>"
```

6. Push the branch (and tag if created).
7. Determine the repository default branch and open a PR targeting it:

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

8. Enable auto-merge so the PR merges automatically once required checks pass:

```bash
gh pr merge --auto --squash
```

> If the repository does not have auto-merge enabled, run `gh pr merge --squash` manually after review.

Close the issue only after the PR has merged. Document the PR number in the final issue comment.

## Safety Rules

- If a required service, token, or network path is unavailable, stop and report the missing prerequisite.
- Never claim an issue is complete until validation has passed and merge is confirmed.
