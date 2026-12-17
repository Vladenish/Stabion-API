# SDKs and frameworks

## OpenAI SDK — Python

```bash
pip install openai
```

```python
from openai import OpenAI

client = OpenAI(
    base_url="https://api.stabion.store/v1",
    api_key="sk-YOUR_KEY",
)

resp = client.chat.completions.create(
    model="claude-opus-5-5",
    messages=[
        {"role": "system", "content": "Answer briefly and to the point."},
        {"role": "user", "content": "What is an API key?"},
    ],
)
print(resp.choices[0].message.content)
print(resp.usage)
```

## OpenAI SDK — Node.js

```bash
npm install openai
```

```javascript
import OpenAI from "openai";

const client = new OpenAI({
  baseURL: "https://api.stabion.store/v1",
  apiKey: process.env.STABION_KEY,
});

const resp = await client.chat.completions.create({
  model: "claude-opus-5-5",
  messages: [{ role: "user", content: "Hello!" }],
});

console.log(resp.choices[0].message.content);
```

## Streaming

```python
stream = client.chat.completions.create(
    model="claude-opus-5-5",
    messages=[{"role": "user", "content": "Write a haiku about code"}],
    stream=True,
)
for chunk in stream:
    delta = chunk.choices[0].delta.content
    if delta:
        print(delta, end="", flush=True)
```

## Anthropic SDK — Python

Uses the address **without** `/v1`.

```bash
pip install anthropic
```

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

## LangChain

```python
from langchain_openai import ChatOpenAI

llm = ChatOpenAI(
    model="claude-opus-5-5",
    base_url="https://api.stabion.store/v1",
    api_key="sk-YOUR_KEY",
)

print(llm.invoke("Explain the difference between a token and a request").content)
```

## LlamaIndex

```python
from llama_index.llms.openai_like import OpenAILike

llm = OpenAILike(
    model="claude-opus-5-5",
    api_base="https://api.stabion.store/v1",
    api_key="sk-YOUR_KEY",
    is_chat_model=True,
)
print(llm.complete("What is RAG?"))
```

## List models programmatically

```python
models = client.models.list()
for m in models.data:
    print(m.id)
```

The live list of models available to your key — [stabion.store/check](https://stabion.store/check).
