# Инструменты

Каждый раздел — короткая настройка. Везде замените `sk-ВАШ_КЛЮЧ` на свой ключ.

## Claude Code

Использует **Anthropic-стиль** — адрес без `/v1`.

```bash
export ANTHROPIC_BASE_URL="https://api.stabion.store"
export ANTHROPIC_AUTH_TOKEN="sk-ВАШ_КЛЮЧ"
claude
```

Сохранить навсегда — добавьте обе строки `export` в `~/.bashrc` или `~/.zshrc`.

Проверка:

```bash
claude "привет, кто ты"
```

## Codex CLI

Использует **OpenAI-стиль** — адрес с `/v1`.

```bash
export OPENAI_BASE_URL="https://api.stabion.store/v1"
export OPENAI_API_KEY="sk-ВАШ_КЛЮЧ"
codex
```

Если Codex просит настройку в конфиге — файл `~/.codex/config.toml`:

```toml
model = "gpt-6.2-sol"
model_provider = "stabion"

[model_providers.stabion]
name = "Stabion AI"
base_url = "https://api.stabion.store/v1"
env_key = "OPENAI_API_KEY"
```

## Cursor

1. `Settings → Models → OpenAI API Key` → вставьте ключ.
2. Включите `Override OpenAI Base URL` → `https://api.stabion.store/v1`.
3. В разделе моделей добавьте нужное имя, например `claude-opus-5-5`, и выберите его.
4. Нажмите `Verify`, чтобы проверить ключ.

## Cline (VS Code)

Настройки Cline → `API Provider: OpenAI Compatible`:

- `Base URL`: `https://api.stabion.store/v1`
- `API Key`: `sk-ВАШ_КЛЮЧ`
- `Model ID`: например `claude-opus-5-5`

## Roo Code (VS Code)

`API Provider: OpenAI Compatible`, адрес `https://api.stabion.store/v1`, ключ и модель — как в Cline.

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
      "apiKey": "sk-ВАШ_КЛЮЧ"
    }
  ]
}
```

## Zed

`settings.json` → секция `language_models`:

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
export OPENAI_API_KEY="sk-ВАШ_КЛЮЧ"
aider --model openai/claude-opus-5-5
```

## Open WebUI

`Admin Panel → Settings → Connections → OpenAI API`:

- `API Base URL`: `https://api.stabion.store/v1`
- `API Key`: `sk-ВАШ_КЛЮЧ`

После сохранения модели подтянутся автоматически.

## curl

```bash
curl https://api.stabion.store/v1/chat/completions \
  -H "Authorization: Bearer sk-ВАШ_КЛЮЧ" \
  -H "Content-Type: application/json" \
  -d '{"model":"claude-opus-5-5","messages":[{"role":"user","content":"hi"}],"max_tokens":50}'
```

---

Не нашли свой инструмент — напишите в [бот поддержки](https://t.me/stabionAPI_support_bot), подскажем настройку.
