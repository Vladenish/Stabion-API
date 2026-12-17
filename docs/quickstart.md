# Quick start

## 1. Buy a pack

Open [stabion.store](https://stabion.store), pick a pack that matches your workload and budget. Help choosing: [pricing.md](../pricing.md).

Formats: tokens, total requests, requests per day, dollar credit.

## 2. Get your key

After payment your key appears in the dashboard:

```
sk-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

Store it in a secrets manager or an environment variable. Never commit a key to git.

## 3. Make your first request

The first request **activates** the key and starts the validity countdown.

```bash
curl https://api.stabion.store/v1/chat/completions \
  -H "Authorization: Bearer sk-YOUR_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "claude-opus-5-5",
    "messages": [{"role": "user", "content": "Reply with one word: works"}],
    "max_tokens": 20
  }'
```

The response is JSON with `choices[0].message.content`.

## 4. Check your balance

```bash
curl https://api.stabion.store/v1/models -H "Authorization: Bearer sk-YOUR_KEY"
```

Full key report — [stabion.store/check](https://stabion.store/check): remaining allowance, expiry date, available models.

## 5. Connect your tool

- [Claude Code, Codex, Cursor and others →](tools.md)
- [OpenAI SDK, Anthropic SDK, LangChain →](sdk.md)

Something is broken — see [Errors and troubleshooting](troubleshooting.md) or the support bot [@stabionAPI_support_bot](https://t.me/stabionAPI_support_bot).

Follow the Telegram channel [@stabion_api](https://t.me/stabion_api) for news, new models and price changes.
