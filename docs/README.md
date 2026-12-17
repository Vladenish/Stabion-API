# Документация Stabion AI

Всё, что нужно, чтобы начать работать с API-ключом Stabion AI.

| Гайд | Для чего |
|---|---|
| [Быстрый старт](quickstart.md) | Покупка, активация, первый запрос за 3 минуты |
| [Инструменты](tools.md) | Claude Code, Codex CLI, Cursor, Cline, Roo, Continue, Zed, Aider, Open WebUI |
| [SDK и фреймворки](sdk.md) | OpenAI SDK (Python/Node), Anthropic SDK, LangChain, LlamaIndex |
| [Модели](models.md) | Список моделей и как их правильно указывать |
| [Ошибки и диагностика](troubleshooting.md) | Коды ошибок, лимиты, типовые проблемы |
| [Тарифы](../pricing.md) | Сетка пакетов и что выбрать |

## Базовые адреса

```
Anthropic-стиль:  https://api.stabion.store
OpenAI-стиль:     https://api.stabion.store/v1
```

Правило простое: инструмент, который просит «Anthropic base URL» — получает адрес **без** `/v1`. Инструмент, который просит «OpenAI base URL» — получает адрес **с** `/v1`.

## Ключ

- Формат: `sk-...`, выдаётся после покупки пакета.
- Активируется первым запросом.
- Остаток и срок: [stabion.store/check](https://stabion.store/check).
