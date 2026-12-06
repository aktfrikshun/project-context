---
title: Chloe Studio overview
status: active
owners: [aktfrikshun]
last_reviewed: 2026-12-06
tags: [project-overview, music-video, production]
---

# Chloe Studio

Chloe Studio extends the existing lyric-video workflow into shot-based cinematic music video production. The artist and director exchange versioned shot instructions. The application tracks inputs, generation candidates, approvals, and the final edit.

## Current milestone

For the next song, build a lyric cut around approved stills and add a few short action shots. Use visible singing sparingly and review every singing shot against the master before keeping it. See [Approved production approach](#approved-production-approach-2026-12-06).

The Lyric Cut v2 baseline is 291.600 seconds, 1920 × 1080 at 24 fps, with H.264 video and 48 kHz AAC audio. Its SHA-256 is `f4a932184a2534ecb175200e83a1d4764d8733085cd787d07b857e0af18d7abf`. The export and SRT are available in the Creator OS working copy. The original render recipe still needs verification. The remastered WAV is 291.600 seconds at 48 kHz stereo. Four waveform comparisons spanning the song found no detectable offset against the Lyric Cut. Its SHA-256 is `8290ae55b570500a1233105b87b94fc960547153f229fa707e59fb8993a51caf`.

## Identity and handoff

Use [Chloe Model v1](../chloekatastrophe/decisions/adr-002-chloe-model-v1.md) for new footage. Keep the exact reference manifest and workflow revision with each generated take. Review eye, jaw, hair, and jewelry continuity at normal playback speed. Shot approval applies to its production. A change to the approved reference pack requires a canon decision.

Use the [Chloe Connect protocol](../chloe-connect/overview.md) to check the milestone, open inputs, and identity version in fresh web and Codex chats.

## Implementation boundary

- [Creator OS](https://github.com/aktfrikshun/creator_frikshun) provides the verified baseline assets in its local working copy and has an existing FFmpeg reel path. The Rails storyboard application described in the brief has yet to be identified.
- [Image Studio video lab](https://github.com/aktfrikshun/frikshun_image_studio/blob/e7986186091dfc84c14a7898ebbb2a3de39aa826/docs/local_comfyui_video_lab.md) documents the installed LTX workflow and an earlier facial distortion failure. Start with its conservative identity diagnostic before testing native landscape footage.
- Keep cinematic generation separate from the lyric render path. The proposed worker interface should let a Mac, Ubuntu host, or GPU worker execute a pinned workflow and return reviewable candidates.
- Evaluate the target of $0–$10 incremental cost per video using cost per approved second, including rejected takes. Large model downloads, paid compute, and commercial generation require authorization.

## First local identity diagnostic

On 2026-12-04, ComfyUI 0.26.0 completed an LTX-Video 2B v0.9.5 diagnostic on Apple M1 Max with Metal MPS in 287.37 seconds. The output contains 49 portrait frames at 512 × 768 and 12 fps. It used the approved Chloe Model v1 front headshot, verified against its Git LFS checksum. No hosted generation or paid compute was used.

The sampled frames retained a recognizable face with some loss of skin detail. The take was effectively static, so the turn and half-smile are still unproven. Use the current take as the high-reference-strength control and test a lower conditioning strength with the same start image and seed before attempting the full Santa shot. The clip and workflow are production working files.

## Motion follow-up

A controlled comparison lowered reference strength from 0.95 to 0.80 using the same seed, headshot, and low-motion prompt. The 49-frame take completed in 274.51 seconds. Both takes remained effectively static, and the original diagnostic prompt explicitly excluded a head turn.

A third take explicitly requested a glance, a small turn, a return to camera, and a half-smile. It also used fewer frames and fewer sampling steps, so it was a separate performance probe. The 33-frame take completed in 132.68 seconds. Sampled frames showed more small facial changes and a late eyelid closure while remaining recognizable. The full directed action remains unproven. Use an approved three-quarter starting reference for the next controlled turn test. Keep these diagnostic takes outside the production edit until a take passes both identity and performance review.

## Fluid-motion proof

A local LTX take guided by approved Chloe Model v1 three-quarter and front-facing portraits produced a readable continuous turn in a locked close-up. It contains 57 native frames at 384 × 576 and 24 fps, with no frame interpolation. ComfyUI completed the guided take in 151.50 seconds on the M1 Max. A comparable single-reference take remained at three-quarter. The outputs are local working files.

The guided take remains recognizable. It reaches the front pose late and shows some softness around the eyes. This proves the portrait turn at diagnostic resolution. The Santa production shot still needs the scene plate, dialogue alignment, and an editorial hold at the end of the turn.

## Cinematic Working Cut 01

The opening now contains two native 24 fps motion inserts generated locally from clean Lyric Cut v2 artwork. The Santa reaction replaces picture frames 72–191. The bat-cookie reveal replaces frames 342–431 and is played in reverse so Chloe lifts her gaze to camera. Both inserts hold briefly before cutting to the next distinct slide. The existing subtitle cues were redrawn over the inserts. The spoken audio comes from the verified remastered WAV, and the shots are unsynchronized reaction coverage.

There is a 22-second opening review and a full 291.600-second working cut at 1920 × 1080, 24 fps, and 48 kHz audio. The full cut matches the lyric baseline's 6,998 video frames, and five audio comparisons against the master found no detectable offset. The full cut retains the remaining Lyric Cut picture outside the opening replacements. Its SHA-256 is `101495c07d352db4046aa2bc0a8df5fe464720ab2305e5d3352fdfccac60d4a8`. The renders, editor, and shot workflow files live in the Creator OS working copy.

## Full cinematic motion cut

The full *Santa, I've Been Me – Cinematic Edition* is ready for review. The edit uses 75 locally generated motion takes from existing artwork across the opening, kitchen, verses, choruses, dance, and farewell. The 69 additional slide takes all completed. Usable frame ranges were selected per take where facial or prop continuity deteriorated. The original title and closing cards are retained.

The verified export is 1920 × 1080 at exact 24 fps with 6,998 consecutive video frames and the complete 291.600-second remastered soundtrack at 48 kHz. A full decode passed and nine audio comparisons found no detectable offset against the WAV master. Its SHA-256 is `fd1b56fb3ca17e5c5152170de191280b6d32be7dc8ed491be6a74c9221d9e4d1`. The export, ComfyUI workflows, shot directions, and edit tools are in the local Creator OS working copy. This cut preserves the lyric cues and uses unsynchronized character motion against the original mastered audio.

## Open inputs

Locate the isolated vocals and kitchen source footage. A cookie tray still is available as a lighting and prop reference. Establish exact lyric cue points against the master before approving an edit. Confirm the Rails application boundary before adding timeline storage or UI.

## Owner review and next direction (2026-12-05)

The full motion cut passed technical export checks but failed artistic acceptance: the owner observed clay-like characters, disturbing feature morphing during movement, and unnatural interactions. Do not equate successful rendering or audio parity with cinematic quality. Retain the lyric cut as a fallback and the motion cut as a rejected experiment.

Owner-directed next phase: investigate a dedicated local video-generation engine on the planned upgraded workstation, using downloadable low/no-license-cost models that accept reference images and shot instructions. Preserve the shot-based production pipeline and evaluate models before committing to training or hardware purchases.

- Candidate families (proposed, versions and commercial licenses to verify): Wan image-to-video, Animate and audio-driven variants; newer LTX video models; HunyuanVideo image-to-video. Compare reference conditioning, motion transfer, and audio-driven performance.
- Benchmark five repeatable shots: head turn and smile, natural walk, object interaction, singing phrase, and two-character interaction. Score identity, anatomy, temporal consistency, natural motion, prompt adherence, audio alignment where applicable, render time, VRAM, and cost per approved second. Review at normal playback speed; reject morphing even if the export is technically valid.
- Start with unmodified foundation models and motion-reference controls. If identity remains inadequate, experiment with character-specific LoRA fine-tuning using approved Chloe Model v1 images and rights-cleared natural-motion clips. A starting dataset of 50–100 curated images is a hypothesis, not a requirement. Keep rejected morphing footage out of training data. Training a foundation model from scratch is not the plan.
- Proposed workstation planning targets: NVIDIA CUDA on Ubuntu, 24 GB VRAM minimum planning target and 32–48 GB or more preferred, 64–128 GB RAM, 2–8 TB NVMe. Actual requirements depend on model, precision, resolution, training method and offloading; benchmark before finalizing purchases. Local operation still incurs hardware, electricity and maintenance costs.
- Codex should eventually orchestrate script-to-shot planning, reference manifests, candidate generation, review gates, and final assembly, keeping model adapters interchangeable and the existing lyric renderer intact.

Next milestone: establish a reproducible benchmark and select a viable local model/workflow after workstation availability. Model selection, fine-tuning, hardware configuration and implementation remain proposed; no purchase, download or training is authorized by this note.


## Approved production approach (2026-12-06)

Allen approved a still-led music video format for the next song. Build the edit around approved Chloe Model v1 artwork and the original mastered track. Select a few moments where a short action shot advances the story or lands a musical beat. Check identity, hands, props, and continuity at normal playback speed before adding a take to the edit.

- Use Foxy Image to Video when an approved opening still already establishes Chloe's face, wardrobe, framing, and lighting. The short chorus tests held those details more consistently across takes. The prompt-only kitchen test also produced a fluid, usable reaction shot. Keep the original master as the final soundtrack.
- Use visible singing close-ups very sparingly. The Foxy lyric prompts produced the intended words, but the generated phrasing varied against the master even with an image reference. Review the picture against the exact vocal phrase. If timing drifts, use the original vocal stem to drive a separate sync test, choose a cutaway, or use the still.
- Foxy's browser workflow is available for eligible work with the fictional Chloe 18+ character. Assess each request under the selected provider's rules. A refusal from one provider does not determine another provider's eligibility. Foxy support confirmed that real-model characters cannot be operated from Allen's account, and that Foxy does not offer a rendering API for this workflow.
- Keep provider tests short and within Allen's approved credit budget. If a submitted form clears an attachment or gives ambiguous feedback, verify the Gallery and credit balance before retrying. The image-to-video test produced two takes and charged 40 credits after an ambiguous submission was retried against a 20-credit test approval.

Local model evaluation remains a separate development track. The accepted format for the next release can proceed with the existing lyric editor and a small number of reviewed motion clips.
