# Модели

Доступный набор моделей зависит от пакета: часть пакетов открывает все модели, часть — только группу.
Точный список для вашего ключа — на [stabion.store/check](https://stabion.store/check).

## Каталог

| Провайдер | Модели |
|---|---|
| Anthropic | `claude-fable-5-1`, `claude-fable-5-2`, `claude-opus-5-5`, `claude-sonnet-5-5` |
| ByteDance / Doubao | `doubao-seed-2.1-lite`, `doubao-seed-2.1-pro` |
| DeepSeek | `deepseek-v4-flash`, `deepseek-v4-flash-0731`, `deepseek-v4-pro`, `deepseek-v4-pro-0813`, `deepseek-v4.1-flash`, `deepseek-v4.1-flash-1017`, `deepseek-v4.1-flash-1214` |
| MiMo | `mimo-v2.6-flash`, `mimo-v2.6-pro` |
| MiniMax | `MiniMax-M3`, `MiniMax-M3.1-Flash`, `MiniMax-M4`, `minimax-m3` |
| Moonshot / Kimi | `kimi-k3`, `kimi-k3.1-pro`, `kimi-k3.1-pro-highspeed` |
| OpenAI | `gpt-6-sol`, `gpt-6.2-sol` |
| Qwen | `qwen3.8-flash`, `qwen3.8-max`, `qwen3.8-max-0902`, `qwen4-max`, `qwen4-max-preview` |
| Z.ai / GLM | `glm-5.2`, `glm-5.3`, `glm-5.3-flash`, `glm-5.4` |

## Как указывать имя модели

Имя модели указывается ровно так, как в списке — в регистре каталога. Для OpenAI-совместимых клиентов иногда нужен префикс провайдера:

```
# OpenAI SDK / curl
model = "claude-opus-5-5"

# Aider (префикс провайдера)
aider --model openai/claude-opus-5-5
```

## Кратко о выборе

| Задача | Модели |
|---|---|
| Кодинг, агенты, длинный контекст | `claude-opus-5-5`, `claude-fable-5-2`, `gpt-6.2-sol` |
| Быстрые и дешёвые задачи | `deepseek-v4.1-flash`, `qwen3.8-flash`, `glm-5.3-flash`, `mimo-v2.6-flash` |
| Мультиязычные, китайский язык | `qwen4-max`, `glm-5.4`, `kimi-k3.1-pro`, `MiniMax-M4` |
| Локальные задачи без больших затрат | `deepseek-v4.1-flash`, `doubao-seed-2.1-lite` |
