# Stabion AI — API access to the best AI models

[![Website](https://img.shields.io/badge/site-stabion.store-ff6a00)](https://stabion.store)
[![Docs](https://img.shields.io/badge/docs-setup%20guides-blue)](https://stabion.store/docs)
[![Key check](https://img.shields.io/badge/check-key%20status-green)](https://stabion.store/check)
[![Telegram](https://img.shields.io/badge/telegram-@stabionAPI_support_bot-2CA5E0)](https://t.me/stabionAPI_support_bot)
[![License: MIT](https://img.shields.io/badge/license-MIT%20(code%20only)-yellow)](LICENSE)

**Stabion AI** sells API key packs for top AI models: Claude, GPT, DeepSeek, Qwen, GLM, Kimi, MiniMax, MiMo, Doubao.
One `sk-...` key works in any tool — Claude Code, Codex CLI, Cursor, OpenAI SDK, LangChain, curl.

> 💡 No signing up with a dozen providers, no card to bind in each of them. Buy a pack → get a key → start building.

---

## Quick start

1. **Buy a pack** — [stabion.store](https://stabion.store). 95 packs for different workloads and budgets.
2. **Get your key** — it starts with `sk-` and activates on first use.
3. **Paste it into your tool** — guides for each one below.
4. **Check your balance** — [stabion.store/check](https://stabion.store/check), no sign-in needed.

### API endpoints

| Style | Base URL | Used by |
|---|---|---|
| Anthropic | `https://api.stabion.store` | Claude Code, Anthropic SDK |
| OpenAI | `https://api.stabion.store/v1` | Codex CLI, Cursor, OpenAI SDK, LangChain |

### Verify a key from the terminal

```bash
curl https://api.stabion.store/v1/models \
  -H "Authorization: Bearer sk-YOUR_KEY"
```

---

## What you get

95 packs in four formats:

| Pack type | What it limits | Best for |
|---|---|---|
| **Token pack** | Tokens per key (50M / 100M / 500M / 1B / 5B / 10B) | Long context, agents, coding |
| **Request pack** | Total requests (up to 10,000) | A fixed, predictable budget |
| **Daily request pack** | Requests per day, resets at 00:00 UTC | Production bots with steady load |
| **Credit pack** | Dollar credit billed at official model prices | Variable load across models |

Prices range from **$0.90** to **$252** per pack. Full grid: [pricing.md](pricing.md) or [stabion.store](https://stabion.store).

Available models include `claude-fable-5-2`, `claude-opus-5-5`, `gpt-6.2-sol`, `deepseek-v4.1-flash`, `qwen4-max`, `glm-5.4`, `kimi-k3.1-pro`, `MiniMax-M4`, `mimo-v2.6-pro`, `doubao-seed-2.1-pro` and more — 33 models in the catalog.

---

## Setup for popular tools

### Claude Code
```bash
export ANTHROPIC_BASE_URL="https://api.stabion.store"
export ANTHROPIC_AUTH_TOKEN="sk-YOUR_KEY"
claude
```

### Codex CLI
```bash
export OPENAI_BASE_URL="https://api.stabion.store/v1"
export OPENAI_API_KEY="sk-YOUR_KEY"
codex
```

### Cursor
`Settings → Models → OpenAI API Key` → paste your key, then set `Override OpenAI Base URL` to `https://api.stabion.store/v1`.

### OpenAI SDK (Python)
```python
from openai import OpenAI

client = OpenAI(
    base_url="https://api.stabion.store/v1",
    api_key="sk-YOUR_KEY",
)

resp = client.chat.completions.create(
    model="claude-opus-5-5",
    messages=[{"role": "user", "content": "Hello!"}],
)
print(resp.choices[0].message.content)
```

### Anthropic SDK (Python)
```python
import anthropic

client = anthropic.Anthropic(
    base_url="https://api.stabion.store",
    api_key="sk-YOUR_KEY",
)

msg = client.messages.create(
    model="claude-opus-5-5",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Hello!"}],
)
print(msg.content[0].text)
```

Full guides for every client (Cline, Roo, Continue, Open WebUI, Aider, Zed, MCP) — in [docs/](docs/) or at [stabion.store/docs](https://stabion.store/docs).

---

## How key validity works

A key **activates on its first request**, not when you buy it. The validity countdown (3, 7, 10 or 30 days) starts at that moment — so you can buy ahead of time.

A key stops working when:
- its token, request or credit allowance is used up;
- it expires;
- a daily key hits its daily limit (the limit resets at 00:00 UTC and the key works again automatically).

---

## Support

| Channel | Where |
|---|---|
| 🤖 Telegram support bot | [@stabionAPI_support_bot](https://t.me/stabionAPI_support_bot) — message any time, a specialist will answer |
| 📖 Setup guides | [stabion.store/docs](https://stabion.store/docs) |
| 🔍 Key check | [stabion.store/check](https://stabion.store/check) |

---

## Licensing

The code and examples in this repository (snippets, configs, curl commands) are released under the [MIT license](LICENSE).

Texts, pricing, logos, the **Stabion AI** name and the **stabion.store** / **api.stabion.store** domains are **not** covered by MIT — see [NOTICE](NOTICE.md). Reusing these materials in other products or publications requires written permission.

---

<p align="center">
  <a href="https://stabion.store">Website</a> ·
  <a href="https://stabion.store/docs">Documentation</a> ·
  <a href="https://stabion.store/check">Key check</a> ·
  <a href="https://t.me/stabionAPI_support_bot">Support</a>
</p>
