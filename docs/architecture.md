# Architecture standard

## Principles
- Explicit domain boundaries and one accountable technical owner per deployable service.
- Prefer cohesive modular systems; split into independently deployed services only for a measurable reason.
- Define versioned API/event contracts, compatibility, idempotency, pagination, rate limits and error semantics.
- Separate control plane, data plane and administrative access where security or availability differs.
- Design for regional failure, dependency failure, overload, backpressure, retries and graceful degradation.
- Treat security, privacy, accessibility, observability, resilience and cost as design requirements.
- Put provider-specific integrations behind adapters where portability is required and tested.

## Logical layers
1. Experience and integration: applications, SDKs, partner integrations and public APIs.
2. Identity and policy: integrate with approved Metadusk identity/authentication capabilities; avoid shadow identity stores.
3. Domain capabilities: catalogue services and product-specific application logic.
4. Data and messaging: owned databases, object storage, queues, streams and caches.
5. Platform: compute, network, secrets, CI/CD and observability supplied by approved group or external platforms.
6. Assurance: policy enforcement, audit evidence, security monitoring and recovery.

## Mandatory design artefacts
Production-bound components require context/container and data-flow diagrams, trust boundaries, threat model, interface specification, dependency map, failure-mode analysis, deployment topology, SLOs, capacity assumptions, cost model, backup/recovery design and ADRs for material choices.

## Integration rules
Use authenticated workload identity for service-to-service traffic; authorize every operation; enforce tenant isolation at every layer; propagate trace IDs without leaking sensitive data; set bounded timeouts/retries with jitter; validate external responses; document residency and cross-border transfer constraints.

## Technology decisions
No language, framework, cloud vendor, database or broker is mandated by this document. Select against workload requirements and existing Metadusk platform standards. Record supported versions, rationale, alternatives, operational burden, cost and migration path in ADRs.
