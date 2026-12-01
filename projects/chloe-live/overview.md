---
title: Chloe Live overview
status: draft
owners: []
tags: [project-overview]
---

# Chloe Live

## One-sentence summary

Chloe Live is a proposed Ruby on Rails prototype for having a real-time audiovisual conversation with Chloe in a browser using Nuance Labs.

## First milestone

Complete one short browser call that demonstrates Chloe’s conversational behavior. The user can start a session, toggle their camera, speak with Chloe across several turns, end the call, and start another session.

See the [Nuance Labs MVP handoff](nuance-mvp.md) for account setup, persona auditions, and the Rails implementation.

## Conversation requirements

- Allow pauses and give the user time to think.
- Avoid rapid-fire questions and repeated follow-ups that make the conversation feel like an interview.
- Comment on the user’s surroundings only when relevant to the conversation.
- Ask a brief clarifying question when speech is misheard or unclear.
- Let the conversation end naturally when the user is done.

## Scope

### In scope

- A Rails page with session start, end, and camera controls.
- Server-side session setup that keeps provider credentials out of the browser.
- Short test calls to assess response delay, interruption handling, and whether Chloe’s personality is recognizable across several turns.

### Out of scope

- Cross-session memory, automated context synchronization, and broader integrations.
- Loading project context from [Chloe Connect](../chloe-connect/overview.md) during calls. Revisit after the initial call experience is validated.

## Stakeholders and ownership

Ownership and maintenance for Chloe Live are open.

## Applicable shared guidance

- [Assistant context retrieval](../../agents/context-protocol.md)
- [ADR-0001](../../decisions/adr-0001-project-context-information-architecture.md) governs how durable project knowledge is recorded.

## Known unknowns

- Which Nuance Labs integration and session controls are available for the prototype?
- How consistently can the prototype meet the conversation requirements in short calls?
