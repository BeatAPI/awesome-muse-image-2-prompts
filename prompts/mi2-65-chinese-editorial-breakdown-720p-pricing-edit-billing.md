# Chinese Editorial Breakdown: 720p Pricing & Edit Billing Nuances

> **ID**: `mi2-65` · **Model**: `Muse Image 2` (`muse-image-2`) · **Category**: `Benchmark Leaderboard` · **Aspect Ratio**: `16:9` · **Date**: `2026-12-18` · **Author**: [@willwang_xx](https://x.com/willwang_xx/status/2133895062643962042)

[Back to Gallery](../README.md) · [Live Prompt Gallery](https://beatapi.io/muse-image-2-prompts?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-gallery-mi2-65) · [Run on BeatAPI ($0.008/img)](https://beatapi.io/muse-image-2-api?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-mi2-65) · [Pricing](https://beatapi.io/pricing?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-pricing-mi2-65) · [API Docs](https://beatapi.io/docs/api-reference/image-api/muse-image-2?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-docs-mi2-65) · [Get API Key](https://beatapi.io/dashboard?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-dash-mi2-65) · [Sister Gallery: Muse Video 2](https://github.com/BeatAPI/awesome-muse-video-2-prompts) · [Original X Post](https://x.com/willwang_xx/status/2133895062643962042)

<a href="https://x.com/willwang_xx/status/2133895062643962042"><img src="https://cdn.beatapi.io/prompt-gallery/muse-image-2/thumbs/mi2-65-willwang_xx-419d43beb22d.webp" alt="Chinese Editorial Breakdown: 720p Pricing &amp; Edit Billing Nuances" width="100%" /></a>

## Technical Notes

Verified X sighting (2026-12-18, category: Benchmark Leaderboard). Reproducible on BeatAPI `muse-image-2` (16:9) for $0.008/image flat across all aspect ratios (vs $0.01/image on Meta official API — 20% savings). Supports 1-10 `images` references at $0 surcharge.

## Reproducible Prompt

~~~~text
High-resolution 16:9 visual inspired by 'Chinese Editorial Breakdown: 720p Pricing & Edit Billing Nuances': clean widescreen tech commentary visual comparing video generation pricing economics and keyframe production workflows. Crisp fine texture, faithful composition, and balanced natural lighting.
~~~~

## Source Post Summary

> Creator showcase (2026-12-18, Benchmark Leaderboard) demonstrating Muse Image 2 (16:9) — Chinese Editorial Breakdown: 720p Pricing & Edit Billing Nuances. Original non-English X post summarized in English for the BeatAPI catalog.

— [@willwang_xx on X](https://x.com/willwang_xx/status/2133895062643962042), 2026-12-18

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
  "prompt": "High-resolution 16:9 visual inspired by '"'"'Chinese Editorial Breakdown: 720p Pricing & Edit Billing Nuances'"'"': clean widescreen tech commentary visual comparing video generation pricing economics and keyframe production workflows. Crisp fine texture, faithful composition, and balanced natural lighting.",
  "aspect_ratio": "16:9"
}'
```

Poll task status at `GET https://api.beatapi.io/v1/tasks/{task_id}` (default poll interval: 5s). For `muse-image-2` (per-image billing at `$0.008/image` flat), a failed task receives a 100% refund of that task's reserved amount; in chained workflows, already-succeeded steps are billed separately (reconcile final settlement via `data.usage`).
