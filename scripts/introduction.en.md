### Independent Image Leaderboard Performance (Dec 2026 Release Window)

- **Arena.ai Image Arena (`muse-image-2`)**: **#4 Multi-Image Edit** (Elo `1,480 ± 6`), **#7 Single-Image Edit** (Elo `1,459 ± 7`), and **#7 Text-to-Image** (Elo `1,368 ± 8`).
- **Paired Multimodal Workflow**: Built to lock faces, products, posters, and scene layouts at **`$0.008/image`** before passing keyframes straight into `muse-video-2` (`$0.01/s`).

### Why Build With Muse Image 2 on BeatAPI

| Capability | Meta Muse Image 2 (`muse-image-2`) on BeatAPI |
| --- | --- |
| **BeatAPI Endpoint** | `POST https://api.beatapi.io/v1/images/tasks` |
| **BeatAPI List Price** | **`$0.008 / image`** flat across all 6 aspect ratios — [Live Pricing](https://beatapi.io/pricing?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=en-intro-pricing) |
| **vs Meta Official API** | **20% off** (Meta official `$0.01/image`) |
| **Multi-Image Editing** | `images`: `1`–`10` public HTTPS URLs (`≤40 MB` each, **`$0` surcharge**) |
| **Aspect Ratios** | `auto` (default), `1:1`, `16:9`, `9:16`, `4:3`, `3:4` |
| **Output Spec** | 1 native high-resolution image per async task (`GET /v1/tasks/{task_id}`) |
| **Failed Task Policy** | **100% failed-task refund** of the task's reserved amount (in chained workflows, already-succeeded steps bill separately; reconcile final settlement via `data.usage`) |

### Keyframe-First Muse Image 2 -> Muse Video 2 Pipeline (`$0.108` for 10s)

1. Generate or multi-reference edit hero keyframes with **`muse-image-2`** (**`$0.008/image`**, up to 10 references via `images` at **`$0` surcharge**).
2. Pass the returned HTTPS `output.url` directly into **`muse-video-2`** via `reference_images` (**`$0.01/s`**, 4–30s 720p with native spatial audio — see [`BeatAPI/awesome-muse-video-2-prompts`](https://github.com/BeatAPI/awesome-muse-video-2-prompts) and [Muse Video 2 API](https://beatapi.io/muse-video-2-api?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=en-intro-video-api)).
3. Upload local reference files first via `POST https://api.beatapi.io/v1/files`, send an `Idempotency-Key` header for 24h retry safety, and poll `GET https://api.beatapi.io/v1/tasks/{task_id}` (or configure `callback_url` webhooks).

### Quickstart (`curl`)

Get an API key at [beatapi.io/dashboard](https://beatapi.io/dashboard?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=en-intro-dashboard) and review full schema in [Muse Image 2 API Docs](https://beatapi.io/docs/api-reference/image-api/muse-image-2?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=en-intro-docs):

```bash
curl --request POST \
  --url https://api.beatapi.io/v1/images/tasks \
  --header "Authorization: Bearer $BEATAPI_API_KEY" \
  --header "Content-Type: application/json" \
  --header "Idempotency-Key: $(uuidgen)" \
  --data '{
    "model": "muse-image-2",
    "prompt": "Warm candlelit Parisian bistro editorial portrait, shallow depth of field, 35mm film grain, crisp natural skin texture.",
    "aspect_ratio": "9:16"
  }'
```
