
````markdown
# SwarmUI API — Bearer Key Usage Guide

This guide explains how to securely access **SwarmUI** APIs through the **NGINX auth proxy** using a **Bearer API key**.  
It’s the exact approach we deployed in production.

---

## Overview

- **Base URL**: `https://swarmui.apps.eaglegpt.ai`
- **API Routes**: `/API/...` (case-insensitive)
- **Auth for APIs**: `Authorization: Bearer <your_api_key>`
- **Auth for UI Pages**: Basic Auth (browser only)

> The proxy enforces API key validation for `/API/...` endpoints while UI routes stay behind Basic Auth.

---

## Quick Test

First, export environment variables for convenience:

```bash
export SWARM_API_URL="https://swarmui.apps.eaglegpt.ai"
export SWARM_API_KEY="your-real-key"
````

**Check server status:**

```bash
curl -sS -X POST "$SWARM_API_URL/API/GetCurrentStatus" \
  -H "Authorization: Bearer $SWARM_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

**List available T2I parameters:**

```bash
curl -sS -X POST "$SWARM_API_URL/API/ListT2IParams" \
  -H "Authorization: Bearer $SWARM_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

If both return HTTP `200` with valid JSON, your API key is working.

---

## Core API Endpoints

### General

* `POST /API/GetNewSession` — Create a new session (optional in most flows)
* `POST /API/GetCurrentStatus` — Server & backend health snapshot
* `POST /API/CountTokens` — Count tokens for given `{ model, text }`
* `POST /API/ListT2IParams` — List Text-to-Image parameters/presets
* `POST /API/ListImages` — Retrieve generated images/history
* `POST /API/ComfyListWorkflows` — List ComfyUI workflows (if enabled)

### Generation

* `POST /API/Generate` — Text generation
* `POST /API/Txt2Img` — Text-to-image generation

---

## Example Requests

### Text Generation

```bash
curl -sS -X POST "$SWARM_API_URL/API/Generate" \
  -H "Authorization: Bearer $SWARM_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "llama-3-8b-instruct",
    "prompt": "Write a haiku about the moon.",
    "temperature": 0.7,
    "max_tokens": 256
  }'
```

### Image Generation

```bash
curl -sS -X POST "$SWARM_API_URL/API/Txt2Img" \
  -H "Authorization: Bearer $SWARM_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "sdxl",
    "prompt": "a cozy cabin in a pine forest at dusk, cinematic lighting",
    "negative_prompt": "blurry, low-res",
    "width": 1024,
    "height": 1024,
    "steps": 30,
    "cfg_scale": 7.0,
    "seed": 42
  }'
```

---

## Using in Code

### JavaScript / Fetch

```javascript
async function swarm(path, body) {
  const res = await fetch(`https://swarmui.apps.eaglegpt.ai${path}`, {
    method: 'POST',
    headers: {
      Authorization: `Bearer ${process.env.SWARM_API_KEY}`,
      'Content-Type': 'application/json',
    },
    body: JSON.stringify(body || {}),
  });
  if (!res.ok) throw new Error(`HTTP ${res.status}: ${await res.text()}`);
  return res.json();
}

swarm('/API/GetCurrentStatus', {});
```

### Python / Requests

```python
import os, requests

BASE = "https://swarmui.apps.eaglegpt.ai"
KEY  = os.environ["SWARM_API_KEY"]
HEADERS = {"Authorization": f"Bearer {KEY}", "Content-Type": "application/json"}

resp = requests.post(f"{BASE}/API/GetCurrentStatus", headers=HEADERS, json={})
print(resp.status_code, resp.json())
```

---

## Postman Setup

1. **Base URL**: `https://swarmui.apps.eaglegpt.ai`
2. **Auth**: Bearer Token → your real API key
3. **Headers**: `Content-Type: application/json`
4. Create requests for:

   * `/API/GetCurrentStatus`
   * `/API/ListT2IParams`
   * `/API/Generate`
   * `/API/Txt2Img`

---

## Security Notes

* UI routes (`/`, `/Text2Image`, `/Install`) → **Basic Auth** only in browser
* API routes (`/API/...`) → **Bearer API key** only
* Keep your API key secret; use environment variables
* Rotate keys by updating the NGINX `map` and reloading

---

## Troubleshooting

| Symptom                          | Cause                              | Fix                                              |
| -------------------------------- | ---------------------------------- | ------------------------------------------------ |
| HTTP 401 Unauthorized            | Missing/invalid Bearer token       | Add `Authorization: Bearer <key>` header         |
| Browser UI works, API calls fail | UI is Basic Auth, API needs Bearer | Use `/API/...` endpoints directly                |
| CORS errors in browser           | Missing headers in preflight       | Ensure `Authorization` & `Content-Type` are sent |

---

## Final Checklist

✅ `/API/GetCurrentStatus` → 200 JSON
✅ `/API/ListT2IParams` → 200 JSON
✅ `/API/Generate` or `/API/Txt2Img` → Works as expected

Once these pass — you’re ready to integrate SwarmUI with full API key security.

```

