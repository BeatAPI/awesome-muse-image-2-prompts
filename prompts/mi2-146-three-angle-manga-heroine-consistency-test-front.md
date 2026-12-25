# Three-Angle Manga Heroine Consistency Test (Front/Profile/Turn)

> **ID**: `mi2-146` · **Model**: `Muse Image 2` (`muse-image-2`) · **Category**: `Stylized Art` · **Aspect Ratio**: `3:4` · **Date**: `2026-12-18` · **Author**: [@aidaoboro](https://x.com/aidaoboro/status/2133728954557104637)

[Back to Gallery](../README.md) · [Live Prompt Gallery](https://beatapi.io/muse-image-2-prompts?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-gallery-mi2-146) · [Run on BeatAPI ($0.008/img)](https://beatapi.io/muse-image-2-api?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-mi2-146) · [Pricing](https://beatapi.io/pricing?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-pricing-mi2-146) · [API Docs](https://beatapi.io/docs/api-reference/image-api/muse-image-2?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-docs-mi2-146) · [Get API Key](https://beatapi.io/dashboard?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-dash-mi2-146) · [Sister Gallery: Muse Video 2](https://github.com/BeatAPI/awesome-muse-video-2-prompts) · [Original X Post](https://x.com/aidaoboro/status/2133728954557104637)

<a href="https://x.com/aidaoboro/status/2133728954557104637"><img src="https://cdn.beatapi.io/prompt-gallery/muse-image-2/thumbs/mi2-146-aidaoboro-e01f428e6277.webp" alt="Three-Angle Manga Heroine Consistency Test (Front/Profile/Turn)" width="100%" /></a>

## Technical Notes

Verified X creator sighting (2026-12-18, Stylized Art) reproducible on BeatAPI `muse-image-2` at $0.008/image flat across all aspect ratios (20% off Meta official $0.01/image). Supports 1-10 `images` for multi-reference editing at $0 surcharge; failed tasks refund reserved credits.

## Reproducible Prompt

~~~~text
High-resolution 3:4 Muse Image 2 generation inspired by 'Three-Angle Manga Heroine Consistency Test (Front/Profile/Turn)': vertical 3:4 three-panel Japanese manga character turnaround testing identical eye shape, hair parting, and expression across front, profile, and over-the-shoulder angles, rendered with balanced studio tonal depth, razor-sharp surface texture, and cohesive composition.
~~~~

## Source Post Summary

> Japanese manga creator workflow focusing on verifying eye geometry and hair parting consistency across three angles in Muse Image 2.

— [@aidaoboro on X](https://x.com/aidaoboro/status/2133728954557104637), 2026-12-18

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
  "prompt": "High-resolution 3:4 Muse Image 2 generation inspired by '"'"'Three-Angle Manga Heroine Consistency Test (Front/Profile/Turn)'"'"': vertical 3:4 three-panel Japanese manga character turnaround testing identical eye shape, hair parting, and expression across front, profile, and over-the-shoulder angles, rendered with balanced studio tonal depth, razor-sharp surface texture, and cohesive composition.",
  "aspect_ratio": "3:4"
}'
```

Poll task status at `GET https://api.beatapi.io/v1/tasks/{task_id}` (default poll interval: 5s). For `muse-image-2` (per-image billing at `$0.008/image` flat), a failed task receives a 100% refund of that task's reserved amount; in chained workflows, already-succeeded steps are billed separately (reconcile final settlement via `data.usage`).
