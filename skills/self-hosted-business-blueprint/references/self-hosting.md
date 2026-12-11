# Self-hosting guidance

Choose a deployment appropriate to the actual use: a local machine, VPS, dedicated host, or private infrastructure. Document provider dependencies, ownership, maintenance responsibility, access, data flows, and estimated recurring costs. A local or shared host may not meet availability or isolation requirements.

For a deployment plan, specify prerequisites and supportable versions; service and network boundaries; DNS and HTTPS where applicable; persistent data; secrets handling; update and rollback procedures; monitoring; and a named operator. Pin tested images or versions when applicable, verify resource limits in the chosen runtime, and avoid exposing administration interfaces unnecessarily. Do not assume containers on a shared host provide strong tenant isolation.

Backups should cover databases, uploaded files, configuration, and recovery keys as applicable. Specify encryption, off-host storage, retention, monitoring, and a restore procedure matching the actual backup format. Record isolated restore-test evidence when authorized; do not promise a recovery time without a successful test. Follow provider-specific webhook authentication and consider replay protection and idempotency where supported.

For handover, include architecture, ownership, access transfer, setup, operations, recovery, known limitations, and support contacts. Never include live credentials or client data in public examples. A suggested outline is useful only if it fits the system.
