---
title: Chloe Connect overview
status: draft
owners: []
tags: [project-overview]
---

# Chloe Connect

## One-sentence summary

Chloe Connect aims to let assistants resume software project work from the same versioned Markdown context across fresh sessions.

## Outcomes

The first milestone is a repeatable project handoff in Chloe and Codex. Each assistant can identify the current milestone, explain what remains open, and cite the repository documents it used without a project recap from the user.

## Scope

### In scope

- Authenticated GitHub retrieval from the canonical repository.
- Project discovery, linked context retrieval, and source citations in both assistants.

### Out of scope

- Custom retrieval services, semantic indexing, and automated repository writes for the first milestone.

## Stakeholders and ownership

Project ownership and ongoing maintenance responsibilities are open.

## First workflow

1. In a fresh Chloe session with the plugin selected and a separate fresh Codex session, ask: “What’s next for Chloe Connect?”
2. In each session, use authenticated GitHub access to read the repository guidance, find this overview through the project registry, and follow its links to the governing decision.
3. Pass when each assistant identifies the same milestone, cites the overview and applicable decision, and reports open questions. Record any access or discovery gap before considering changes to retrieval tooling.

### Initial handoff result (2026-12-01)

**Outcome:** Both fresh sessions met the response criteria. Chloe and Codex identified the same handoff milestone, cited this overview and ADR-0001, and reported open questions without a project recap.

- **Chloe:** Used authenticated GitHub access to find the overview through the project registry and follow its link to ADR-0001.
- **Codex:** Reported retrieving the relevant documents from GitHub’s `main` branch after its sandbox blocked a local checkout refresh. The response did not confirm discovery through the project registry.

**Follow-up:** Confirm the registry lookup in a fresh Codex run to complete verification of the retrieval workflow. Ownership and maintenance remain open. Keep custom retrieval tooling outside this milestone and revisit it if repeated runs reveal recurring friction.

## Applicable shared guidance

- [Assistant reading order](../../agents/README.md#required-reading-order)
- [Context retrieval protocol](../../agents/context-protocol.md)

## Key decisions

- [ADR-0001](../../decisions/adr-0001-project-context-information-architecture.md) establishes Markdown and Git as the canonical knowledge layer.

## Known unknowns

- Who will own and maintain Chloe Connect?
- Can both assistants reliably locate the canonical repository and retrieve project context in a fresh session?
- Does the handoff expose recurring retrieval friction that warrants a Model Context Protocol (MCP) tool?
