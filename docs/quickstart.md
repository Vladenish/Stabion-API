# Быстрый старт

## 1. Купите пакет

Откройте [stabion.store](https://stabion.store), выберите пакет по задаче и бюджету. Помощь в выборе — [pricing.md](../pricing.md).

Форматы: токены, число запросов, запросы в день, долларовый кредит.

## 2. Получите ключ

После оплаты в личном кабинете появится ключ вида:

```
sk-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

Сохраните его в менеджере секретов или в переменной окружения. Не коммитьте ключ в git.

## 3. Сделайте первый запрос

Первый запрос **активирует** ключ и запускает отсчёт срока действия.

```bash
curl https://api.stabion.store/v1/chat/completions \
  -H "Authorization: Bearer sk-ВАШ_КЛЮЧ" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "claude-opus-5-5",
    "messages": [{"role": "user", "content": "Скажи одно слово: работает"}],
    "max_tokens": 20
  }'
```

Ожидаемый ответ — JSON с полем `choices[0].message.content`.

## 4. Проверьте остаток

```bash
curl https://api.stabion.store/v1/models -H "Authorization: Bearer sk-ВАШ_КЛЮЧ"
```

Полный отчёт по ключу — [stabion.store/check](https://stabion.store/check): остаток, срок, доступные модели.

## 5. Подключите свой инструмент

- [Claude Code, Codex, Cursor и другие →](tools.md)
- [OpenAI SDK, Anthropic SDK, LangChain →](sdk.md)

Что-то не работает — [Ошибки и диагностика](troubleshooting.md) или бот поддержки [@stabionAPI_support_bot](https://t.me/stabionAPI_support_bot).
