# Metadusk Data Services — Service Monorepo

Boundary for deployable internal/customer-facing service components: APIs, workers, processing components, adapters and service infrastructure. See [division catalogue](../docs/catalogue.md).

Suggested layout:
- services/<service-id>/ — independently owned service source and tests.
- libs/<library-id>/ — shared libraries with maintainers and compatibility policy.
- contracts/<domain>/ — OpenAPI, AsyncAPI, protobuf or equivalent contracts.
- infra/<platform-or-environment>/ — reviewed infrastructure-as-code.
- ops/runbooks/ — procedures and recovery.
- tests/contract/ and tests/integration/ — cross-component tests.
- docs/adr/ — service-specific decisions.

Do not create placeholder deployables. Each service needs owner, purpose, interface, data classification, dependencies, deployment and support plan. A service manifest must record ID, owner, lifecycle, runtime, interfaces, stores, dependencies, SLOs, health checks, security classification, deployment and runbook. A component is independently deployable only when release, configuration, health, rollback and operational ownership are independent.
