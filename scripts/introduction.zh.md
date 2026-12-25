### 公开独立图像盲测成绩（2026 年 12 月发布窗口实测）

- **Arena.ai Image Arena（`muse-image-2`）**：**多图编辑 #4**（Elo `1,480 ± 6`）、**单图编辑 #7**（Elo `1,459 ± 7`）、**文生图 #7**（Elo `1,368 ± 8`）。
- **低成本关键帧先行闭环**：用 **`$0.008/张`** 先锁死角色、商品、文字海报与镜头构图，再将成图喂入 `muse-video-2`（`$0.01/秒`）生成带声大片，大幅降低视频试错成本。

### 为什么通过 BeatAPI 调用 Muse Image 2

| 核心能力 | Meta Muse Image 2 (`muse-image-2`) @ BeatAPI |
| --- | --- |
| **BeatAPI 接口** | `POST https://api.beatapi.io/v1/images/tasks` |
| **BeatAPI 公开价格** | **`$0.008 / 张`**（全部 6 种画幅统一一口价）— [实时价格表](https://beatapi.io/pricing?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=zh-intro-pricing) |
| **对比 Meta 官方 API** | **直省 20%**（Meta 官方 `$0.01/张`） |
| **多图参考编辑** | `images`：`1`–`10` 条公开 HTTPS 图链（≤40 MB，**0 加价**；注意字段名为 `images`） |
| **支持画幅** | `auto`（默认）、`1:1`、`16:9`、`9:16`、`4:3`、`3:4` |
| **输出规格** | 每次异步任务输出 1 张高像素原生尺寸图片（`GET /v1/tasks/{task_id}` 轮询） |
| **失败退款保障** | **100% 失败退款**：单任务失败退回该任务预留金额；链式流程中已成功步骤单独计费，最终结算以 `data.usage` 为准 |

### Muse Image 2 -> Muse Video 2 黄金闭环（10 秒成片仅 `$0.108`）

1. 先用 **`muse-image-2`**（**`$0.008/张`**，支持最多 10 张 `images` 0 加价参考编辑）精准锁死角色、商品与美术关键帧。
2. 将返回的 HTTPS `output.url` 直接传入 **`muse-video-2`** 的 `reference_images` 字段生成 4–30 秒 720p 原生同步音频大片（详见 [`BeatAPI/awesome-muse-video-2-prompts`](https://github.com/BeatAPI/awesome-muse-video-2-prompts) 与 [Muse Video 2 API](https://beatapi.io/muse-video-2-api?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=zh-intro-video-api)）。
3. 本地参考图可先经 `POST https://api.beatapi.io/v1/files` 上传获取公网 URL，配合 `Idempotency-Key`（24h 防重扣）与 `GET https://api.beatapi.io/v1/tasks/{task_id}` 轮询或 `callback_url` Webhook 完成生产级接入。

### 快速接入（`curl`）

前往 [BeatAPI 控制台](https://beatapi.io/dashboard?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=zh-intro-dashboard) 获取 API Key，完整参数见 [Muse Image 2 API 文档](https://beatapi.io/docs/api-reference/image-api/muse-image-2?utm_source=github&utm_medium=referral&utm_campaign=awesome-muse-image-2-prompts&utm_content=zh-intro-docs)：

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
