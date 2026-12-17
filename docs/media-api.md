# Images and video API

One HTTP API for image and video generation. You pay with **credits** from your account, and the same `sk-...` key works in the API, in the Studio and in AI tools through MCP.

## Getting credits and a key

1. Sign in and open the **Credits** page (in the shop: `Credits` in the menu; in the reseller console: `Credits` under Studio).
2. Top up your wallet if it is empty, then **buy credits**: from 50 credits ($5) up to 50,000 credits. Rate: **$1 = 10 credits**.
3. On the same page open **API keys**, name a key and press `Create key`. Copy it immediately — the full key is shown only once.
4. You can create up to 10 keys and delete any of them. A key has no limit of its own; it spends your credit balance.

Wallet money cannot be used for generations directly: convert it into credits first. Credits cannot be converted back into wallet money.

## How credits work

- When a generation starts, its price is **held** from your balance.
- When the result is delivered, the held credits are **charged**.
- If a generation fails, or you cancel it before it starts, the credits are **refunded**.
- Every purchase makes your **whole** credit balance valid for **30 days from that purchase**. After that the balance expires until you buy credits again.

Check the balance at any time:

```bash
curl https://api.stabion.store/v1/media/balance \
  -H "Authorization: Bearer sk-YOUR_KEY"
```

The answer describes the account that owns the key: `available`, `reserved` (held by running generations), `used`, `total`, `expires_at`.

## 1. List models

A static catalog with prices is in [media-models.md](media-models.md); the live list comes from this endpoint.

```bash
curl "https://api.stabion.store/v1/media/models?type=image" \
  -H "Authorization: Bearer sk-YOUR_KEY"
```

`type` is optional (`image` or `video`). Each model has an `id`, its `modes`, the parameters of every mode and a `pricing` block:

- `pricing.unit` — `per_request` or `per_second` (video is often priced per second of output).
- `pricing.from` and `pricing.max` — the lowest and highest price in credits.
- `pricing.options.combinations` — the exact price for each option choice (for example resolution `1K` or `2K`).

Get one model with `GET /v1/media/models/{id}`. To know the exact price before spending anything, ask for a quote:

```bash
curl https://api.stabion.store/v1/media/quote \
  -H "Authorization: Bearer sk-YOUR_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"nano-banana-3","mode":"t2i","prompt":"a red fox in the snow","params":{"size":"2K"}}'
```

```json
{ "object": "quote", "model": "nano-banana-3", "mode": "t2i", "credits": "0.360000", "currency": "credits" }
```

## 2. Generate

Send the model, an optional mode, the prompt and the parameters of that mode.

Always send an `Idempotency-Key` (1 to 200 characters of `A-Za-z0-9._:-`). If a request times out and you send it again with the **same** key, you get the same task back and are charged once.

Use `max_credits` as a safety limit: if the live price is higher than this number, the call fails with `price_changed` and nothing is held.

```bash
curl https://api.stabion.store/v1/media/generate \
  -H "Authorization: Bearer sk-YOUR_KEY" \
  -H "Idempotency-Key: fox-2026-12-17-001" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "nano-banana-3",
    "mode": "t2i",
    "prompt": "a red fox in the snow, soft morning light",
    "params": { "size": "2K" },
    "max_credits": "0.50"
  }'
```

The answer is `202` with the task:

```json
{ "task_id": "mt_3f6c1a528d0e4b7a9c21", "state": "queued", "credits_held": "0.360000" }
```

A retry with the same `Idempotency-Key` answers `200` with the header `Idempotent-Replayed: true`.

Python:

```python
import os, uuid, requests

BASE = "https://api.stabion.store"
H = {"Authorization": f"Bearer {os.environ['MEDIA_API_KEY']}"}

r = requests.post(
    f"{BASE}/v1/media/generate",
    headers={**H, "Idempotency-Key": str(uuid.uuid4())},
    json={"model": "nano-banana-3", "mode": "t2i", "prompt": "a red fox in the snow",
          "params": {"size": "2K"}, "max_credits": "0.50"},
    timeout=60,
)
r.raise_for_status()
print(r.json()["task_id"])
```

