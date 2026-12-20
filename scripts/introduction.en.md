**Watch Live Test & Pricing Walkthrough (YouTube):** [Muse Image 2 API: $0.008 Pricing, Text & 10-Image Edit Live Test](https://www.youtube.com/watch?v=APan4yUcGqQ)

Curated, source-attributed prompt gallery of **213 verified X creator sightings** for **Meta Muse Image 2** (`muse-image-2`) — all backed by permanent R2 WebP previews and copy-ready BeatAPI cURL payloads (**`$0.008/image`** flat across all aspect ratios, **10-image edit `$0` surcharge**, **100% failed-task refund**). Looking for 720p native-audio video prompts? See our sister gallery: **[`BeatAPI/awesome-muse-video-2-prompts`](https://github.com/BeatAPI/awesome-muse-video-2-prompts)** (214 verified Muse Video 2 cases).

## Independent Image Leaderboard Performance (Dec 2026 Release Window)

- **Arena.ai Image Arena (`muse-image-2`)**: **#4 Multi-Image Edit** (Elo `1,480 ± 6`), **#7 Single-Image Edit** (Elo `1,459 ± 7`), and **#7 Text-to-Image** (Elo `1,368 ± 8`).
- **Paired Multimodal Workflow**: Built to lock faces, products, posters, and scene layouts at **`$0.008/image`** before passing keyframes straight into `muse-video-2` (`$0.01/s`).

## Why Build With Muse Image 2 on BeatAPI

| Capability | Meta Muse Image 2 (`muse-image-2`) on BeatAPI |
| --- | --- |
| **BeatAPI Endpoint** | `POST https://api.beatapi.io/v1/images/tasks` |
| **BeatAPI List Price** | **`$0.008 / image`** flat across all 6 aspect ratios |
| **vs Meta Official API** | **20% off** (Meta official `$0.01/image`) |
| **Multi-Image Editing** | `images`: `1`–`10` public HTTPS URLs (`≤40 MB` each, **`$0` surcharge**) |
| **Aspect Ratios** | `auto` (default), `1:1`, `16:9`, `9:16`, `4:3`, `3:4` |
| **Output Spec** | 1 native high-resolution image per async task (`GET /v1/tasks/{task_id}`) |
| **Failed Task Policy** | **100% failed-task refund** of the task's reserved amount (in chained workflows, already-succeeded steps bill separately; reconcile final settlement via `data.usage`) |

## Keyframe-First Muse Image 2 -> Muse Video 2 Pipeline (`$0.108` for 10s)

1. Generate or multi-reference edit hero keyframes with **`muse-image-2`** (**`$0.008/image`**, up to 10 references via `images` at **`$0` surcharge**).
2. Pass the returned HTTPS `output.url` directly into **`muse-video-2`** via `reference_images` (`$0.01/s`, 4–30s 720p with native spatial audio — see [`BeatAPI/awesome-muse-video-2-prompts`](https://github.com/BeatAPI/awesome-muse-video-2-prompts)).
3. Upload local reference files first via `POST https://api.beatapi.io/v1/files`, send an `Idempotency-Key` header for 24h retry safety, and poll `GET https://api.beatapi.io/v1/tasks/{task_id}` (or configure `callback_url` webhooks).

## BeatAPI Muse 2 Open-Source Ecosystem (6 Repositories)

| Repository | Purpose |
| --- | --- |
| [`BeatAPI/awesome-muse-image-2-prompts`](https://github.com/BeatAPI/awesome-muse-image-2-prompts) | This repo — 213 verified Muse Image 2 X cases, permanent R2 visual wall & copy-ready cURL pages |
| [`BeatAPI/awesome-muse-video-2-prompts`](https://github.com/BeatAPI/awesome-muse-video-2-prompts) | Sister gallery — 214 verified Muse Video 2 X cases (`$0.01/s`, 87.5% off Meta list) |
| [`BeatAPI/muse-video-2-api`](https://github.com/BeatAPI/muse-video-2-api) | Production API starter kit (Python, Node.js, TypeScript, cURL) for `muse-image-2` & `muse-video-2` |
| [`BeatAPI/muse-video-2-mcp`](https://github.com/BeatAPI/muse-video-2-mcp) | Model Context Protocol (MCP) server for AI coding agents & creative assistants |
| [`BeatAPI/n8n-nodes-muse-video-2`](https://github.com/BeatAPI/n8n-nodes-muse-video-2) | Native n8n workflow templates & community node for automated image/video pipelines |
| [`BeatAPI/comfyui-muse-video-2`](https://github.com/BeatAPI/comfyui-muse-video-2) | ComfyUI custom nodes for Muse Image 2 -> Muse Video 2 multi-reference graphs |
