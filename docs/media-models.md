# Image and video models

$1 = 10 credits. Prices update automatically on [stabion.store/docs/media-models](https://stabion.store/docs/media-models).

**33 models** in the catalog: 14 image and 19 video.

Prices are per generation unless marked per second (`/ sec`). Use `GET /v1/media/models` to read the live parameters and price table for any model, and `POST /v1/media/quote` to price a request before running it ([media-api.md](media-api.md)).

## Image models (14)

| Model | Modes | Price (credits) |
|---|---|---|
| `gpt-image-2` | t2i, i2i | 0.12 |
| `gpt-image-2.6-flare-2k` | t2i, i2i | 0.12 |
| `gpt-image-2.6-flare-4k` | t2i, i2i | 0.15 |
| `gpt-image-2.6-sunburst-2k` | t2i, i2i | 0.12 |
| `gpt-image-2.6-sunburst-4k` | t2i, i2i | 0.15 |
| `nano-banana-2.1` | t2i, i2i | 0.21 |
| `nano-banana-2.1-4k` | t2i, i2i | 0.36 |
| `nano-banana-3` | t2i, i2i | from 0.30 |
| `nano-banana-pro-2k` | t2i, i2i | 0.24 |
| `nano-banana2-2k` | t2i, i2i | 0.15 |
| `nano-banana2-4k` | t2i, i2i | 0.24 |
| `seedream-5-pro-2k` | t2i, i2i | 0.24 |
| `seedream-5.5-2k` | t2i, i2i | 0.24 |
| `ty-face-processing-1.0` | t2i, i2i | 1.455 |

### Variable pricing

`nano-banana-3` is priced by resolution, not by request:

| Option | Price (credits) |
|---|---|
| 1K | 0.30 |
| 2K | 0.30 |
| 4K | 0.36 |
| 8K | 0.885 |

Pass the option in `params`, for example `{"size":"4K"}`. Ask for a quote first if the exact price matters.

## Video models (19)

| Model | Modes | Price (credits) |
|---|---|---|
| `grok-v1.5-max` | t2v, i2v | 2.70 |
| `happywan` | t2v, i2v | from 11.70 |
| `happywan-sec` | t2v, i2v, v2v | 2.325 / sec |
| `kling-4.0-flash-720p` | t2v, i2v, v2v | 5.25 |
| `kling-video-v4-max` | t2v, i2v, v2v | 5.25 |
| `magi-2-1080p-sec` | t2v, i2v, v2v | 9.00 / sec |
| `mi-vidu-q4-1080p` | i2v | from 3.00 |
| `minimax-h3-1080p-sec` | t2v, i2v, v2v | 2.10 / sec |
| `minimax-h3-720p-sec` | t2v, i2v, v2v | 1.05 / sec |
| `seedance-2.0-480p` | t2v, i2v | 2.40 |
| `seedance-2.0-720p` | t2v, i2v | 11.40 |
| `seedance-2.0-720p-2` | t2v, i2v | 3.60 |
| `seedance-2.5-flash` | t2v, i2v, v2v | from 13.20 |
| `seedance-2.5-flash-sec` | t2v, i2v, v2v | 2.475 / sec |
| `seedance-2.5-full-480p-sec` | t2v, i2v, v2v | 4.425 / sec |
| `seedance-2.5-full-720p-sec` | t2v, i2v, v2v | 5.85 / sec |
| `wan-3.0-480p` | t2v, i2v, v2v | 8.85 |
| `wan-3.0-720p` | t2v, i2v | 5.55 |
| `wan-3.0-sec` | t2v, i2v, v2v | 3.375 / sec |

### Per-second models

Several video models bill per second of output. The table below shows the credit cost for 5, 10 and 15 second clips:

| Model | 5 s | 10 s | 15 s |
|---|---:|---:|---:|
| `happywan-sec` | 2.325 | 4.65 | 6.975 |
| `magi-2-1080p-sec` | 9.00 | 18.00 | 27.00 |
| `minimax-h3-1080p-sec` | 2.10 | 4.20 | 6.30 |
| `minimax-h3-720p-sec` | 1.05 | 2.10 | 3.15 |
| `seedance-2.5-flash-sec` | 2.475 | 4.95 | 7.425 |
| `seedance-2.5-full-480p-sec` | 4.425 | 8.85 | 13.275 |
| `seedance-2.5-full-720p-sec` | 5.85 | 11.70 | 17.55 |
| `wan-3.0-sec` | 3.375 | 6.75 | 10.125 |

Prices in the per-second table are for the base duration/resolution shown on the model page. Other resolutions change the per-second rate — read `GET /v1/media/models/{id}` for the full `pricing.options.combinations` list.

## Mode codes

| Code | Mode |
|---|---|
| `t2i` | Text to image |
| `i2i` | Image to image |
| `t2v` | Text to video |
| `i2v` | Image to video |
| `v2v` | Video to video |

Mode codes are what you send in the `mode` field of `POST /v1/media/generate`. Always confirm the available modes for a specific model with `GET /v1/media/models/{id}`.

## Reference files

Modes that need an input image or video (`i2i`, `i2v`, `v2v`) take reference files as part of `params`. Upload first with `POST /v1/media/uploads` to get an `asset_id`, then pass it in the list — see [media-api.md](media-api.md#3-video-and-reference-files).

## Choosing a model

| Need | Try |
|---|---|
| Cheapest images | `gpt-image-2`, `gpt-image-2.6-flare-2k`, `gpt-image-2.6-sunburst-2k` (0.12) |
| Accurate text in images | `gpt-image-2`, `nano-banana-pro-2k` |
| Best quality, editable resolution | `nano-banana-3` (up to 8K) |
| Cheap short video | `seedance-2.0-480p` (2.40), `grok-v1.5-max` (2.70) |
| Long clips, per-second billing | `happywan-sec`, `minimax-h3-720p-sec`, `wan-3.0-sec` |
| High-end video | `kling-video-v4-max`, `seedance-2.5-full-720p-sec` |

New models are announced in the Telegram channel [@stabion_api](https://t.me/stabion_api). Live prices: `GET /v1/media/models` or [stabion.store/docs/media-models](https://stabion.store/docs/media-models).
