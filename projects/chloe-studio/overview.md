---
title: Chloe Studio overview
status: active
owners: [aktfrikshun]
last_reviewed: 2026-12-04
tags: [project-overview, music-video, production]
---

# Chloe Studio

Chloe Studio extends the existing lyric-video workflow into shot-based cinematic music video production. The artist and director exchange versioned shot instructions. The application tracks inputs, generation candidates, approvals, and the final edit.

## Current milestone

Build a reviewable proof reel for *Santa, I've Been Me – Cinematic Edition*. Prove Chloe's identity through a turn and expression change in the Santa opening, complete one kitchen action insert, and assess one aligned singing phrase. Render short takes individually and preserve the song's original timing.

The Lyric Cut v2 baseline is 291.600 seconds, 1920 × 1080 at 24 fps, with H.264 video and 48 kHz AAC audio. Its SHA-256 is `f4a932184a2534ecb175200e83a1d4764d8733085cd787d07b857e0af18d7abf`. The export and SRT are available in the Creator OS working copy. The original render recipe and source master still need verification.

## Identity and handoff

Use [Chloe Model v1](../chloekatastrophe/decisions/adr-002-chloe-model-v1.md) for new footage. Keep the exact reference manifest and workflow revision with each generated take. Review eye, jaw, hair, and jewelry continuity at normal playback speed. Shot approval applies to its production. A change to the approved reference pack requires a canon decision.

Use the [Chloe Connect protocol](../chloe-connect/overview.md) to check the milestone, open inputs, and identity version in fresh web and Codex chats.

## Implementation boundary

- [Creator OS](https://github.com/aktfrikshun/creator_frikshun) provides the verified baseline assets in its local working copy and has an existing FFmpeg reel path. The Rails storyboard application described in the brief has yet to be identified.
- [Image Studio video lab](https://github.com/aktfrikshun/frikshun_image_studio/blob/e7986186091dfc84c14a7898ebbb2a3de39aa826/docs/local_comfyui_video_lab.md) documents the installed LTX workflow and an earlier facial distortion failure. Start with its conservative identity diagnostic before testing native landscape footage.
- Keep cinematic generation separate from the lyric render path. The proposed worker interface should let a Mac, Ubuntu host, or GPU worker execute a pinned workflow and return reviewable candidates.
- Evaluate the target of $0–$10 incremental cost per video using cost per approved second, including rejected takes. Large model downloads, paid compute, and commercial generation require authorization.

## Open inputs

Locate the original song master, isolated vocals, and kitchen footage. Establish exact lyric cue points against the master before approving an edit. Confirm the Rails application boundary before adding timeline storage or UI.