JavaScript (Node 18+):

```javascript
const BASE = "https://api.stabion.store";
const headers = { Authorization: `Bearer ${process.env.MEDIA_API_KEY}` };

const res = await fetch(`${BASE}/v1/media/generate`, {
  method: "POST",
  headers: { ...headers, "Content-Type": "application/json", "Idempotency-Key": crypto.randomUUID() },
  body: JSON.stringify({
    model: "nano-banana-3",
    mode: "t2i",
    prompt: "a red fox in the snow",
    params: { size: "2K" },
    max_credits: "0.50",
  }),
});
if (!res.ok) throw new Error(JSON.stringify(await res.json()));
const { task_id } = await res.json();
console.log(task_id);
```

Send only parameters that the chosen mode lists. An unknown parameter is rejected with `unknown_input`.

## 3. Video and reference files

Video models work the same way: pick a video model and a mode (for example text to video, or image to video), then send the prompt and parameters. Some modes need **reference files** (a start image, a video to extend). A parameter with `type: file[]` takes a list, and each item is either:

- an `https://` URL that is reachable from the internet, or
- `{"asset_id": "<id>"}` of a file you uploaded to us.

Upload the file bytes **as the request body** (not a form) with the file's `Content-Type`. The maximum is 50 MB. `X-Filename` is optional.

```bash
curl https://api.stabion.store/v1/media/uploads \
  -H "Authorization: Bearer sk-YOUR_KEY" \
  -H "Content-Type: image/png" \
  -H "X-Filename: start.png" \
  --data-binary @start.png
```

```json
{ "asset_id": "5b7a0c0e-...", "type": "image", "mime": "image/png", "bytes": 184233, "expires_at": "2026-12-18T10:00:00Z" }
```

Use the asset in a generation (read the real parameter names of your model with `GET /v1/media/models/{id}`):

```bash
curl https://api.stabion.store/v1/media/generate \
  -H "Authorization: Bearer sk-YOUR_KEY" \
  -H "Idempotency-Key: clip-001" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "your-video-model",
    "mode": "i2v",
    "prompt": "slow camera push-in, snow falling",
    "params": { "images_list": [ { "asset_id": "5b7a0c0e-..." } ] }
  }'
```

An asset can only be used by the account that uploaded it.

## 4. Poll until it is final

Generations run in the background. Ask for the task about every 5 seconds until `is_final` is `true`. Images usually take seconds, videos can take a few minutes.

```bash
curl https://api.stabion.store/v1/media/tasks/mt_3f6c1a528d0e4b7a9c21 \
  -H "Authorization: Bearer sk-YOUR_KEY"
```

```json
{
  "task_id": "mt_3f6c1a528d0e4b7a9c21",
  "state": "succeeded",
  "is_final": true,
  "progress": 100,
  "outputs": [
    { "index": 0, "type": "image", "url": "https://api.stabion.store/v1/media/files/mt_3f6c.../0?exp=...&sig=...",
      "expires_at": "2026-12-18T10:00:00Z", "width": 1024, "height": 1024, "duration_seconds": null }
  ],
  "error_code": null,
  "error_message": null,
  "credits": { "held": "0.360000", "charged": "0.360000", "refunded": "0.000000" }
}
```

`state` is one of `queued`, `running`, `succeeded`, `failed`, `cancelled`. Stop polling when `is_final` is `true`. Do not poll faster than once every 3 seconds.

To stop a generation that has not finished, call `POST /v1/media/tasks/{task_id}/cancel`. The answer is the task with `cancellation` set to `cancelled` (stopped, credits refunded), `requested` (the request was passed on; check the task again) or `not_cancellable`.

## 5. Download within 24 hours

The `url` of each output is a signed link, so you can open or download it **without** the Authorization header. Links and files are kept for **24 hours** after the generation finished. After that the link answers `410`. Download what you want to keep right away.

```bash
curl -L -o fox.png "https://api.stabion.store/v1/media/files/mt_3f6c1a528d0e4b7a9c21/0?exp=...&sig=..."
```

Use the link exactly as returned (do not change or shorten the query string). Range requests are supported, so video players can seek.

## 6. Errors

