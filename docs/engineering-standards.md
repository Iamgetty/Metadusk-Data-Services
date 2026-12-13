# Engineering standards

## Code and dependencies
Use supported runtime versions and reproducible dependency locks. Enable strict typing where available and runtime validation at trust boundaries. Keep modules cohesive and interfaces explicit. Automate formatting, linting and static analysis. Document public APIs, configuration and operational behaviour. Never commit secrets, credentials, personal/customer data or local environment files.

## Testing
Use proportionate unit, component/integration, API contract, migration/schema, critical end-to-end, security, performance/capacity and recovery tests. Test authorization, tenant isolation, idempotency, retries, failure paths and deletion. Use synthetic or approved masked data. Coverage is a signal, not proof of quality.

## API and schema evolution
Define authentication, authorization, pagination, filtering, rate limits, idempotency, error formats and deprecation. Prefer backward-compatible expand/migrate/contract changes. Review migrations for reversibility, large-table safety, clean-database tests and upgrade-path tests.

## Git and review
Use short-lived branches, descriptive commits and PRs describing problem, scope, risks, test evidence, rollout and rollback. Review correctness, security, privacy, operability and documentation. No secrets or direct production edits.

## CI/CD and releases
Run formatting, lint, type checks, tests, dependency/secret scans, SAST, licence/SBOM checks and infrastructure validation as applicable. Build immutable artefacts once and promote the same digest. Require production promotion approval, release notes, provenance and rollback/forward-fix strategy. Feature flags require owner, expiry and cleanup issue.
