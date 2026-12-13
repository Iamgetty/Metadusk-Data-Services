# ADR-0001: Service and product monorepo boundaries

- Status: Accepted as repository organization policy
- Decision date: 2026-12-13
- Decision owners: corporate architecture authority and Metadusk Data Services leadership; named individuals remain to be assigned.

## Context
The division requires a clear separation between reusable operational service capabilities and customer-facing products while keeping division governance discoverable.

## Decision
Maintain service-monorepo/ for deployable services, workers, APIs, adapters and service infrastructure; maintain product-monorepo/ for product applications, product-specific API composition, SDKs and product experience. Keep shared architecture and governance in docs/. Metadusk retains corporate product ownership.

## Consequences
The separation clarifies lifecycle, ownership and release responsibilities. Cross-cutting libraries require explicit ownership and dependency policy. Products may consume services from other divisions through documented contracts. Directory roots are organizational structure, not evidence that any workload has been implemented.
