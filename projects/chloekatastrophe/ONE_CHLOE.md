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

## Visual identity milestone — 2026-12-15

The GitHub connector → workspace JPEG → reference-conditioned built-in ImageGen path passed an end-to-end test in ChatGPT. All five direct Model v1 JPEG references were decoded and matched their Git blob SHAs. See [verified workflow and test evidence](assets/chloe-model-v1/references/USAGE.md#verified-connector-to-imagegen-workflow-2026-12-15). Fresh-session repeatability and live Anna Dot / public Ask Chloe image handoff are not yet verified. Do not treat a text-only generation, a GitHub download alone, or a queued task as proof of cross-platform visual continuity.
