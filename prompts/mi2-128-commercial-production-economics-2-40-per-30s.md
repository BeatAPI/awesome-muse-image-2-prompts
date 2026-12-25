# Commercial Production Economics: $2.40 per 30s Clip Visual

> **ID**: `mi2-128` · **Model**: `Muse Image 2` (`muse-image-2`) · **Category**: `Benchmark Leaderboard` · **Aspect Ratio**: `16:9` · **Date**: `2026-12-19` · **Author**: [@WeiquanZ68597](https://x.com/WeiquanZ68597/status/2134122529849782294)

[Back to Gallery](../README.md) · [Live Prompt Gallery](https://beatapi.io/muse-image-2-prompts?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-gallery-mi2-128) · [Run on BeatAPI ($0.008/img)](https://beatapi.io/muse-image-2-api?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-mi2-128) · [Pricing](https://beatapi.io/pricing?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-pricing-mi2-128) · [API Docs](https://beatapi.io/docs/api-reference/image-api/muse-image-2?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-docs-mi2-128) · [Get API Key](https://beatapi.io/dashboard?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-dash-mi2-128) · [Sister Gallery: Muse Video 2](https://github.com/BeatAPI/awesome-muse-video-2-prompts) · [Original X Post](https://x.com/WeiquanZ68597/status/2134122529849782294)

<a href="https://x.com/WeiquanZ68597/status/2134122529849782294"><img src="https://cdn.beatapi.io/prompt-gallery/muse-image-2/thumbs/mi2-128-weiquanz68597-56306ad76212.webp" alt="Commercial Production Economics: $2.40 per 30s Clip Visual" width="100%" /></a>

## Technical Notes

Verified X creator sighting (2026-12-19, Benchmark Leaderboard) reproducible on BeatAPI `muse-image-2` at $0.008/image flat across all aspect ratios (20% off Meta official $0.01/image). Supports 1-10 `images` for multi-reference editing at $0 surcharge; failed tasks refund reserved credits.

## Reproducible Prompt

~~~~text
High-resolution 16:9 Muse Image 2 generation inspired by 'Commercial Production Economics: $2.40 per 30s Clip Visual': widescreen clean financial breakdown graphic contrasting traditional studio shoots against per-second and per-image API unit costs, rendered with balanced studio tonal depth, razor-sharp surface texture, and cohesive composition.
~~~~

## Source Post Summary

> Chinese creator unit-economics breakdown calculating official 10s, 30s, and 100-image batch costs alongside BeatAPI's discounted API tier.

— [@WeiquanZ68597 on X](https://x.com/WeiquanZ68597/status/2134122529849782294), 2026-12-19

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
  "prompt": "High-resolution 16:9 Muse Image 2 generation inspired by '"'"'Commercial Production Economics: $2.40 per 30s Clip Visual'"'"': widescreen clean financial breakdown graphic contrasting traditional studio shoots against per-second and per-image API unit costs, rendered with balanced studio tonal depth, razor-sharp surface texture, and cohesive composition.",
  "aspect_ratio": "16:9"
}'
```

Poll task status at `GET https://api.beatapi.io/v1/tasks/{task_id}` (default poll interval: 5s). For `muse-image-2` (per-image billing at `$0.008/image` flat), a failed task receives a 100% refund of that task's reserved amount; in chained workflows, already-succeeded steps are billed separately (reconcile final settlement via `data.usage`).
