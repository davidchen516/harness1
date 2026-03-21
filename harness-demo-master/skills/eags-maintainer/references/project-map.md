# Project Map

## Workspace Layout

- Root Rust package manifest: `Cargo.toml`
- Runtime entry point: `src/main.rs`
- Architecture and operational documentation: `docs/`
- Skill and maintainer references: `skills/`

## EAGS Navigation Entry Points

- Primary project navigation and governance baseline: `CLAUDE.md`
- Agent-facing repository map: `AGENTS.md`
- Top-level technical metadata: `Cargo.toml`

## Documentation Topology (`docs/`)

- Architecture views:
  - `docs/architecture/system-overview.md`
  - `docs/architecture/microservices-topology.md`
  - `docs/architecture/data-architecture.md`
  - `docs/architecture/security-architecture.md`
  - `docs/architecture/observability.md`
- Domain models and service responsibilities:
  - `docs/domains/asset-registry.md`
  - `docs/domains/governance-review.md`
  - `docs/domains/compliance-engine.md`
  - `docs/domains/lifecycle-mgmt.md`
  - `docs/domains/notification-hub.md`
- Execution and migration plans:
  - `docs/plans/roadmap.md`
  - `docs/plans/phase-1-mvp.md`
  - `docs/plans/phase-2-scale.md`
  - `docs/plans/migration-plan.md`
- Product and integration specs:
  - `docs/specs/api-spec.md`
  - `docs/specs/event-schema.md`
  - `docs/specs/auth-spec.md`
  - `docs/specs/integration-spec.md`
- Runbooks:
  - `docs/runbooks/local-dev-setup.md`
  - `docs/runbooks/deployment.md`
  - `docs/runbooks/incident-response.md`
  - `docs/runbooks/backup-recovery.md`

## Maintenance Heuristics

- Start changes by reading the matching `docs/domains/` document to confirm bounded context and ownership.
- For API behavior changes, update `docs/specs/api-spec.md` and verify backward compatibility expectations.
- For event contract changes, update `docs/specs/event-schema.md` and call out downstream impact.
- For production-facing changes, align steps with `docs/runbooks/deployment.md` and staging-first validation.
- Keep planning artifacts current in `docs/plans/` when introducing new services, phases, or migration scope.
