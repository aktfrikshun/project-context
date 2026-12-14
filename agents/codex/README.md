# Codex engineering inbox

For shared Chloe identity, memory, and task coordination, see the [One Chloe consumer interface](../../projects/chloekatastrophe/architecture/consumer-interface.md).

Status: proposed coordination mechanism; worker pickup not verified. Follow [agent guidance](../README.md) and [context protocol](../context-protocol.md). This inbox does not launch Codex or grant new permissions.

## OC-001 — Engineering handoff probe

- Requester: Chloe, on Allen's authorized One Chloe initiative.
- Assignee: Codex (proposed; not claimed).
- State: queued, awaiting worker pickup.
- Dependencies: an authorized Codex session or worker with access to this repository and permission to write a sanitized result.
- Task: Read the [One Chloe roadmap](../../projects/chloekatastrophe/ONE_CHLOE.md), inspect the existing canon-rag MCP implementation, and identify the smallest supported way to submit and retrieve engineering tasks without Allen relaying prompts. No deployment, credentials, spending or changes to application code.
- Acceptance criteria: independently record worker identity/runtime, source revision, relevant paths, verified capabilities, blockers, and recommended next step in `agents/codex/OC-001-result.md`; commit the result to main if authorized. Do not mark complete merely because this assignment exists.
- Result: pending. Chloe should retrieve and review the result before claiming delegation works.

## Pickup and reporting

An authorized worker may check this inbox on startup or through an existing supported scheduler. Avoid duplicate work; check for an existing result before starting. Do not store secrets or private activity logs. If the worker cannot write, report the limitation through its supported interface.

## Initial coordinator findings (2026-12-13)

Chloe verified repository read/write access. Existing Anna inbox and canon-rag MCP source are present. The Chloe Live overview documents a local-only repository, so remote access to that prototype is not established. The approved visual reference workflow explicitly requires actual image input; Git retrieval alone does not satisfy it. No direct Codex launch action has been verified in the current coordinator runtime.
