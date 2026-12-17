# Frequently asked questions

## Buying and activation

**Do I need an account?**
Yes. Create a free account at [console.stabion.store/signup](https://console.stabion.store/signup) to buy packs and manage keys.

**When does my key start counting down?**
On its **first successful API request**, not at purchase. You can buy a pack today and start in a week.

**Can I buy several packs?**
Yes, each pack is a separate key. Keys are independent: separate allowance, separate validity.

**Is one key enough for several tools?**
Yes. The same `sk-...` key works in Claude Code, Cursor, Codex, SDKs and MCP at the same time. The allowance is shared.

**How many keys can I create for media?**
Up to 10 media keys per account. You can delete any of them at any time.

## Limits and errors

**What does "1 request" mean?**
One API call. On request-based keys some heavier models count as more than one request per call — the check page lists which.

**Do daily limits reset?**
Yes, every day at **00:00 UTC**. The key works again automatically, nothing to reissue.

**I got 429. Am I blocked?**
No. `429` means a limit was reached: the daily quota, the pack allowance, or a short-term rate limit. Read the message — it says which.

**The key stopped working before its expiry date.**
Check the balance first: the allowance may be used up. If the balance is fine, check that you use the right base URL (`/v1` for OpenAI style, no `/v1` for Anthropic style).

**Can I get a refund on unused allowance?**
Refund terms are governed by the service terms at [stabion.store](https://stabion.store). Contact the [support bot](https://t.me/stabionAPI_support_bot).

## Models

**Which models does my key unlock?**
It depends on the pack. The exact list is on the key check page: [stabion.store/check](https://stabion.store/check).

**Do model names differ between packs?**
No. Names are identical across packs; the pack only determines which models are reachable.

**Do you support streaming?**
Yes — `stream: true` works with the OpenAI-compatible endpoint.

**Do you support images and video?**
Yes, through a separate media API with credits. See [media-api.md](media-api.md) and [mcp.md](mcp.md).

## Studio and credits

**What is the Studio?**
A browser page where you paste your key and generate images and videos with your credits — no code. Available at [stabion.store/studio](https://stabion.store/studio).

**How much is a credit?**
$1 = 10 credits. Credits are bought from your wallet in blocks from 50 credits ($5) up to 50,000.

**Do text API keys and media credits mix?**
No. Text packs are counted in tokens, requests or a separate dollar credit. Media generations use the shared media credit balance.

## Privacy and security

**Where do I store the key?**
In an environment variable or a secrets manager. Never commit it to git.

**I leaked my key.**
Delete it in the dashboard and create a new one in its place.

**Why does support ask for the first characters of the key only?**
To identify the account without exposing the key. Never send the full key to anyone, including support.

## Where do I follow updates?

New models, price changes and service announcements are posted in the Telegram channel [@stabion_api](https://t.me/stabion_api). For one-to-one help use the support bot [@stabionAPI_support_bot](https://t.me/stabionAPI_support_bot).