Every error has the same shape:

```json
{ "error": { "code": "insufficient_credits", "message": "Not enough credits.", "retryable": false, "request_id": "req_..." } }
```

Quote the `request_id` if you contact support.

| Code | HTTP | Retry? | What to do |
|---|---|---|---|
| `invalid_request` | 400, 404, 409, 413, 415, 422 | No | Fix the request: wrong or missing field, file too large or wrong type, unknown task or asset |
| `unknown_input` | 422 | No | You sent a parameter the mode does not have. Read the model's parameters and remove it |
| `unauthorized` | 401 | No | The key is wrong or was deleted. Check it and the `Authorization` header |
| `insufficient_credits` | 402 | No | Not enough credits, or the credits expired. Check `/v1/media/balance`, then buy credits. Your keys keep working |
| `forbidden` | 403 | No | This key may not do that (e.g. a task or file of another account) |
| `model_not_found` | 404 | No | The model id does not exist or is not offered. List models again |
| `price_changed` | 409 | Yes, after a new quote | The live price is higher than your `max_credits`. Nothing was charged |
| `content_policy_violation` | 422 | No | The prompt or a reference file was refused. Change the content. Nothing is charged |
| `rate_limited` | 429 | Yes | Wait for `Retry-After` seconds, then retry |
| `provider_unavailable` | 503 | Yes | The media service is busy or down. Retry in a minute with the same `Idempotency-Key` |
| `upstream_error` | 502 | Yes | The model failed. Retry; failed tasks are refunded |
| `timeout` | 504 | Yes | Took too long. Retry with the same `Idempotency-Key`, or check `GET /v1/media/tasks` first |
| `server_error` | 500 | Yes | Our side failed. Retry shortly, then contact support with the `request_id` |

If a task ends in `failed`, read `error_code` and `error_message` on the task. `credits.refunded` shows what was returned.

## 7. Endpoint reference

| Method and path | Purpose |
|---|---|
| `GET /v1/media/models` | List models (`?type=image` or `?type=video`) |
| `GET /v1/media/models/{id}` | One model with modes, parameters and prices |
| `POST /v1/media/quote` | Exact price of one request: `model`, `mode`, `prompt`, `params` |
| `POST /v1/media/generate` | Start a generation. Header `Idempotency-Key`. Body: `model`, `mode`, `prompt`, `params`, `max_credits` |
| `GET /v1/media/tasks` | Your tasks, newest first (`?limit=1..50&cursor=` plus filters) |
| `GET /v1/media/tasks/{task_id}` | One task: state, outputs, credits |
| `POST /v1/media/tasks/{task_id}/cancel` | Cancel a task |
| `GET /v1/media/balance` | Credits: `available`, `reserved`, `used`, `total`, `expires_at` |
| `POST /v1/media/uploads` | Upload a reference file (raw bytes), returns an `asset_id` |
| `GET /v1/media/files/{task_id}/{index}` | Download an output (signed link, no key needed) |

`GET /v1/media/tasks` returns `{"object":"list","data":[...],"next_cursor":"..."}`. Pass `next_cursor` as `cursor` to get the next page. It only shows tasks of the key you used.

## Finding older generations

Your list of generations is kept forever, even though the files themselves are removed after 24 hours. All filters are optional and can be combined:

| Query | Meaning |
|---|---|
| `type` | `image` or `video` |
| `state` | `queued`, `running`, `succeeded`, `failed` or `cancelled` |
| `model` | one model id, e.g. `nano-banana-3` |
| `q` | text that appears in the prompt |
| `since`, `until` | only tasks created in this window, as unix seconds |
| `limit` | page size, 1 to 50 |
| `cursor` | the `next_cursor` of the previous page |
| `with_total=1` | also return `total`, how many tasks match all filters |

```bash
# failed videos from the last 7 days that mention "cat"
curl "https://api.stabion.store/v1/media/tasks?type=video&state=failed&q=cat&since=$(date -d '7 days ago' +%s)&with_total=1" \
  -H "Authorization: Bearer sk-YOUR_KEY"
```

Follow the Telegram channel [@stabion_api](https://t.me/stabion_api) for new models and price changes.
