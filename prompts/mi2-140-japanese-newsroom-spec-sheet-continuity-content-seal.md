# Japanese Newsroom Spec Sheet: Continuity & Content Seal

> **ID**: `mi2-140` · **Model**: `Muse Image 2` (`muse-image-2`) · **Category**: `Image -> Video Workflow` · **Aspect Ratio**: `16:9` · **Date**: `2026-12-18` · **Author**: [@KH_AI_Nakama](https://x.com/KH_AI_Nakama/status/2133814167878410505)

[Back to Gallery](../README.md) · [Live Prompt Gallery](https://beatapi.io/muse-image-2-prompts?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-gallery-mi2-140) · [Run on BeatAPI ($0.008/img)](https://beatapi.io/muse-image-2-api?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-mi2-140) · [Pricing](https://beatapi.io/pricing?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-pricing-mi2-140) · [API Docs](https://beatapi.io/docs/api-reference/image-api/muse-image-2?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-docs-mi2-140) · [Get API Key](https://beatapi.io/dashboard?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-dash-mi2-140) · [Sister Gallery: Muse Video 2](https://github.com/BeatAPI/awesome-muse-video-2-prompts) · [Original X Post](https://x.com/KH_AI_Nakama/status/2133814167878410505)

<a href="https://x.com/KH_AI_Nakama/status/2133814167878410505"><img src="https://cdn.beatapi.io/prompt-gallery/muse-image-2/thumbs/mi2-140-kh_ai_nakama-6633ffa266bf.webp" alt="Japanese Newsroom Spec Sheet: Continuity &amp; Content Seal" width="100%" /></a>

## Technical Notes

Verified X creator sighting (2026-12-18, Image -> Video Workflow) reproducible on BeatAPI `muse-image-2` at $0.008/image flat across all aspect ratios (20% off Meta official $0.01/image). Supports 1-10 `images` for multi-reference editing at $0 surcharge; failed tasks refund reserved credits.

## Reproducible Prompt

~~~~text
High-resolution 16:9 Muse Image 2 generation inspired by 'Japanese Newsroom Spec Sheet: Continuity & Content Seal': widescreen crisp Japanese press-style visual card highlighting improved photorealism, lighting continuity, and invisible provenance seals, rendered with balanced studio tonal depth, razor-sharp surface texture, and cohesive composition.
~~~~

## Source Post Summary

> Japanese newsroom summary highlighting Muse Image 2's photorealism jump and Muse Video 2's seamless lighting and sound continuation.

— [@KH_AI_Nakama on X](https://x.com/KH_AI_Nakama/status/2133814167878410505), 2026-12-18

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
  "prompt": "High-resolution 16:9 Muse Image 2 generation inspired by '"'"'Japanese Newsroom Spec Sheet: Continuity & Content Seal'"'"': widescreen crisp Japanese press-style visual card highlighting improved photorealism, lighting continuity, and invisible provenance seals, rendered with balanced studio tonal depth, razor-sharp surface texture, and cohesive composition.",
  "aspect_ratio": "16:9"
}'
```

Poll task status at `GET https://api.beatapi.io/v1/tasks/{task_id}` (default poll interval: 5s). For `muse-image-2` (per-image billing at `$0.008/image` flat), a failed task receives a 100% refund of that task's reserved amount; in chained workflows, already-succeeded steps are billed separately (reconcile final settlement via `data.usage`).
