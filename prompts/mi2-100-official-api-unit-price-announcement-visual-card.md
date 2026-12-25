# Official API Unit-Price Announcement Visual Card ($0.08/s & $0.01/img)

> **ID**: `mi2-100` · **Model**: `Muse Image 2` (`muse-image-2`) · **Category**: `Official Launch` · **Aspect Ratio**: `16:9` · **Date**: `2026-12-20` · **Author**: [@sketch942001](https://x.com/sketch942001/status/2134551881628127659)

[Back to Gallery](../README.md) · [Live Prompt Gallery](https://beatapi.io/muse-image-2-prompts?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-gallery-mi2-100) · [Run on BeatAPI ($0.008/img)](https://beatapi.io/muse-image-2-api?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-mi2-100) · [Pricing](https://beatapi.io/pricing?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-pricing-mi2-100) · [API Docs](https://beatapi.io/docs/api-reference/image-api/muse-image-2?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-docs-mi2-100) · [Get API Key](https://beatapi.io/dashboard?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-dash-mi2-100) · [Sister Gallery: Muse Video 2](https://github.com/BeatAPI/awesome-muse-video-2-prompts) · [Original X Post](https://x.com/sketch942001/status/2134551881628127659)

<a href="https://x.com/sketch942001/status/2134551881628127659"><img src="https://cdn.beatapi.io/prompt-gallery/muse-image-2/thumbs/mi2-100-sketch942001-2cfc573a0fae.webp" alt="Official API Unit-Price Announcement Visual Card ($0.08/s &amp; $0.01/img)" width="100%" /></a>

## Technical Notes

Verified X creator sighting (2026-12-20, Official Launch) reproducible on BeatAPI `muse-image-2` at $0.008/image flat across all aspect ratios (20% off Meta official $0.01/image). Supports 1-10 `images` for multi-reference editing at $0 surcharge; failed tasks refund reserved credits.

## Reproducible Prompt

~~~~text
High-resolution 16:9 Muse Image 2 generation inspired by 'Official API Unit-Price Announcement Visual Card ($0.08/s & $0.01/img)': minimalist widescreen financial-tech editorial graphic highlighting transparent per-second video and per-image API unit economics, rendered with balanced studio tonal depth, razor-sharp surface texture, and cohesive composition.
~~~~

## Source Post Summary

> Editorial summary highlighting the December 16 release pricing structure for Muse Video 2 and Muse Image 2.

— [@sketch942001 on X](https://x.com/sketch942001/status/2134551881628127659), 2026-12-20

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
  "prompt": "High-resolution 16:9 Muse Image 2 generation inspired by '"'"'Official API Unit-Price Announcement Visual Card ($0.08/s & $0.01/img)'"'"': minimalist widescreen financial-tech editorial graphic highlighting transparent per-second video and per-image API unit economics, rendered with balanced studio tonal depth, razor-sharp surface texture, and cohesive composition.",
  "aspect_ratio": "16:9"
}'
```

Poll task status at `GET https://api.beatapi.io/v1/tasks/{task_id}` (default poll interval: 5s). For `muse-image-2` (per-image billing at `$0.008/image` flat), a failed task receives a 100% refund of that task's reserved amount; in chained workflows, already-succeeded steps are billed separately (reconcile final settlement via `data.usage`).
