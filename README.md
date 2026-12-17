# Stabion AI — API-доступ к лучшим AI-моделям

[![Website](https://img.shields.io/badge/site-stabion.store-ff6a00)](https://stabion.store)
[![Docs](https://img.shields.io/badge/docs-setup%20guides-blue)](https://stabion.store/docs)
[![Key check](https://img.shields.io/badge/check-key%20status-green)](https://stabion.store/check)
[![Telegram](https://img.shields.io/badge/telegram-@stabionAPI_support_bot-2CA5E0)](https://t.me/stabionAPI_support_bot)
[![License: MIT](https://img.shields.io/badge/license-MIT%20(code%20only)-yellow)](LICENSE)

**Stabion AI** — магазин пакетов API-ключей к топовым AI-моделям: Claude, GPT, DeepSeek, Qwen, GLM, Kimi, MiniMax, MiMo, Doubao.
Один ключ формата `sk-...` работает в любом инструменте — Claude Code, Codex CLI, Cursor, OpenAI SDK, LangChain, curl.

> 💡 Не нужно регистрировать аккаунты у десятка провайдеров и привязывать карты в каждом. Купили пакет → получили ключ → работаете.

---

## Быстрый старт

1. **Купите пакет** — [stabion.store](https://stabion.store). 95 пакетов под разные задачи и бюджеты.
2. **Получите ключ** — начинается с `sk-`, активируется первым запросом.
3. **Вставьте ключ в свой инструмент** — гайды для каждого ниже.
4. **Проверьте остаток** — [stabion.store/check](https://stabion.store/check), без входа в аккаунт.

### Адреса API

| Стиль | Base URL | Используется в |
|---|---|---|
| Anthropic | `https://api.stabion.store` | Claude Code, Anthropic SDK |
| OpenAI | `https://api.stabion.store/v1` | Codex CLI, Cursor, OpenAI SDK, LangChain |

### Проверка ключа прямо из терминала

```bash
curl https://api.stabion.store/v1/models \
  -H "Authorization: Bearer sk-ВАШ_КЛЮЧ"
```

---

## Что продаётся

95 пакетов в четырёх форматах:

| Тип пакета | Что даёт | Для кого |
|---|---|---|
| **Token pack** | Лимит токенов на ключ (50M / 100M / 500M) | Длинные контексты, агенты, кодинг |
| **Request pack** | Фиксированное число запросов (до 10 000) | Чёткий бюджет, предсказуемая нагрузка |
| **Daily request pack** | Запросов в день, обновляется в 00:00 UTC | Продакшн-боты с ровной нагрузкой |
| **Credit pack** | Долларовый кредит, списание по официальным ценам моделей | Плавающая нагрузка на разных моделях |

Цены — от **$0.90** до **$252** за пакет. Полная сетка: [pricing.md](pricing.md) или [stabion.store](https://stabion.store).

Доступные модели: `claude-fable-5-2`, `claude-opus-5-5`, `gpt-6.2-sol`, `deepseek-v4.1-flash`, `qwen4-max`, `glm-5.4`, `kimi-k3.1-pro`, `MiniMax-M4`, `mimo-v2.6-pro`, `doubao-seed-2.1-pro` и другие — 33 модели в каталоге.

---

## Установка в популярные инструменты

### Claude Code
```bash
export ANTHROPIC_BASE_URL="https://api.stabion.store"
export ANTHROPIC_AUTH_TOKEN="sk-ВАШ_КЛЮЧ"
claude
```

### Codex CLI
```bash
export OPENAI_BASE_URL="https://api.stabion.store/v1"
export OPENAI_API_KEY="sk-ВАШ_КЛЮЧ"
codex
```

### Cursor
`Settings → Models → OpenAI API Key` → вставьте ключ, затем в `Override OpenAI Base URL` укажите `https://api.stabion.store/v1`.

### OpenAI SDK (Python)
```python
from openai import OpenAI

client = OpenAI(
    base_url="https://api.stabion.store/v1",
    api_key="sk-ВАШ_КЛЮЧ",
)

resp = client.chat.completions.create(
    model="claude-opus-5-5",
    messages=[{"role": "user", "content": "Привет!"}],
)
print(resp.choices[0].message.content)
```

### Anthropic SDK (Python)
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

Полные гайды со всеми клиентами (Cline, Roo, Continue, Open WebUI, Aider, Zed, MCP) — в [docs/](docs/) или на [stabion.store/docs](https://stabion.store/docs).

---

## Как работает срок действия

Ключ **активируется первым запросом**, а не в момент покупки. Отсчёт валидности (3, 7, 10 или 30 дней) начинается именно тогда — можно купить заранее.

Ключ перестаёт работать, когда:
- закончился лимит токенов / запросов / кредита;
- истёк срок действия;
- исчерпан дневной лимит (сбрасывается в 00:00 UTC — ключ работает снова автоматически).

---

## Поддержка

| Канал | Где |
|---|---|
| 🤖 Telegram-бот поддержки | [@stabionAPI_support_bot](https://t.me/stabionAPI_support_bot) — пишите в любой момент, ответит специалист |
| 📖 Гайды по настройке | [stabion.store/docs](https://stabion.store/docs) |
| 🔍 Проверка ключа | [stabion.store/check](https://stabion.store/check) |

---

## Лицензирование

Код и примеры в этом репозитории (сниппеты, конфиги, curl-команды) — под [MIT](LICENSE).

Тексты, тарифы, логотипы, название **Stabion AI** и домены **stabion.store** / **api.stabion.store** лицензией MIT **не покрываются** — см. [NOTICE](NOTICE.md). Использование этих материалов в собственных продуктах и публикациях требует письменного разрешения.

---

<p align="center">
  <a href="https://stabion.store">Сайт</a> ·
  <a href="https://stabion.store/docs">Документация</a> ·
  <a href="https://stabion.store/check">Проверка ключа</a> ·
  <a href="https://t.me/stabionAPI_support_bot">Поддержка</a>
</p>
