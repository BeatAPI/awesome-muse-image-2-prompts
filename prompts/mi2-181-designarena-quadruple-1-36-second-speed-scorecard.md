# DesignArena Quadruple #1 & 36-Second Speed Scorecard

> **ID**: `mi2-181` · **Model**: `Muse Image 2` (`muse-image-2`) · **Category**: `Benchmark Leaderboard` · **Aspect Ratio**: `1:1` · **Date**: `2026-12-17` · **Author**: [@dohewater](https://x.com/dohewater/status/2133517578186191293)

[Back to Gallery](../README.md) · [Live Prompt Gallery](https://beatapi.io/muse-image-2-prompts?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-gallery-mi2-181) · [Run on BeatAPI ($0.008/img)](https://beatapi.io/muse-image-2-api?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-mi2-181) · [Pricing](https://beatapi.io/pricing?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-pricing-mi2-181) · [API Docs](https://beatapi.io/docs/api-reference/image-api/muse-image-2?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-docs-mi2-181) · [Get API Key](https://beatapi.io/dashboard?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-dash-mi2-181) · [Sister Gallery: Muse Video 2](https://github.com/BeatAPI/awesome-muse-video-2-prompts) · [Original X Post](https://x.com/dohewater/status/2133517578186191293)

<a href="https://x.com/dohewater/status/2133517578186191293"><img src="https://cdn.beatapi.io/prompt-gallery/muse-image-2/thumbs/mi2-181-dohewater-bacaa81ec356.webp" alt="DesignArena Quadruple #1 &amp; 36-Second Speed Scorecard" width="100%" /></a>

## Technical Notes

Verified X creator sighting (2026-12-17, Benchmark Leaderboard) reproducible on BeatAPI `muse-image-2` at $0.008/image flat across all aspect ratios (20% off Meta official $0.01/image). Supports 1-10 `images` for multi-reference editing at $0 surcharge; failed tasks refund reserved credits.

## Reproducible Prompt

~~~~text
High-resolution 1:1 Muse Image 2 generation inspired by 'DesignArena Quadruple #1 & 36-Second Speed Scorecard': square 1:1 clean benchmark scorecard presenting DesignArena's four #1 video standings and 36-second average generation speed, rendered with balanced studio tonal depth, razor-sharp surface texture, and cohesive composition.
~~~~

## Source Post Summary

> Chinese benchmark breakdown detailing DesignArena #1 wins across four video categories and 36-second average speed.

— [@dohewater on X](https://x.com/dohewater/status/2133517578186191293), 2026-12-17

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
  "prompt": "High-resolution 1:1 Muse Image 2 generation inspired by '"'"'DesignArena Quadruple #1 & 36-Second Speed Scorecard'"'"': square 1:1 clean benchmark scorecard presenting DesignArena'"'"'s four #1 video standings and 36-second average generation speed, rendered with balanced studio tonal depth, razor-sharp surface texture, and cohesive composition.",
  "aspect_ratio": "1:1"
}'
```

Poll task status at `GET https://api.beatapi.io/v1/tasks/{task_id}` (default poll interval: 5s). For `muse-image-2` (per-image billing at `$0.008/image` flat), a failed task receives a 100% refund of that task's reserved amount; in chained workflows, already-succeeded steps are billed separately (reconcile final settlement via `data.usage`).
