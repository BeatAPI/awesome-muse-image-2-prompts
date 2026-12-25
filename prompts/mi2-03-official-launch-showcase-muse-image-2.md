# Official Launch Showcase: Muse Image 2 & Video 2

> **ID**: `mi2-03` · **Model**: `Muse Image 2` (`muse-image-2`) · **Category**: `Official Launch` · **Aspect Ratio**: `16:9` · **Date**: `2026-12-16` · **Author**: [@hjshah9](https://x.com/hjshah9/status/2133344301606441077)

[Back to Gallery](../README.md) · [Live Prompt Gallery](https://beatapi.io/muse-image-2-prompts?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-gallery-mi2-03) · [Run on BeatAPI ($0.008/img)](https://beatapi.io/muse-image-2-api?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-mi2-03) · [Pricing](https://beatapi.io/pricing?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-pricing-mi2-03) · [API Docs](https://beatapi.io/docs/api-reference/image-api/muse-image-2?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-docs-mi2-03) · [Get API Key](https://beatapi.io/dashboard?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-dash-mi2-03) · [Sister Gallery: Muse Video 2](https://github.com/BeatAPI/awesome-muse-video-2-prompts) · [Original X Post](https://x.com/hjshah9/status/2133344301606441077)

<a href="https://x.com/hjshah9/status/2133344301606441077"><img src="https://cdn.beatapi.io/prompt-gallery/muse-image-2/thumbs/mi2-03-hjshah9-cd22de06ed6c.webp" alt="Official Launch Showcase: Muse Image 2 &amp; Video 2" width="100%" /></a>

## Technical Notes

Verified X sighting (2026-12-16, category: Official Launch). Reproducible on BeatAPI `muse-image-2` (16:9) at $0.008/image flat across all aspect ratios (20% off Meta official $0.01/image). Pass 1-10 reference URLs via `images` for multi-turn editing at $0 surcharge.

## Reproducible Prompt

~~~~text
Hero 16:9 visual showcase inspired by 'Official Launch Showcase: Muse Image 2 & Video 2': photorealistic commercial lighting, crisp detail fidelity, and clean composition ready for multi-turn editing or video animation.
~~~~

## Source Post Summary

> Meta team launch showcase introducing Muse Image 2 and Muse Video 2 with improved visual realism, multi-turn editing, and synchronized audio generation.

— [@hjshah9 on X](https://x.com/hjshah9/status/2133344301606441077), 2026-12-16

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
  "prompt": "Hero 16:9 visual showcase inspired by '"'"'Official Launch Showcase: Muse Image 2 & Video 2'"'"': photorealistic commercial lighting, crisp detail fidelity, and clean composition ready for multi-turn editing or video animation.",
  "aspect_ratio": "16:9"
}'
```

Poll task status at `GET https://api.beatapi.io/v1/tasks/{task_id}` (default poll interval: 5s). For `muse-image-2` (per-image billing at `$0.008/image` flat), a failed task receives a 100% refund of that task's reserved amount; in chained workflows, already-succeeded steps are billed separately (reconcile final settlement via `data.usage`).
