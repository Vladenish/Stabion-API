# Images and video in AI tools (MCP)

MCP lets an AI tool use your credits directly: you ask for a picture or a video in the chat and the tool creates it, waits for it and gives you the link. It uses an `sk-...` key from your account, like the API, and spends the same credits as the Studio.

## What you need

An `sk-...` key and credits. Open the **Credits** page, buy credits from your wallet (from 50 credits, $1 = 10 credits), then create a key under **API keys** and copy it (it is shown once).

Server address:

```
https://console.stabion.store/mcp
```

## Keep the key in an environment variable

Send the key as `Authorization: Bearer ...`. Put the key in an environment variable called `MEDIA_API_KEY` instead of typing it into config files you share or commit.

macOS / Linux (add to `~/.zshrc` or `~/.bashrc` to keep it):

```bash
export MEDIA_API_KEY="sk-your-key"
```

Windows PowerShell (keeps it for your user; open a new terminal afterwards):

```powershell
[Environment]::SetEnvironmentVariable("MEDIA_API_KEY", "sk-your-key", "User")
```

## Claude Code

```bash
claude mcp add --transport http media https://console.stabion.store/mcp \
  --header "Authorization: Bearer $MEDIA_API_KEY"
```

Restart Claude Code if it was open, then type `/mcp` to see the `media` server as connected.

## Claude app (custom connector)

Settings → Connectors → **Add custom connector**. Name `media`, address `https://console.stabion.store/mcp`.

The server does not use a sign-in page: it needs the fixed header `Authorization: Bearer ...`. If your app version has a field for a custom header, put it there. If it only offers a sign-in flow, use Claude Code, Cursor or another tool from this page instead.

## Codex

Add to `~/.codex/config.toml`:

```toml
[mcp_servers.media]
url = "https://console.stabion.store/mcp"
bearer_token_env_var = "MEDIA_API_KEY"
```

Start Codex from a terminal where `MEDIA_API_KEY` is set.

## Cursor

`~/.cursor/mcp.json` (or `.cursor/mcp.json` inside a project):

```json
{
  "mcpServers": {
    "media": {
      "url": "https://console.stabion.store/mcp",
      "headers": {
        "Authorization": "Bearer ${env:MEDIA_API_KEY}"
      }
    }
  }
}
```

Then open Cursor settings → Tools and MCP, and switch `media` on.

## VS Code

Create `.vscode/mcp.json`. VS Code asks for the key once and keeps it out of the file:

```json
{
  "inputs": [
    { "type": "promptString", "id": "media-key", "description": "Media API key (sk-...)", "password": true }
  ],
  "servers": {
    "media": {
      "type": "http",
      "url": "https://console.stabion.store/mcp",
      "headers": { "Authorization": "Bearer ${input:media-key}" }
    }
  }
}
```

## Check that it works

Ask your AI tool:

- "Use the media tools to list the image models." — it should call `list_models` and show names with prices such as `from 0.24 credits`.
- "How many media credits do I have left?" — it should call `get_balance` and show `available`.

If both work, try: "Make a picture of a red fox in the snow. Tell me the model and the price first." The assistant should tell you the cost before it spends anything.

## Tools

| Tool | What it does | Spends credits |
|---|---|---|
| `list_models` | Lists image and video models with modes and prices. Optional `type`: `image` or `video` | No |
| `get_model` | Shows the parameters of a model mode (allowed values, defaults) and its price table | No |
| `generate` | Starts a generation: `model`, `prompt`, `mode`, `params`, `request_id`, optional `max_credits`. Quotes the price first and returns `task_id` and `credits_held` | Yes |
| `get_task` | Waits for a generation (up to `wait_seconds`, default 25, max 50) and returns the state and output links | No |
| `cancel_task` | Cancels a generation. Credits are refunded if it had not started | No |
| `get_balance` | Shows credits available, reserved, used and the expiry date | No |

## Good to know

- `generate` needs a unique `request_id`. The assistant creates one. Retrying the same request with the same `request_id` never charges twice.
- Failed generations are refunded automatically.
- Output links are valid for 24 hours. Save what you want to keep.
- You can set a limit by telling the assistant, for example "never spend more than 1 credit on this" (it is sent as `max_credits`).

## Troubleshooting

| Problem | Likely cause | What to do |
|---|---|---|
| `401` or "Authorization: Bearer key is required" | Key missing, mistyped, or the variable is empty in this terminal | Check `echo $MEDIA_API_KEY` (PowerShell: `$env:MEDIA_API_KEY`), restart the tool from that terminal |
| Tool shows no media tools | Wrong address or the server is switched off in the tool | Check the address ends with `/mcp`, then switch the server on and restart |
| `insufficient_credits` | Not enough credits, or they expired | Call `get_balance`, then buy credits. The key keeps working |
| `price_changed` | The live price is higher than the limit | Ask for the price again and confirm a higher limit |
| `rate_limited` | Too many calls in a minute | Wait a minute and try again |
| `content_policy_violation` | The prompt or a file was refused | Change the prompt. Nothing was charged |
| Output link answers `410` | The 24 hours are over | Generate again |

Follow the Telegram channel [@stabion_api](https://t.me/stabion_api) for news, new models and price changes.
