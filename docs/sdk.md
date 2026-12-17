# SDK и фреймворки

## OpenAI SDK — Python

```bash
pip install openai
```

```python
from openai import OpenAI

client = OpenAI(
    base_url="https://api.stabion.store/v1",
    api_key="sk-ВАШ_КЛЮЧ",
)

resp = client.chat.completions.create(
    model="claude-opus-5-5",
    messages=[
        {"role": "system", "content": "Ты коротко и по делу отвечаешь."},
        {"role": "user", "content": "Что такое API-ключ?"},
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
  messages: [{ role: "user", content: "Привет!" }],
});

console.log(resp.choices[0].message.content);
```

## Стриминг

```python
stream = client.chat.completions.create(
    model="claude-opus-5-5",
    messages=[{"role": "user", "content": "Напиши хайку про код"}],
    stream=True,
)
for chunk in stream:
    delta = chunk.choices[0].delta.content
    if delta:
        print(delta, end="", flush=True)
```

## Anthropic SDK — Python

Использует адрес **без** `/v1`.

```bash
pip install anthropic
```

```python
import anthropic

client = anthropic.Anthropic(
    base_url="https://api.stabion.store",
    api_key="sk-ВАШ_КЛЮЧ",
)

msg = client.messages.create(
    model="claude-opus-5-5",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Привет!"}],
)
print(msg.content[0].text)
```

## LangChain

```python
from langchain_openai import ChatOpenAI

llm = ChatOpenAI(
    model="claude-opus-5-5",
    base_url="https://api.stabion.store/v1",
    api_key="sk-ВАШ_КЛЮЧ",
)

print(llm.invoke("Объясни разницу между токеном и запросом").content)
```

## LlamaIndex

```python
from llama_index.llms.openai_like import OpenAILike

llm = OpenAILike(
    model="claude-opus-5-5",
    api_base="https://api.stabion.store/v1",
    api_key="sk-ВАШ_КЛЮЧ",
    is_chat_model=True,
)
print(llm.complete("Что такое RAG?"))
```

## Список моделей программно

```python
models = client.models.list()
for m in models.data:
    print(m.id)
```

Живой список доступных на вашем ключе моделей — [stabion.store/check](https://stabion.store/check).
