# Using Chloe’s approved face references

Read [the Model v1 manifest](../manifest.json) and resolve the entries in `direct_visual_references` relative to the manifest. Start with the [front face master](https://raw.githubusercontent.com/aktfrikshun/project-context/main/projects/chloekatastrophe/assets/chloe-model-v1/references/001_front_headshot_v1.jpg). Add the corresponding three-quarter or profile image when the framing calls for it. Use the contact sheet to review identity and proportions.

For a new Chloe image or an edit that adds Chloe, pass the downloaded JPEG as a visual reference input to the image tool. In Codex, use the local Git file or downloaded JPEG with ImageGen. In web ChatGPT and Anna Dot, use a retrieved image attachment if the available image tool supports it. If the runtime cannot pass retrieved image bytes to generation, attach the approved JPEG to the conversation and reference that attachment. A URL in the prompt or a written description alone does not establish visual conditioning.

Use the reference for Chloe’s facial geometry and features. Specify expression, pose, clothing, lighting, and composition independently so those can change with the scene. Review the resulting face against the approved references before presenting it as a canonical likeness.

For a fresh-conversation check, retrieve the front JPEG, use it as an image input, and generate a three-quarter portrait with an expression different from the reference. Record the image path and whether the tool received the image itself. A successful GitHub download alone does not pass this check.


## Verified connector-to-ImageGen workflow (2026-12-15)

**Status: PASS for the GitHub connector → local workspace → built-in ImageGen path in one ChatGPT executor session.** Other clients and new sessions still need their own acceptance test. This is not a replacement for Model v1 or an authorization to promote generated test portraits into canon.

### Failure and fix

The GitHub file connector defaults to UTF-8; a binary JPEG is not text. Explicitly set `encoding: "base64"`. The earlier attempt at rendering its returned base64 failed because the value contained line breaks. The full structured response is valid; the displayed textual transcript may truncate it. For the front master, its wrapped payload contained 881,499 characters including 14,451 whitespace characters; stripping whitespace produced 867,048 base64 characters and 650,284 decoded bytes. The decoded JPEG's Git blob SHA exactly matched the connector's SHA. Neither Git LFS nor an unavailable identity asset was the cause of this particular failure.

### Repeatable consumer procedure

1. Resolve the approved reference role using `manifest.json` at the intended Git revision (prefer a pinned commit when available; this run used main and verified each returned blob SHA).
2. Fetch the file with the GitHub connector's `fetch_file` using the repository, exact path, ref, and `encoding: "base64"`. In code mode use the full structured result rather than the displayed tool transcript.
3. Normalize with `const clean = result.structuredContent.content.replace(/\s/g, "")`. Reject malformed base64, missing/truncated content, LFS pointers, non-JPEG payloads, or blob mismatches. If the transport supports image blocks directly, the normalized value can be rendered as `data:image/jpeg;base64,` + clean.
4. In a workspace-capable runtime, materialize the normalized base64 to a private temporary file (bounded chunks when command argument sizes are limited), decode to JPEG, then check `git hash-object`, file signature, and full image decoding (e.g. Pillow `Image.open(...).load()`). The Git blob SHA must equal the connector response. Do not rely on visually similar pixels or a text prompt.
5. Inspect the exact local JPEG; pass the actual path to built-in ImageGen as `referenced_image_paths: [absoluteJpegPath]` in the tested runtime. Do not simply paste its URL in a text prompt. Use a separate prompt describing scene, expression and appearance changes, keeping facial identity locked.
6. Review output against the approved input. Record the source role, path, blob SHA, generator input mechanism, prompt, result and any caveats. If actual image ingestion cannot be verified, stop rather than silently generating an approximation.

### Verification evidence

All five manifest references were retrieved as base64, decoded fully using Pillow, and verified using Git blob SHA:

| Role | Git blob SHA | Dimensions (px) | Bytes | Integrity |
| --- | --- | --- | ---: | --- |
| face_master_front | `dce24cc23729b6035503445c1d876ed9668adcfa` | (1023, 1537) | 650284 | PASS |
| face_master_three_quarter | `b6a3ebb4507a574019654be1083ef33de8aa6f1f` | (1023, 1537) | 665273 | PASS |
| face_master_left_profile | `fd4f58d47e4c312be2315c2c706894111a86c864` | (1023, 1537) | 683550 | PASS |
| face_master_right_profile | `96fec3a7b2adb94dd111c78bf899e3cd053e3663` | (1023, 1537) | 667654 | PASS |
| master_contact_sheet | `8db3b86915c3c6249f54668ed001998a0bbbec01` | (1140, 900) | 229687 | PASS |

Front master SHA-256: `e9aa062e15019bfad3a7a00b71958efa8ae68280e7ec326220625afe7fddd3af`.

Generation acceptance test: the actual verified local front JPEG (`chloe-front.jpg` in the session workspace) was supplied explicitly via the built-in ImageGen reference-path input, with the following prompt:

> Identity-preserve acceptance test for the original fictional adult virtual artist Chloe Katastrophe. Input 1 is the approved original front face master and the sole identity reference. Create a new photorealistic three-quarter head-and-shoulders portrait, head turned about 30 degrees to her left, with a restrained dry half-smile instead of the neutral expression. Soft daylight against a muted blue-gray studio background, simple black crewneck and tiny silver wolf pendant. Preserve exactly the reference's facial structure, eyes and gray-green iris colors, brows, nose, lip geometry, skin freckles and natural texture, hairline and dark waves. No tattoos, no beauty retouching, no text. This is a technical identity continuity test, not a redesign.

The call returned a 1023 × 1537 PNG, 2,382,897 bytes, output SHA-256 `638cb164f559db57aac37e0718c29a8699d6f6647d3e4318eabe9fe6e999d51a`, session output filename `exec-aa0ff5f4-58c5-4705-a7c2-03a1d7edd0c0.png` (displayed in ChatGPT; workspace path is temporary). Visual review: recognizable facial proportions, gray-green eyes, dark brows and hair, lip shape and freckles; requested head turn, restrained half-smile, blue-gray background and wolf pendant are present. This is a successful reference-conditioned generation and qualitative continuity check, not a biometric score or final user approval.

### Remaining integration work

- Repeat from a fresh conversation without prior image attachments to verify automatic discovery and workspace availability; this test used a conversation with prior history but fetched and injected the exact canonical file independently.
- Anna Dot and public Ask Chloe must each prove binary asset retrieval and an image input handoff; access to text canon alone does not demonstrate that capability. The existing local canon-map gateway is loopback-only unless configured for hosted consumers; prefer its authenticated asset interface where reachable, and retain revision provenance.
- Foxy is a potential alternative only if a surface cannot pass a reference image to native ImageGen. Native ingestion succeeded here, so no Foxy call or paid generation was needed. Its model/version mapping, authenticated API, cost, and end-to-end identity fidelity remain unverified; do not assume it is deployed or substitute its output as canon.
- Do not change Model v1 reference files or create another identity store. Keep the earlier text-only holiday portrait marked as an approximation, not an approved likeness.
