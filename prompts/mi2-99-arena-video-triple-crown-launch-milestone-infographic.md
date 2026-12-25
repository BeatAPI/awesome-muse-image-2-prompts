# Arena Video Triple-Crown Launch Milestone Infographic

> **ID**: `mi2-99` · **Model**: `Muse Image 2` (`muse-image-2`) · **Category**: `Benchmark Leaderboard` · **Aspect Ratio**: `1:1` · **Date**: `2026-12-17` · **Author**: [@piazzzzzz](https://x.com/piazzzzzz/status/2133357008149778877)

[Back to Gallery](../README.md) · [Live Prompt Gallery](https://beatapi.io/muse-image-2-prompts?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-gallery-mi2-99) · [Run on BeatAPI ($0.008/img)](https://beatapi.io/muse-image-2-api?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-mi2-99) · [Pricing](https://beatapi.io/pricing?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-pricing-mi2-99) · [API Docs](https://beatapi.io/docs/api-reference/image-api/muse-image-2?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-docs-mi2-99) · [Get API Key](https://beatapi.io/dashboard?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-dash-mi2-99) · [Sister Gallery: Muse Video 2](https://github.com/BeatAPI/awesome-muse-video-2-prompts) · [Original X Post](https://x.com/piazzzzzz/status/2133357008149778877)

<a href="https://x.com/piazzzzzz/status/2133357008149778877"><img src="https://cdn.beatapi.io/prompt-gallery/muse-image-2/thumbs/mi2-99-piazzzzzz-a590e56eebd6.webp" alt="Arena Video Triple-Crown Launch Milestone Infographic" width="100%" /></a>

## Technical Notes

Verified X creator sighting (2026-12-17, Benchmark Leaderboard) reproducible on BeatAPI `muse-image-2` at $0.008/image flat across all aspect ratios (20% off Meta official $0.01/image). Supports 1-10 `images` for multi-reference editing at $0 surcharge; failed tasks refund reserved credits.

## Reproducible Prompt

~~~~text
High-resolution 1:1 Muse Image 2 generation inspired by 'Arena Video Triple-Crown Launch Milestone Infographic': bold square 1:1 editorial milestone graphic highlighting top blind-eval Elo rankings and leap-frog generation progress, rendered with balanced studio tonal depth, razor-sharp surface texture, and cohesive composition.
~~~~

## Source Post Summary

> Chinese benchmark note highlighting Muse Video 2 sweeping three Arena video categories alongside the Muse Image 2 launch.

— [@piazzzzzz on X](https://x.com/piazzzzzz/status/2133357008149778877), 2026-12-17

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
  "prompt": "High-resolution 1:1 Muse Image 2 generation inspired by '"'"'Arena Video Triple-Crown Launch Milestone Infographic'"'"': bold square 1:1 editorial milestone graphic highlighting top blind-eval Elo rankings and leap-frog generation progress, rendered with balanced studio tonal depth, razor-sharp surface texture, and cohesive composition.",
  "aspect_ratio": "1:1"
}'
```

Poll task status at `GET https://api.beatapi.io/v1/tasks/{task_id}` (default poll interval: 5s). For `muse-image-2` (per-image billing at `$0.008/image` flat), a failed task receives a 100% refund of that task's reserved amount; in chained workflows, already-succeeded steps are billed separately (reconcile final settlement via `data.usage`).
