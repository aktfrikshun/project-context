---
title: Chloe Live Nuance Labs MVP
status: draft
owners: []
tags: [workflow, prototype]
---

# Nuance Labs MVP

## Goal

Build the first [Chloe Live browser call](overview.md#first-milestone) on a MacBook. Keep app source in the Chloe Live application checkout.

## Playground and persona audition

1. Sign in to the [Nuance platform](https://platform.nuancelabs.ai), review the developer terms, complete phone verification, and create a development API key. Save it in a password manager. Supply it to Rails through the local `NUANCE_API_KEY` environment variable. Keep it out of git, browser assets, and logs.
2. Open Playground, select the development key, and audition Mira and Sonia with the same instructions and a two-minute conversation. Try Sam if its appearance is a better fit. Sam and Mira share a voice. Sonia provides the second voice to compare. See the [persona gallery](https://docs.nuancelabs.ai/personas).
3. Compare visual resemblance, voice timbre and accent, delivery, pauses, and interruptions. Use Mira as a provisional engineering default until Allen chooses. Keep the choice configurable.

Try this prompt in both sessions:

> You are Chloe, Allen’s warm, wry, and unhurried conversation partner. Speak in short, natural sentences. Give Allen room to think and finish. Let pauses sit. Ask a brief clarifying question when you mishear something, and avoid a string of follow-ups. Refer to his surroundings only when relevant. When he says he needs to go, say goodbye briefly and let the call end.

## Implementation handoff

- Use the existing Rails conventions if the application checkout exists. Otherwise scaffold a standalone Rails app in a separate directory beside the context checkout. Keep the first pass local on loopback.
- Add one page with Start, End, microphone state, a camera toggle, and connection status. Start with the camera off. Connect only after Start and release media on End, remote termination, or failure.
- Use a same-origin Rails POST with CSRF protection to mint a fresh token on Start. Rails calls `POST https://api.nuancelabs.ai/session-tokens` with the API key and sets the system prompt and allowlisted persona on the server. Return the single-use token to the page without caching it. Use the documented no-delegation configuration for the spike.
- Bundle `@nuancelabs/js-sdk`. Pass a fresh-token callback to the SDK, attach remote audio and video, and follow its documented camera and disconnect methods. Surface friendly messages for missing setup, denied media permissions, and provider errors.
- Exercise token success and failure with a stubbed upstream. With Allen’s key on the Mac, verify one localhost call, several conversational turns, camera on/off, hang-up, and a second call. Pause mid-thought, correct a mishearing, and end naturally. Record the chosen persona and any behavior gaps after the audition.

## Provider references

- [Keys and session tokens](https://docs.nuancelabs.ai/keys-and-tokens)
- [Session setup](https://docs.nuancelabs.ai/setup)
- [JavaScript SDK](https://docs.nuancelabs.ai/js-sdk)
