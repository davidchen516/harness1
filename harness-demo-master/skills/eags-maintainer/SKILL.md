---
name: eags-maintainer
description: Maintain the EAGS repository with an issue-driven workflow. Use when Codex should pick up a GitHub issue, implement scoped changes, validate with Rust and docs checks, open/merge a PR, and close the issue with clear status updates.
---

# EAGS Maintainer

## Overview

Run EAGS as a tight maintenance loop: select the active GitHub issue, implement only the issue-sized change, validate the workspace, and then close the issue after merge.
Keep repository state, issue scope, and validation evidence aligned. Treat each issue as one deliverable milestone unless the user says otherwise.

## Workflow

### 1. Sync Issue Context

- Start each issue with the `preflight` and `issue selection` command groups in [command-checklist.md](references/command-checklist.md).
- Check branch and worktree state with `git status --short --branch` before changing anything.
- Verify GitHub access with `gh auth status` before relying on `gh issue` or `gh pr`.
- Use `gh issue list --state open --limit 20` to find the next candidate issue.
- Apply the selection order in [issue-selection.md](references/issue-selection.md) before choosing which issue to work on.
- Use `gh issue view <number>` to read the active issue. Treat the issue body, labels, and comments as the source of truth for scope.
- As soon as the issue is selected as the active work item, record the `in progress` state using [issue-state-machine.md](references/issue-state-machine.md).

### 2. Plan the Smallest Releasable Change

- Run the `planning` command group in [command-checklist.md](references/command-checklist.md) before editing files.
- Restate the issue in concrete engineering terms before editing code.
- Classify the issue with [issue-test-matrix.md](references/issue-test-matrix.md) before choosing the validation scope and version default.
- Read only the modules touched by the issue first. Use `rg` to find symbols and call sites quickly.
- Create or use an issue-specific branch such as `codex/issue-<number>-<slug>` when a new branch is needed.
- Inspect [project-map.md](references/project-map.md) if you need the high-value files and workspace layout.
- If the issue changes public API, behavior, or docs contracts, inspect `Cargo.toml` and relevant files in `docs/specs/`.

### 3. Implement Narrowly

- Use the `development loop` command group in [command-checklist.md](references/command-checklist.md) as the default edit/verify cycle.
- Change only what the issue requires. Avoid opportunistic refactors unless they unblock the issue directly.
- Keep API contracts and docs updates coherent.
- Preserve unrelated user changes already present in the worktree.

### 4. Validate Before PR

- Run the `pre-PR validation` command group in [command-checklist.md](references/command-checklist.md) in order.
- Apply the required test set from [issue-test-matrix.md](references/issue-test-matrix.md). Treat the mapped commands as the minimum validation floor for the chosen issue type.
- Start with `cargo fmt --all`.
- Run the most targeted tests that prove the change first.
- Before opening a PR, run the broader validation sequence in [validation-and-release.md](references/validation-and-release.md).
- If the change touches API contracts, deployment/configuration, or security behavior, run the matching CI-aligned regression commands from the reference file.
- If local services, secrets, or network access are missing, move the issue to `blocked`, state the exact validation gap, and do not claim full coverage.

### 5. Deliver Through PR

- Run the `delivery finalization` command group in [command-checklist.md](references/command-checklist.md) in order.
- Open and merge the PR only from an intentional state after validation passes.
- If the issue includes a formal release, choose the version bump with [versioning-policy.md](references/versioning-policy.md) before editing `Cargo.toml`.
- Start from the issue type default bump. Deviate only if the shipped impact is higher than the default mapping, and record the reason explicitly in the working notes or release note draft.
- Apply an intentional version bump only when release is explicitly in scope.
- Draft or update `RELEASE_v<version>.md` only when release notes are requested.
- Use the exact structure in [release-notes.md](references/release-notes.md) so version, shipped change summary, and validation evidence stay consistent.
- Use the exact delivery sequence in [validation-and-release.md](references/validation-and-release.md).
- If any delivery step fails, follow [publish-failure.md](references/publish-failure.md) exactly. Stop the loop, keep the issue open, and report the failure precisely.

### 6. Close the Issue and Loop

- Finish with the `delivery finalization` command group in [command-checklist.md](references/command-checklist.md).
- Push the branch and any release tag needed by the chosen workflow.
- Determine the repository default branch dynamically with `gh repo view --json defaultBranchRef -q .defaultBranchRef.name`.
- Open a PR targeting the default branch using `gh pr create`. The PR body must include `Closes #<number>`, a one-line behavior summary, and the validation commands run.
- Enable auto-merge with `gh pr merge --auto --squash` so the PR merges automatically once required checks pass. If auto-merge is not enabled on the repository, merge manually after review instead.
- Record the `ready for review` state comment on the issue before the PR merges.
- Close the issue only after the PR has successfully merged. If auto-merge is pending, leave the issue open until merge is confirmed.
- Leave a short closeout comment on the issue with the PR number that completed the merge.
- Return to `gh issue list --state open` and continue with the next issue.

## Operating Rules

- Do not close an issue if validation or merge is incomplete.
- Do not bump versions speculatively. Bump only as part of an intentional release and keep version, tag, release note, and issue closeout text consistent.
- Do not reuse stale release notes. Each shipped version should have a matching release note file when release notes are used.
- Do not assume `gh` authentication or network access. Verify each dependency before using it.
- Prefer narrow commands while iterating: `rg`, `cargo test <filter>`, and file-targeted reads.
- Do not move on to the next issue after a failed delivery step. Resolve the repository state first or leave the issue clearly blocked.
- Keep one explicit issue status visible while the issue is open: `in progress`, `blocked`, or `ready for review`.
- Treat the command checklist as the default execution contract. Deviate only when the issue scope clearly requires a narrower subset, and state that deviation explicitly.
- Treat the issue type as the default release class. If the final version bump differs from the issue type default, state the reason explicitly.
- Surface blocked steps immediately when the workflow needs secrets, external services, or explicit user approval.

## References

- Read [project-map.md](references/project-map.md) to orient yourself in this repository before large changes.
- Read [command-checklist.md](references/command-checklist.md) at the start of each issue and follow the relevant command groups in order.
- Read [issue-selection.md](references/issue-selection.md) before selecting the next issue from the open queue.
- Read [issue-state-machine.md](references/issue-state-machine.md) before changing issue status, posting blocker comments, or closing the issue.
- Read [issue-test-matrix.md](references/issue-test-matrix.md) before choosing validation commands.
- Read [versioning-policy.md](references/versioning-policy.md) before changing the repository version.
- Read [validation-and-release.md](references/validation-and-release.md) before broad validation, version bumps, or release finalization.
- Read [release-notes.md](references/release-notes.md) before drafting `RELEASE_v<version>.md`.
- Read [publish-failure.md](references/publish-failure.md) when any delivery step fails.
- Read [issue-closeout.md](references/issue-closeout.md) before posting the final issue comment or closing the issue.
