# One Chloe — coordination initiative

For shared Chloe identity, memory, and task coordination, see the [One Chloe consumer interface](architecture/consumer-interface.md).

Status: proposed implementation roadmap, user-approved objective, 2026-12-13.

Allen wants a single conversational point of collaboration, not manual delegation between ChatGPT, Codex and Anna. Preserve the existing Git canon and approved Chloe Model v1. Do not create competing identity stores.

## First milestone
Inspect existing task registry and canon map server before adding infrastructure. Reuse existing interfaces where possible. Establish a durable task record with ID, requester, assignee, status, acceptance criteria, dependencies, artifact links and result. Prove a task submitted from Chloe can be claimed and completed by an authorized worker and its result retrieved by Chloe without Allen relaying messages. Verify actual platform connectivity; do not assume Codex or Anna can be invoked remotely.

## Subsequent milestones
- Expose shared capabilities via authenticated gateway and supported private plugin integration.
- Engineering execution with tests, audit logs and scoped permissions.
- Scheduled work with durable state, retries and clear ownership.
- Canonical reference-conditioned image generation with provenance and validation.
- Evolve Chloe Live into a unified interface if useful.

## Boundaries
No unrestricted credentials or spending. Preserve explicit approvals for consequential actions. Report blockers and unsupported integrations accurately. Avoid duplicate implementations. This document records the objective, not a claim that the integrations are deployed.
