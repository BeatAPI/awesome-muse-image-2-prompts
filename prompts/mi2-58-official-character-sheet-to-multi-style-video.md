# Official Character Sheet to Multi-Style Video Workflow

> **ID**: `mi2-58` · **Model**: `Muse Image 2` (`muse-image-2`) · **Category**: `Official Launch` · **Aspect Ratio**: `4:3` · **Date**: `2026-12-16` · **Author**: [@alexandr_wang](https://x.com/alexandr_wang/status/2133324285171421384)

[Back to Gallery](../README.md) · [Live Prompt Gallery](https://beatapi.io/muse-image-2-prompts?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-gallery-mi2-58) · [Run on BeatAPI ($0.008/img)](https://beatapi.io/muse-image-2-api?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-mi2-58) · [Pricing](https://beatapi.io/pricing?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-pricing-mi2-58) · [API Docs](https://beatapi.io/docs/api-reference/image-api/muse-image-2?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-docs-mi2-58) · [Get API Key](https://beatapi.io/dashboard?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-dash-mi2-58) · [Sister Gallery: Muse Video 2](https://github.com/BeatAPI/awesome-muse-video-2-prompts) · [Original X Post](https://x.com/alexandr_wang/status/2133324285171421384)

<a href="https://x.com/alexandr_wang/status/2133324285171421384"><img src="https://cdn.beatapi.io/prompt-gallery/muse-image-2/thumbs/mi2-58-alexandr_wang-5caadd8aa379.webp" alt="Official Character Sheet to Multi-Style Video Workflow" width="100%" /></a>

## Technical Notes

Verified X sighting (2026-12-16, category: Official Launch). Reproducible on BeatAPI `muse-image-2` (4:3) for $0.008/image flat across all aspect ratios (vs $0.01/image on Meta official API — 20% savings). Supports 1-10 `images` references at $0 surcharge.

## Reproducible Prompt

~~~~text
High-resolution 4:3 visual inspired by 'Official Character Sheet to Multi-Style Video Workflow': crisp multi-angle character design sheet on a clean studio backdrop showcasing consistent facial identity, legible callout labels, and balanced lighting for downstream animation. Crisp fine texture, faithful composition, and balanced natural lighting.
~~~~

## Source Post Summary

> @henrydaubrez @voxelplot @Uncanny_Harry 5/ you can also combine both models, muse image 2 can make rich character sheets or reference frames, and muse video 2 can animate them in any style you want. we updated muse image 2 with better realism, legible texts, precise edits, and identity that holds across turns.

— [@alexandr_wang on X](https://x.com/alexandr_wang/status/2133324285171421384), 2026-12-16

## Reproduce via BeatAPI (cURL)

> Optional multi-reference editing: add `"images": ["https://..."]` (1–10 public HTTPS URLs, ≤40 MB each, `$0` surcharge). Note the field name is `images`, not `reference_images`.

```bash
curl --request POST \
  --url https://api.beatapi.io/v1/images/tasks \
  --header "Authorization: Bearer $BEATAPI_API_KEY" \
  --header "Content-Type: application/json" \
  --header "Idempotency-Key: $(uuidgen)" \
  --data '{
  "model": "muse-image-2",
  "prompt": "High-resolution 4:3 visual inspired by '"'"'Official Character Sheet to Multi-Style Video Workflow'"'"': crisp multi-angle character design sheet on a clean studio backdrop showcasing consistent facial identity, legible callout labels, and balanced lighting for downstream animation. Crisp fine texture, faithful composition, and balanced natural lighting.",
  "aspect_ratio": "4:3"
}'
```

Poll task status at `GET https://api.beatapi.io/v1/tasks/{task_id}` (default poll interval: 5s). For `muse-image-2` (per-image billing at `$0.008/image` flat), a failed task receives a 100% refund of that task's reserved amount; in chained workflows, already-succeeded steps are billed separately (reconcile final settlement via `data.usage`).
