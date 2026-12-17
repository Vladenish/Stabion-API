# Documentation

Everything you need to start working with a Stabion AI API key.

## Text models

| Guide | What it covers |
|---|---|
| [Quick start](quickstart.md) | Buy, activate, first request in 3 minutes |
| [Tools](tools.md) | Claude Code, Codex CLI, Cursor, Cline, Roo, Continue, Zed, Aider, Open WebUI |
| [SDKs and frameworks](sdk.md) | OpenAI SDK (Python/Node), Anthropic SDK, LangChain, LlamaIndex |
| [Models](models.md) | Model list and how to reference them correctly |
| [Errors and troubleshooting](troubleshooting.md) | Status codes, limits, common problems |

## Images and video

| Guide | What it covers |
|---|---|
| [Images and video API](media-api.md) | Credits, generation, polling, uploads, cancellation, full endpoint reference |
| [MCP for AI tools](mcp.md) | Claude Code, Claude app, Codex, Cursor, VS Code |

## General

| Guide | What it covers |
|---|---|
| [Image and video models](media-models.md) | 33 media models with prices in credits |
| [FAQ](faq.md) | Buying, limits, models, credits, security |
| [Pricing](../pricing.md) | Pack grid and what to choose |
| [Brand assets](../brand/README.md) | Logo files and usage rules |

## Base URLs

```
Text (Anthropic style):  https://api.stabion.store
Text (OpenAI style):     https://api.stabion.store/v1
Media:                   https://api.stabion.store/v1/media
MCP server:              https://console.stabion.store/mcp
```

The rule for text models: a tool that asks for an "Anthropic base URL" gets the address **without** `/v1`. A tool that asks for an "OpenAI base URL" gets the address **with** `/v1`.

## Keys

- Text keys: format `sk-...`, issued after you buy a pack, activate on first request.
- Media keys: created on the Credits page, up to 10 per account, spend your credit balance.
- The same key works across the API, the Studio and MCP.

## Checking usage

[stabion.store/check](https://stabion.store/check) — remaining allowance, expiry date and the models available to your key. For media credits use `GET /v1/media/balance`.

## Stay updated

New models, price changes and service news are posted in the Telegram channel [@stabion_api](https://t.me/stabion_api).
