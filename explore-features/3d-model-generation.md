---
description: >-
  Generate ready-to-use 3D models from a text prompt or reference images with
  Meshy and Rodin, through one FastRouter API key.
icon: unity
---

# 3D Model Generation

## Introduction

Generate 3D models from a text prompt or from one or more images. 3D generation is asynchronous: you submit a job, receive a `taskId`, then poll until the model is ready.

**Base URL:** `https://api.fastrouter.ai/api/v1`

| Endpoint                | Method | Path                    | Input                                           |
| ----------------------- | ------ | ----------------------- | ----------------------------------------------- |
| Text to 3D: submit      | `POST` | `/text-to-3d`           | `prompt`                                        |
| Text to 3D: get result  | `GET`  | `/text-to-3d/{taskId}`  | —                                               |
| Image to 3D: submit     | `POST` | `/image-to-3d`          | `image_url` (one image) or `image_urls` (array) |
| Image to 3D: get result | `GET`  | `/image-to-3d/{taskId}` | —                                               |

***

### Supported models

| Model ID                  | Text to 3D    | Image to 3D                        | Price                                       |
| ------------------------- | ------------- | ---------------------------------- | ------------------------------------------- |
| `meshy/meshy-v7.1`        | `prompt`      | `image_url`, or `image_urls` (1–4) | $0.80 untextured · $1.20 textured (default) |
| `hyper3d/rodin-v2.5`      | `prompt`      | `image_urls` (up to 5)             | $0.40 · $1.20 with `"addons": "HighPack"`   |
| `hyper3d/rodin-v2.5-fast` | Not supported | `image_urls` (up to 5)             | $0.10                                       |

#### Meshy options

| Parameter             | Type   | Values                    | Extra cost | Notes                                           |
| --------------------- | ------ | ------------------------- | ---------- | ----------------------------------------------- |
| `mode`                | string | `"preview"`, `"full"`     | —          | `"preview"` returns an untextured model         |
| `should_texture`      | bool   | `true` (default), `false` | —          | `false` returns an untextured model             |
| `geometry_resolution` | string | `"2k"`                    | +$0.20     |                                                 |
| `geometry_resolution` | string | `"4k"`                    | +$0.40     |                                                 |
| `enable_rigging`      | bool   | `true` / `false`          | +$0.20     | Textured models only                            |
| `enable_animation`    | bool   | `true` / `false`          | +$0.12     | Textured models only; charged on top of rigging |

#### Rodin options

| Parameter | Type   | Values       | Extra cost                           |
| --------- | ------ | ------------ | ------------------------------------ |
| `addons`  | string | `"HighPack"` | Raises the price from $0.40 to $1.20 |

***

### Text to 3D

`POST https://api.fastrouter.ai/api/v1/text-to-3d`

#### Rodin

```bash
curl -s -X POST "https://api.fastrouter.ai/api/v1/text-to-3d" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H 'Content-Type: application/json' \
  -d '{"model":"hyper3d/rodin-v2.5","prompt":"a small wooden stool"}'
```

#### Rodin with HighPack

```bash
curl -s -X POST "https://api.fastrouter.ai/api/v1/text-to-3d" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H 'Content-Type: application/json' \
  -d '{"model":"hyper3d/rodin-v2.5","prompt":"a small wooden stool","addons":"HighPack"}'
```

#### Meshy, preview / untextured

```bash
curl -s -X POST "https://api.fastrouter.ai/api/v1/text-to-3d" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H 'Content-Type: application/json' \
  -d '{"model":"meshy/meshy-v7.1","prompt":"a small wooden stool","mode":"preview"}'
```

#### Meshy, textured

```bash
curl -s -X POST "https://api.fastrouter.ai/api/v1/text-to-3d" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H 'Content-Type: application/json' \
  -d '{"model":"meshy/meshy-v7.1","prompt":"a small wooden stool"}'
```

***

### Image to 3D

`POST https://api.fastrouter.ai/api/v1/image-to-3d`

Use `image_url` for a single image and `image_urls` (an array) for several. Rodin models accept **only** `image_urls`, even for a single image.

#### Rodin Fast

```bash
curl -s -X POST "https://api.fastrouter.ai/api/v1/image-to-3d" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H 'Content-Type: application/json' \
  -d '{"model":"hyper3d/rodin-v2.5-fast","image_urls":["https://example.com/chair.png"]}'
```

#### Rodin

```bash
curl -s -X POST "https://api.fastrouter.ai/api/v1/image-to-3d" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H 'Content-Type: application/json' \
  -d '{"model":"hyper3d/rodin-v2.5","image_urls":["https://example.com/chair.png"]}'
```

#### Meshy, single image, textured

