# Metadusk Data Services — Product Monorepo

Boundary for product-specific customer experiences and applications listed in [the division catalogue](../docs/catalogue.md). Metadusk remains corporate product owner.

Suggested layout:
- products/<product-id>/apps/ — web/mobile applications.
- products/<product-id>/api/ — product API composition/BFF only where justified.
- products/<product-id>/sdk/ — supported customer/developer SDKs.
- products/<product-id>/docs/ — requirements, user journeys and customer-facing technical docs.
- products/<product-id>/tests/ — acceptance and end-to-end tests.
- shared/ui/ and shared/config/ — only genuinely reusable, maintained product-layer assets.

Keep shared backend capabilities in service-monorepo or an explicitly owned group platform. Never expose service credentials to clients. Product authorization, tenant boundaries, privacy, consent, accessibility, support and lifecycle requirements must be explicit. Create a product directory only after corporate portfolio approval, product lead assignment, scope, target users, architecture and security/privacy review. Approval alone is not launch approval.
