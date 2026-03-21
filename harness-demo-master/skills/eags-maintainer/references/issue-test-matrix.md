# Issue Test Matrix

## Rule

- Classify every issue into exactly one primary type before coding.
- Run the mapped commands for that type as the minimum validation floor.
- If an issue touches multiple areas, choose the highest-risk type or run the union of required commands.

## Types

Use one of these primary types:

- `docs`
- `bugfix`
- `feature`
- `api-contract`
- `infra-config`
- `security`

## Required Validation by Type

### `docs`

Use for documentation-only changes in `docs/` or skill references that do not change runtime logic.
Default version bump: `patch`

Required commands:

```bash
cargo fmt --all -- --check
```

### `bugfix`

Use for backward-compatible behavior fixes in existing code.
Default version bump: `patch`

Required commands:

```bash
cargo fmt --all -- --check
cargo test --workspace
cargo build --workspace --all-targets
```

### `feature`

Use for new backward-compatible user-facing capability, API surface, or workflow.
Default version bump: `minor`

Required commands:

```bash
cargo fmt --all -- --check
cargo test --workspace
cargo build --workspace --all-targets
```

### `api-contract`

Use for API schema/contract updates, request and response model changes, or endpoint behavior updates.
Default version bump: `patch` unless the issue also adds a new backward-compatible capability, in which case escalate to `minor`

Required commands:

```bash
cargo fmt --all -- --check
cargo test --workspace
cargo build --workspace --all-targets
```

In addition, confirm the affected docs are updated:

- `docs/specs/api-spec.md`
- `docs/specs/auth-spec.md` (if auth behavior changed)
- `docs/specs/integration-spec.md` (if external integration changed)

### `infra-config`

Use for environment/configuration updates, deployment workflow changes, or runbook-affecting changes.
Default version bump: `patch` unless the issue adds a new user-facing configuration capability, in which case escalate to `minor`

Required commands:

```bash
cargo fmt --all -- --check
cargo test --workspace
cargo build --workspace --all-targets
```

In addition, confirm runbook alignment:

- `docs/runbooks/local-dev-setup.md`
- `docs/runbooks/deployment.md`

### `security`

Use for auth, permission checks, secret handling, or security-sensitive API behavior.
Default version bump: `patch` unless the issue adds a new backward-compatible security feature exposed to users, in which case escalate to `minor`

Required commands:

```bash
cargo fmt --all -- --check
cargo test --workspace
cargo build --workspace --all-targets
```

## Escalation Rule

- If the issue classification is unclear, do not guess silently. State the ambiguity and choose the safer, higher-risk test set.
- If a required command cannot run because of missing services or credentials, mark the issue `blocked` and record the exact gap.
- If the shipped impact requires a higher version bump than the type default, keep the issue type for testing but use the higher bump and record the reason.
