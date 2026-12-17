# Errors and troubleshooting

## HTTP status codes

| Code | Meaning | What to do |
|---|---|---|
| `401` | Key is invalid or missing | Check that the header is `Authorization: Bearer sk-...` and the key is complete |
| `403` | Your key has no access to this model | The pack covers only some models — check the list at [stabion.store/check](https://stabion.store/check) |
| `404` | Wrong path | Anthropic style — no `/v1`; OpenAI style — with `/v1` |
| `429` | Limit reached | Daily packs: wait for 00:00 UTC. Request/token packs: allowance is used up |
| `500` / `502` / `503` | Provider-side failure | Retry in a few seconds |
| `529` | Model overloaded | Retry with a delay or switch models |

## Common problems

### "Model not found"
The model name is inexact — case matters. Take the exact name from [models.md](models.md) or from the key check page.

### "Invalid API key"
- The key was copied partially — check that it starts with `sk-` and has no spaces.
- The key has expired — validity is counted from the first request.
- The key belongs to another service — only `api.stabion.store` is supported.

### 401 in Claude Code
Claude Code reads variables prefixed with `ANTHROPIC_`:

```bash
export ANTHROPIC_BASE_URL="https://api.stabion.store"
export ANTHROPIC_AUTH_TOKEN="sk-YOUR_KEY"
```

Not `OPENAI_API_KEY` and not `ANTHROPIC_API_KEY` — it must be `ANTHROPIC_AUTH_TOKEN`.

### 401 in Codex / Cursor
These clients use the **OpenAI style** with `/v1`:

```bash
export OPENAI_BASE_URL="https://api.stabion.store/v1"
export OPENAI_API_KEY="sk-YOUR_KEY"
```

### 403 when calling a model
The pack is limited to a model group. Check the key check page for the models your key unlocks, or buy an "All Models" pack.

### Daily limit
A `429` mentioning the daily limit means the daily quota is used up. On daily packs the limit resets at **00:00 UTC**; the key works again automatically, no reissue needed.

### Expiry
A key stops working 3/7/10/30 days after its **first request**. Check the expiry date at [stabion.store/check](https://stabion.store/check).

## Step-by-step diagnosis

```bash
# 1. Check the key and the model list
curl -s https://api.stabion.store/v1/models \
  -H "Authorization: Bearer sk-YOUR_KEY"

# 2. Minimal request
curl -i https://api.stabion.store/v1/chat/completions \
  -H "Authorization: Bearer sk-YOUR_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"claude-opus-5-5","messages":[{"role":"user","content":"ping"}],"max_tokens":10}'
```

If `models` returns a list, the key is alive and the network is fine. The remaining problem is in the client: base URL, environment variable, or model name.

## Still stuck

Message the [support bot](https://t.me/stabionAPI_support_bot) with the model, the tool, the error text and the first characters of the key (never the full key).

Follow the Telegram channel [@stabion_api](https://t.me/stabion_api) for news, new models and price changes.
