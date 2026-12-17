# Tools

Each section is a short setup. Everywhere, replace `sk-YOUR_KEY` with your key.

## Claude Code

Uses the **Anthropic style** — the address without `/v1`.

```bash
export ANTHROPIC_BASE_URL="https://api.stabion.store"
export ANTHROPIC_AUTH_TOKEN="sk-YOUR_KEY"
claude
```

To make it permanent, add both `export` lines to `~/.bashrc` or `~/.zshrc`.

Quick check:

```bash
claude "hi, who are you"
```

## Codex CLI

Uses the **OpenAI style** — the address with `/v1`.

```bash
export OPENAI_BASE_URL="https://api.stabion.store/v1"
export OPENAI_API_KEY="sk-YOUR_KEY"
codex
```

If Codex is configured through a file, `~/.codex/config.toml`:

```toml
model = "gpt-6.2-sol"
model_provider = "stabion"

[model_providers.stabion]
name = "Stabion AI"
base_url = "https://api.stabion.store/v1"
env_key = "OPENAI_API_KEY"
```

## Cursor

1. `Settings → Models → OpenAI API Key` → paste your key.
2. Enable `Override OpenAI Base URL` → `https://api.stabion.store/v1`.
3. Add the model name under models, for example `claude-opus-5-5`, and select it.
4. Click `Verify` to test the key.

## Cline (VS Code)

Cline settings → `API Provider: OpenAI Compatible`:

- `Base URL`: `https://api.stabion.store/v1`
- `API Key`: `sk-YOUR_KEY`
- `Model ID`: e.g. `claude-opus-5-5`

## Roo Code (VS Code)

`API Provider: OpenAI Compatible`, base URL `https://api.stabion.store/v1`, key and model as in Cline.

## Continue (VS Code / JetBrains)

`~/.continue/config.json`:

```json
{
  "models": [
    {
      "title": "Stabion Claude",
      "provider": "openai",
      "model": "claude-opus-5-5",
      "apiBase": "https://api.stabion.store/v1",
      "apiKey": "sk-YOUR_KEY"
    }
  ]
}
```

## Zed

`settings.json` → the `language_models` section:

```json
{
  "language_models": {
    "openai": {
      "api_url": "https://api.stabion.store/v1",
      "available_models": [{ "name": "claude-opus-5-5", "max_tokens": 200000 }]
    }
  }
}
```

## Aider

```bash
export OPENAI_API_BASE="https://api.stabion.store/v1"
export OPENAI_API_KEY="sk-YOUR_KEY"
aider --model openai/claude-opus-5-5
```

## Open WebUI

`Admin Panel → Settings → Connections → OpenAI API`:

- `API Base URL`: `https://api.stabion.store/v1`
- `API Key`: `sk-YOUR_KEY`

Models are fetched automatically once saved.

## curl

```bash
curl https://api.stabion.store/v1/chat/completions \
  -H "Authorization: Bearer sk-YOUR_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"claude-opus-5-5","messages":[{"role":"user","content":"hi"}],"max_tokens":50}'
```

---

Tool not listed? Message the [support bot](https://t.me/stabionAPI_support_bot) and we will help with the setup.
