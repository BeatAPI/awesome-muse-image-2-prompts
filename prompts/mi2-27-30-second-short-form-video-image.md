# 30-Second Short-Form Video & Image Pipeline Impact

> **ID**: `mi2-27` · **Model**: `Muse Image 2` (`muse-image-2`) · **Category**: `Image -> Video Workflow` · **Aspect Ratio**: `16:9` · **Date**: `2026-12-17` · **Author**: [@xminipopo](https://x.com/xminipopo/status/2133353365388349457)

[Back to Gallery](../README.md) · [Live Prompt Gallery](https://beatapi.io/muse-image-2-prompts?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-gallery-mi2-27) · [Run on BeatAPI ($0.008/img)](https://beatapi.io/muse-image-2-api?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-mi2-27) · [Pricing](https://beatapi.io/pricing?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-pricing-mi2-27) · [API Docs](https://beatapi.io/docs/api-reference/image-api/muse-image-2?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-docs-mi2-27) · [Get API Key](https://beatapi.io/dashboard?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-dash-mi2-27) · [Sister Gallery: Muse Video 2](https://github.com/BeatAPI/awesome-muse-video-2-prompts) · [Original X Post](https://x.com/xminipopo/status/2133353365388349457)

<a href="https://x.com/xminipopo/status/2133353365388349457"><img src="https://cdn.beatapi.io/prompt-gallery/muse-image-2/thumbs/mi2-27-xminipopo-09382e9a88e7.webp" alt="30-Second Short-Form Video &amp; Image Pipeline Impact" width="100%" /></a>

## Technical Notes

Verified X sighting (2026-12-17, category: Image -> Video Workflow). Reproducible on BeatAPI `muse-image-2` (16:9) at $0.008/image flat across all aspect ratios (20% off Meta official $0.01/image). Pass 1-10 reference URLs via `images` for multi-turn editing at $0 surcharge.

## Reproducible Prompt

~~~~text
Production-ready 16:9 hero keyframe inspired by '30-Second Short-Form Video & Image Pipeline Impact': crisp subject framing, clean depth separation, and consistent lighting designed to pass directly into Muse Video 2 via reference_images.
~~~~

## Source Post Summary

> Creator showcase (2026-12-17, Image -> Video Workflow) demonstrating Muse Image 2 (16:9) — 30-Second Short-Form Video & Image Pipeline Impact. Original non-English X post summarized in English for the BeatAPI catalog.

— [@xminipopo on X](https://x.com/xminipopo/status/2133353365388349457), 2026-12-17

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
  "prompt": "Production-ready 16:9 hero keyframe inspired by '"'"'30-Second Short-Form Video & Image Pipeline Impact'"'"': crisp subject framing, clean depth separation, and consistent lighting designed to pass directly into Muse Video 2 via reference_images.",
  "aspect_ratio": "16:9"
}'
```

Poll task status at `GET https://api.beatapi.io/v1/tasks/{task_id}` (default poll interval: 5s). For `muse-image-2` (per-image billing at `$0.008/image` flat), a failed task receives a 100% refund of that task's reserved amount; in chained workflows, already-succeeded steps are billed separately (reconcile final settlement via `data.usage`).
