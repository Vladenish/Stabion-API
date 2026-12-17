# Documentation

Everything you need to start working with a Stabion AI API key.

| Guide | What it covers |
|---|---|
| [Quick start](quickstart.md) | Buy, activate, first request in 3 minutes |
| [Tools](tools.md) | Claude Code, Codex CLI, Cursor, Cline, Roo, Continue, Zed, Aider, Open WebUI |
| [SDKs and frameworks](sdk.md) | OpenAI SDK (Python/Node), Anthropic SDK, LangChain, LlamaIndex |
| [Models](models.md) | Model list and how to reference them correctly |
| [Errors and troubleshooting](troubleshooting.md) | Status codes, limits, common problems |
| [Pricing](../pricing.md) | Pack grid and what to choose |

## Base URLs

```
Anthropic style:  https://api.stabion.store
OpenAI style:     https://api.stabion.store/v1
```

The rule is simple: a tool that asks for an "Anthropic base URL" gets the address **without** `/v1`. A tool that asks for an "OpenAI base URL" gets the address **with** `/v1`.

## The key

- Format: `sk-...`, issued after you buy a pack.
- Activates on first request.
- Balance and expiry: [stabion.store/check](https://stabion.store/check).
