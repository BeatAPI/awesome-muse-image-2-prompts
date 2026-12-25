# Synchronized Visual & Audio Generation Developer Launch Post

> **ID**: `mi2-90` · **Model**: `Muse Image 2` (`muse-image-2`) · **Category**: `Image -> Video Workflow` · **Aspect Ratio**: `16:9` · **Date**: `2026-12-18` · **Author**: [@PayalKumar89652](https://x.com/PayalKumar89652/status/2133814834781356156)

[Back to Gallery](../README.md) · [Live Prompt Gallery](https://beatapi.io/muse-image-2-prompts?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-gallery-mi2-90) · [Run on BeatAPI ($0.008/img)](https://beatapi.io/muse-image-2-api?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-mi2-90) · [Pricing](https://beatapi.io/pricing?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-pricing-mi2-90) · [API Docs](https://beatapi.io/docs/api-reference/image-api/muse-image-2?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-docs-mi2-90) · [Get API Key](https://beatapi.io/dashboard?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=detail-dash-mi2-90) · [Sister Gallery: Muse Video 2](https://github.com/BeatAPI/awesome-muse-video-2-prompts) · [Original X Post](https://x.com/PayalKumar89652/status/2133814834781356156)

<a href="https://x.com/PayalKumar89652/status/2133814834781356156"><img src="https://cdn.beatapi.io/prompt-gallery/muse-image-2/thumbs/mi2-90-payalkumar89652-26ccd5599983.webp" alt="Synchronized Visual &amp; Audio Generation Developer Launch Post" width="100%" /></a>

## Technical Notes

Verified X sighting (2026-12-18, category: Image -> Video Workflow). Reproducible on BeatAPI `muse-image-2` (16:9) for $0.008/image flat across all aspect ratios (vs $0.01/image on Meta official API — 20% savings). Supports 1-10 `images` references at $0 surcharge.

## Reproducible Prompt

~~~~text
High-resolution 16:9 visual inspired by 'Synchronized Visual & Audio Generation Developer Launch Post': widescreen modern developer showcase frame highlighting unified image and synced-audio video API pipelines. Crisp fine texture, faithful composition, and balanced natural lighting.
~~~~

## Source Post Summary

> What if AI could create videos with sound, not just visuals? @Meta introduced ** @Muse Image 2 and @Muse Video 2**. Both generate images and videos with synchronized sound. Developers can build with them via the Meta Model API. AI creation is evolving fast. #MetaMuse #AI

— [@PayalKumar89652 on X](https://x.com/PayalKumar89652/status/2133814834781356156), 2026-12-18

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
  "prompt": "High-resolution 16:9 visual inspired by '"'"'Synchronized Visual & Audio Generation Developer Launch Post'"'"': widescreen modern developer showcase frame highlighting unified image and synced-audio video API pipelines. Crisp fine texture, faithful composition, and balanced natural lighting.",
  "aspect_ratio": "16:9"
}'
```

Poll task status at `GET https://api.beatapi.io/v1/tasks/{task_id}` (default poll interval: 5s). For `muse-image-2` (per-image billing at `$0.008/image` flat), a failed task receives a 100% refund of that task's reserved amount; in chained workflows, already-succeeded steps are billed separately (reconcile final settlement via `data.usage`).
