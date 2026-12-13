# Operations and service management

## Production readiness gate
Do not call a capability production/operational until it has named service and on-call owners; approved architecture and threat model; tested deployment and rollback; live dashboards and actionable alerts; reviewed runbooks; agreed SLOs and support hours; capacity and cost limits; reviewed secrets/access; tested backups and restores; documented RTO/RPO; incident escalation; and customer support/status communications.

## Reliability
Define relevant SLIs/SLOs for availability, latency, correctness, freshness/throughput and durability. Monitor saturation, dependencies, queue lag, failed jobs, quality and regional health. Alerts must be actionable and link to runbooks. Use error budgets and release policies proportionate to impact.

## Incident lifecycle
Detect and declare severity; assign incident commander and technical leads; stabilize and contain; communicate through approved channels; recover and validate data correctness; preserve evidence; conduct blameless review; track corrective actions.

## Continuity
Record RTO, RPO, backup frequency, retention, encryption, restore owner, regional dependencies and recovery procedure. Test restores periodically. A backup not successfully restored is not proven recoverable. Include provider outage, credential compromise, regional failure and accidental deletion scenarios.

## Cost and capacity
Assign cost owner, budgets/alerts, capacity assumptions, scaling limits, quotas and cost metrics. Prevent unbounded resource creation. Do not provision paid resources without approved budget and change authority.
