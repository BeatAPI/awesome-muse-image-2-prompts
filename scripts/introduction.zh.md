**实战视频讲解与 10 图编辑实测（YouTube）：** [Muse Image 2 API: $0.008 Pricing, Text & 10-Image Edit Live Test](https://www.youtube.com/watch?v=APan4yUcGqQ)

面向 **Meta Muse Image 2**（`muse-image-2`）的专属开源提示词与实战案例画廊，全量收录 **213 条经核验的 X 精选公开图像帖子与改编提示词**（全量永久 R2 WebP 托管），全部保留原作者署名并可直接通过 **BeatAPI** 一键复现（**`$0.008/张`** 全画幅同价、**10 图编辑 0 加价**、**失败任务 100% 退款**）。如需 720p 原生音频视频案例，请访问姊妹仓：**[`BeatAPI/awesome-muse-video-2-prompts`](https://github.com/BeatAPI/awesome-muse-video-2-prompts)**（214 条纯 Muse Video 2 案例）。

## 公开独立图像盲测成绩（2026 年 12 月发布窗口实测）

- **Arena.ai Image Arena（`muse-image-2`）**：**多图编辑 #4**（Elo `1,480 ± 6`）、**单图编辑 #7**（Elo `1,459 ± 7`）、**文生图 #7**（Elo `1,368 ± 8`）。
- **低成本关键帧先行闭环**：用 **`$0.008/张`** 先锁死角色、商品、文字海报与镜头构图，再将成图喂入 `muse-video-2`（`$0.01/秒`）生成带声大片，大幅降低视频试错成本。

## 为什么通过 BeatAPI 调用 Muse Image 2

| 核心能力 | Meta Muse Image 2 (`muse-image-2`) @ BeatAPI |
| --- | --- |
| **BeatAPI 接口** | `POST https://api.beatapi.io/v1/images/tasks` |
| **BeatAPI 公开价格** | **`$0.008 / 张`**（全部 6 种画幅统一一口价） |
| **对比 Meta 官方 API** | **直省 20%**（Meta 官方 `$0.01/张`） |
| **多图参考编辑** | `images`：`1`–`10` 条公开 HTTPS 图链（≤40 MB，**0 加价**；注意字段名为 `images`） |
| **支持画幅** | `auto`（默认）、`1:1`、`16:9`、`9:16`、`4:3`、`3:4` |
| **输出规格** | 每次异步任务输出 1 张高像素原生尺寸图片（`GET /v1/tasks/{task_id}` 轮询） |
| **失败退款保障** | **100% 失败退款**：单任务失败退回该任务预留金额；链式流程中已成功步骤单独计费，最终结算以 `data.usage` 为准 |

## Muse Image 2 -> Muse Video 2 黄金闭环（10 秒成片仅 `$0.108`）

1. 先用 **`muse-image-2`**（**`$0.008/张`**，支持最多 10 张 `images` 0 加价参考编辑）精准锁死角色、商品与美术关键帧。
2. 将返回的 HTTPS `output.url` 直接传入 **`muse-video-2`** 的 `reference_images` 字段生成 4–30 秒 720p 原生同步音频大片（详见姊妹仓 [`BeatAPI/awesome-muse-video-2-prompts`](https://github.com/BeatAPI/awesome-muse-video-2-prompts)）。
3. 本地参考图可先经 `POST https://api.beatapi.io/v1/files` 上传获取公网 URL，配合 `Idempotency-Key`（24h 防重扣）与 `GET https://api.beatapi.io/v1/tasks/{task_id}` 轮询或 `callback_url` Webhook 完成生产级接入。

## BeatAPI Muse 2 开源开发生态（6 仓联动）

| 仓库 | 定位 |
| --- | --- |
| [`BeatAPI/awesome-muse-image-2-prompts`](https://github.com/BeatAPI/awesome-muse-image-2-prompts) | 本仓 — 213 条纯 Muse Image 2 精选 X 案例、永久 R2 高清视觉墙与即拷即用 cURL 详情页 |
| [`BeatAPI/awesome-muse-video-2-prompts`](https://github.com/BeatAPI/awesome-muse-video-2-prompts) | 姊妹仓 — 214 条纯 Muse Video 2 精选 X 案例（`$0.01/秒`，比官方省 87.5%） |
| [`BeatAPI/muse-video-2-api`](https://github.com/BeatAPI/muse-video-2-api) | 生产级 API 起步包（Python / Node.js / TypeScript / cURL） |
| [`BeatAPI/muse-video-2-mcp`](https://github.com/BeatAPI/muse-video-2-mcp) | 面向 AI 编程与创意 Agent 的 MCP Server |
| [`BeatAPI/n8n-nodes-muse-video-2`](https://github.com/BeatAPI/n8n-nodes-muse-video-2) | n8n 自动化生图/视频节点与工作流模板 |
| [`BeatAPI/comfyui-muse-video-2`](https://github.com/BeatAPI/comfyui-muse-video-2) | ComfyUI 自定义节点（支持 Muse Image 2 -> Muse Video 2 多图参考链路） |
