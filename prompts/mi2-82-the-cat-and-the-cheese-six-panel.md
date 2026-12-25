# The Cat and the Cheese: Six-Panel Claymation Storyboard Sheet

> **ID**: `mi2-82` · **Model**: `Muse Image 2` (`muse-image-2`) · **Category**: `Image -> Video Workflow` · **Aspect Ratio**: `3:4` · **Date**: `2026-12-20` · **Author**: [@SSGREAPER_](https://x.com/SSGREAPER_/status/2134524201738686900)

[Back to Gallery](../README.md) · [Live Prompt Gallery](https://beatapi.io/muse-image-2-prompts?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-gallery-mi2-82) · [Run on BeatAPI ($0.008/img)](https://beatapi.io/muse-image-2-api?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-mi2-82) · [Pricing](https://beatapi.io/pricing?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-pricing-mi2-82) · [API Docs](https://beatapi.io/docs/api-reference/image-api/muse-image-2?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-docs-mi2-82) · [Get API Key](https://beatapi.io/dashboard?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-dash-mi2-82) · [Sister Gallery: Muse Video 2](https://github.com/BeatAPI/awesome-muse-video-2-prompts) · [Original X Post](https://x.com/SSGREAPER_/status/2134524201738686900)

<a href="https://x.com/SSGREAPER_/status/2134524201738686900"><img src="https://cdn.beatapi.io/prompt-gallery/muse-image-2/thumbs/mi2-82-ssgreaper_-3516b8ca6359.webp" alt="The Cat and the Cheese: Six-Panel Claymation Storyboard Sheet" width="100%" /></a>

## Technical Notes

Verified X sighting (2026-12-20, category: Image -> Video Workflow). Reproducible on BeatAPI `muse-image-2` (3:4) for $0.008/image flat across all aspect ratios (vs $0.01/image on Meta official API — 20% savings). Supports 1-10 `images` references at $0 surcharge.

## Reproducible Prompt

~~~~text
High-resolution 3:4 visual inspired by 'The Cat and the Cheese: Six-Panel Claymation Storyboard Sheet': 3:4 six-panel tactile claymation storyboard grid showing a mischievous sculpted cat sneaking toward a wedge of Swiss cheese with handcrafted miniature set lighting. Crisp fine texture, faithful composition, and balanced natural lighting.
~~~~

## Source Post Summary

> How did this do using Muse Image 2? THE CAT & THE CHEESE — six-panel storyboard sheet for a claymation build (film step runs after the quota reset).

— [@SSGREAPER_ on X](https://x.com/SSGREAPER_/status/2134524201738686900), 2026-12-20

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
  "prompt": "High-resolution 3:4 visual inspired by '"'"'The Cat and the Cheese: Six-Panel Claymation Storyboard Sheet'"'"': 3:4 six-panel tactile claymation storyboard grid showing a mischievous sculpted cat sneaking toward a wedge of Swiss cheese with handcrafted miniature set lighting. Crisp fine texture, faithful composition, and balanced natural lighting.",
  "aspect_ratio": "3:4"
}'
```

Poll task status at `GET https://api.beatapi.io/v1/tasks/{task_id}` (default poll interval: 5s). For `muse-image-2` (per-image billing at `$0.008/image` flat), a failed task receives a 100% refund of that task's reserved amount; in chained workflows, already-succeeded steps are billed separately (reconcile final settlement via `data.usage`).
