# Governance and decision rights

## Corporate and division accountability
Metadusk is corporate product owner. The division is accountable for assigned technical capabilities and operational delivery. Named product, technical, security, privacy, finance and service owners must be recorded before production.

## Decision rights
- Corporate portfolio authority: portfolio membership, product strategy, naming and material portfolio changes.
- Division leadership: capacity, technical ownership and service operations.
- Product lead: outcomes, roadmap, customer requirements and lifecycle recommendations.
- Architecture authority: cross-domain boundaries, platform choices, resilience and integration.
- Security authority: security controls and delegated risk acceptance.
- Privacy/legal/compliance: personal data, contractual, regulatory and jurisdictional assessment.
- Service owner: SLOs, runbooks, capacity, incident response and operational readiness.
- Repository maintainers: review and release controls; repo access does not confer product ownership.

## Mandatory governance
Material architecture changes require an ADR stating context, decision, alternatives, consequences, owner and review date. Public API, schema, identity, cryptography, tenancy or regional-processing changes require impact review. Production changes require peer review, automated checks, traceable artefacts and rollback/mitigation plans. Exceptions record scope, risk, compensating controls, approver, expiry and remediation issue. Track third-party terms, licences, data processing agreements and vendor exit plans.

Use protected default branches, pull requests, required status checks and least privilege. Configure CODEOWNERS only with verified owners; do not invent names or approval counts. This repository does not create legal incorporation, shareholding, IP assignment or certification.