```bash
curl -s -X POST "https://api.fastrouter.ai/api/v1/image-to-3d" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H 'Content-Type: application/json' \
  -d '{"model":"meshy/meshy-v7.1","image_url":"https://example.com/chair.png"}'
```

#### Meshy, single image, untextured, 2k geometry

```bash
curl -s -X POST "https://api.fastrouter.ai/api/v1/image-to-3d" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H 'Content-Type: application/json' \
  -d '{"model":"meshy/meshy-v7.1","image_url":"https://example.com/chair.png","should_texture":false,"geometry_resolution":"2k"}'
```

#### Meshy, multiple images, untextured

```bash
curl -s -X POST "https://api.fastrouter.ai/api/v1/image-to-3d" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H 'Content-Type: application/json' \
  -d '{"model":"meshy/meshy-v7.1","image_urls":["https://example.com/chair-front.png","https://example.com/chair-side.png"],"should_texture":false}'
```

***

### Submit response

Both endpoints return the same response when a job is accepted:

```json
{
  "code": "success",
  "message": "3D generation started",
  "model": "hyper3d/rodin-v2.5-fast",
  "data": {
    "taskId": "fr_...",
    "status": "processing"
  },
  "estimate_usage": {
    "credits_used": 0.1
  }
}
```

Save `data.taskId`; you need it to get the result.

***

### Get the result

Poll the **same endpoint** you submitted to, with the `taskId` appended. Poll every 10–15 seconds; polling more often does not make the job finish sooner.

**Text to 3D job:**

```bash
curl -s "https://api.fastrouter.ai/api/v1/text-to-3d/TASK_ID" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

**Image to 3D job:**

```bash
curl -s "https://api.fastrouter.ai/api/v1/image-to-3d/TASK_ID" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

#### Job status

| Status      | Response                                                                                 |
| ----------- | ---------------------------------------------------------------------------------------- |
| In progress | `"code": "processing"` and `data.status: "processing"`                                   |
| Completed   | `data.status: "succeed"`                                                                 |
| Failed      | `"code": "failed"` and message `"3D generation failed"`, with the reason in the response |

#### Completed response fields

| Field                     | Contents                                                   |
| ------------------------- | ---------------------------------------------------------- |
| `data.generations[0].url` | The main model file                                        |
| `data.output`             | All other files: alternate formats, textures and thumbnail |
| `usage.credits_used`      | The amount charged for the job                             |

> **File links expire.** Output files are not stored permanently. Download any files you want to keep.

***

### Example: submit and poll (Python)

```python
import time
import requests

BASE_URL = "https://api.fastrouter.ai/api/v1"
HEADERS = {"Authorization": "Bearer YOUR_API_KEY"}

# Submit
resp = requests.post(
    f"{BASE_URL}/image-to-3d",
    headers=HEADERS,
    json={
        "model": "hyper3d/rodin-v2.5-fast",
        "image_urls": ["https://example.com/chair.png"],
    },
)
resp.raise_for_status()
task_id = resp.json()["data"]["taskId"]

# Poll
while True:
    result = requests.get(f"{BASE_URL}/image-to-3d/{task_id}", headers=HEADERS).json()
    if result.get("code") == "failed":
        raise RuntimeError(result)
    if result.get("data", {}).get("status") == "succeed":
        print("Model:", result["data"]["generations"][0]["url"])
        print("Charged:", result["usage"]["credits_used"])
        break
    time.sleep(15)
```

***

### Errors

Invalid requests are rejected with a **400** before a job is created, and are not charged.

<table data-search="false"><thead><tr><th>Cause</th><th>Example error</th></tr></thead><tbody><tr><td>Image sent to <code>/text-to-3d</code></td><td>400</td></tr><tr><td>Prompt with no image sent to <code>/image-to-3d</code></td><td>400</td></tr><tr><td><code>hyper3d/rodin-v2.5-fast</code> sent to <code>/text-to-3d</code></td><td><code>does not support text input</code></td></tr><tr><td>Parameter the model does not support</td><td><code>face_limit is not supported</code></td></tr><tr><td>Parameter with the wrong type</td><td><code>enable_rigging must be of type bool</code></td></tr><tr><td>Value outside the allowed list</td><td><code>mode must be one of [preview full]</code></td></tr><tr><td><code>addons</code> sent as a list instead of a string</td><td><code>addons must be of type string</code></td></tr></tbody></table>

***

### Notes

* **Parameters go at the top level** of the request body, with the names shown on this page. Any parameter the model does not support is rejected with a 400 that names it.
* **Rigging is best-effort.** Rigging applies only to textured humanoid models. If it cannot be applied, the model is returned without a rig, and the rigging add-on is still charged.
* **No refunds after acceptance.** A job is charged when it is accepted, so a job that fails afterwards is not refunded.
