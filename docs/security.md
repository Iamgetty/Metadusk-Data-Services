# Security, privacy and assurance

## Secure development baseline
Align the secure development lifecycle to NIST SSDF. Threat-model externally reachable services and systems handling sensitive data. Apply least privilege, separation of duties, short-lived credentials and workload identity. Store secrets only in approved secret managers. Encrypt data in transit and at rest using approved configurations; define key ownership, rotation, revocation and recovery. Validate untrusted input, use parameterized database access, encode output and defend against injection, SSRF, deserialization and request forgery. Enforce tenant isolation and authorization at API, service, storage and admin layers.

Maintain dependency inventories/SBOMs, licence checks, vulnerability scanning and patch SLAs. Log security events with access controls and retention; never log secrets or unnecessary personal data. Test security before production and after material changes.

## Privacy and data governance
Use group classifications: Public, Internal, Confidential and Restricted. For every data flow document purpose, lawful basis where applicable, data subjects, fields, source, recipients, location, retention, deletion, access, processors and cross-border transfers. Minimize collection and retention. Provide export, correction and deletion workflows where required; conduct privacy impact assessments when risk warrants.

## Release assurance
Require threat model, SBOM/dependency review, secret scan, SAST, tests, infrastructure policy checks, vulnerability disposition, access review and backup/restore evidence. High-severity unresolved findings block release unless formally accepted by an authorized approver with expiry and compensating controls.

## Incident response
Maintain escalation contacts, preserve evidence, contain affected identities/workloads, assess exposure, notify authorized corporate/legal/privacy stakeholders, meet applicable obligations and complete a blameless review. Coordinate public disclosure.
