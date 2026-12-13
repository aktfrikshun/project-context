# MODEL_CARD - Chloe Model v1

## Status

COMPLETE

## Character

Chloe Katastrophe

## Release Purpose

Chloe Model v1 is the first production-ready identity foundation for Chloe Katastrophe. It bundles approved facial identity, full-body character turnaround, and core performance expressions into a single versioned reference package.

## Canonical Appearance

Chloe is an adult woman, approximately 24-26, with believable Slavic facial structure, gray-green eyes with subtle amber flecks, fair skin with natural texture and light freckles, and dark chestnut-to-nearly-black naturally wavy hair. She has a naturally feminine hourglass silhouette, balanced realistic proportions, a gently defined waist, naturally rounded hips, and posture that conveys quiet strength rather than visible athletic display.

## Signature Jewelry

Chloe's jewelry is intimate and human-scale. Her primary signature piece is a delicate silver chain with a small silver wolf pendant inherited from her father, Gregor, near the collarbone or upper sternum. A small silver compass pendant or charm symbolizes Gregor's practical guidance and the inherited mantra to keep moving. A small bright red ruby piece inherited from her mother may appear sparingly as a delicate ring, pendant, or stud earrings. Jewelry should never become oversized, heraldic, luxury-branded, costume-like, or visually dominant.

## Canonical Performance

Chloe rarely over-performs emotion. Her expressions are subtle, restrained, and emotionally intelligent. Most feeling should appear through her eyes, mouth tension, breath, and posture. She is approachable but never carefree; resilient but not hardened; observant rather than performative.

## Locked Reference Areas

- Identity Core: facial geometry, eye shape, skin texture, hair, emotional presence.
- Character Turnaround: body proportions, height, posture, silhouette, anatomy continuity.
- Performance Core: neutral observation, dry half-smile, soft smile, curiosity, melancholy, determination, quiet hope, listening, remembering, controlled anger.

## Direct visual references

Follow the [visual reference workflow](references/USAGE.md) when passing the approved images to an image-generation tool.

These JPEGs are available from GitHub's raw file view and from a standard checkout. The four face masters are full-frame JPEG exports from the approved PNGs, at their original dimensions. The master contact sheet is an exact copy of the approved JPEG. The source paths are recorded in [manifest.json](manifest.json).

- [Face Master · Front](references/001_front_headshot_v1.jpg)
- [Face Master · Three Quarter](references/002_three_quarter_left_v1.jpg)
- [Face Master · Left Profile](references/003_left_profile_v1.jpg)
- [Face Master · Right Profile](references/004_right_profile_v1.jpg)
- [Master contact sheet](references/chloe_model_v1.jpg)

## Production Guidelines

Use Chloe Model v1 as the top-level reference package for every downstream visual task. Preserve facial identity and body proportions exactly unless a future approved milestone supersedes this release. When requesting a performance state, prefer the registry key, such as `performance = curiosity` or `performance = determination`, instead of rewriting expression guidance from scratch.

## Glamour and Creator Presentation

Chloe may be depicted as a glamorous adult virtual artist, influencer, creator, model, or 18+ platform persona when the result preserves her identity, intelligence, agency, emotional restraint, and artistic intent. Creator/influencer intimacy and mirror or phone realism are valid lanes; so are composed editorial and art-photo shoots with deliberate lighting, lens language, wardrobe styling, and photographer-directed framing. The failure mode is generic platform drift, not glamour itself.

## Avoid

Do not make Chloe younger, cartoonish, plastic-skinned, cyberpunk, or generic. Do not replace her lived-in emotional restraint with generic beauty posing, empty thirst-trap posture, fashion catalog drift, or a platform template wearing Chloe-like features. Sensual and glamorous images should remain adult, consensual, self-possessed, artful, and character-specific.

## Registry

Performance registry: `studio/performance-registry/performance_core_v1.json`

Supported performance keys:

- neutral
- curiosity
- determination
- remembering
- melancholy
- quiet_hope
- controlled_anger
- dry_half_smile
- soft_smile
- listening

## Versioning

Release: Chloe Model v1
Approved Date: 2026-06-26
Superseded By: None

## Performance Cinematic v1

Session 004 adds high-emotion cinematic performance references: laughter, radiant joy, silent tears, grief, controlled rage, defiance, fear, shock, awe, and acceptance. Use these for story moments, music videos, album artwork, and film-still generation where Chloe's emotion is intense but still internally grounded.
