# Внутренний HR-ассистент компании (pet-project)

Telegram-бот поддержки сотрудников: отвечает на вопросы по внутренним регламентам (RAG по базе знаний), умеет вызывать функции (например, «сколько у меня дней отпуска»), а критичные и оффтоп запросы эскалирует на оператора.

## Быстрый старт

Требуется NVIDIA GPU; без GPU эмбеддер откатывается на CPU — работает, но медленно. Готовность: `GET /api/v1/health/ready` → 200.

```bash
cp .env.example .env      # заполнить GEMINI_API_KEY, TELEGRAM_BOT_API_KEY, HF_TOKEN и так далее
docker compose up --build # первый старт скачивает модель эмбеддингов в volume
```

Локально без Docker:

```bash
uv sync
uv run python -m src.main             # API-сервер (вебхук)
uv run python -m src.telegram.polling # либо long polling — без публичного URL
uv run pytest -q                      # тесты (быстрые, офлайн)
RUN_INTEGRATION=1 uv run pytest -m integration -q  # + модель для эмбеддингов на GPU
```

Вебхук регистрируется автоматически на старте, если в `.env` задан `TELEGRAM_WEBHOOK_URL` (публичный URL). `TELEGRAM_WEBHOOK_SECRET` опционален.

Для демо без Telegram:

```bash
curl -X POST localhost:8000/api/v1/chat -H 'Content-Type: application/json' \
  -d '{"chat_id":"demo","user_id":"100001","text":"За сколько дней нужно предупреждать об отпуске?"}'
```

## Документация

- [Архитектура](docs/architecture.md) — Model-Service-Repository, граф агента (LangGraph), безопасность, отказоустойчивость
- [Ограничения](docs/limitations.md) — метрики качества и другие ограничения

## Что реализовано

| Возможность | Где смотреть код |
|---|---|
| RAG: чанкинг Markdown → эмбеддинги ([ai-sage/Giga-Embeddings-instruct](https://huggingface.co/ai-sage/Giga-Embeddings-instruct), 3B, GPU) → FAISS | `rag/chunker.py`, `rag/embedder.py`, `repositories/knowledge_base.py` |
| Агент на LangGraph: классификация → инструменты → retrieval → генерация → эскалация | `agent/graph.py` — узлы и условные рёбра; `agent/nodes.py` — тела узлов и функции |
| LLM `gemini-3.5-flash` (JSON-output) | `agent/llm.py`, схемы ответов — `agent/schemas.py`, промпты — `agent/prompts.py` |
| Инструменты агента: `get_vacation_balance`, `get_user_grade` (заглушка «внешней» HR-системы) | `agent/tools.py` поверх `repositories/hr_system.py` |
| Human-in-the-loop: остановка генерации + `[ESCALATION] ...` в консоль | `AgentNodes.escalate` в `agent/nodes.py` |
| Защита PII в три этапа: классификатор → фильтр индекса → пост-проверка источников | `AgentNodes.classify`, `AgentNodes.retrieve` и `route_after_generate` в `agent/nodes.py`, список закрытых документов — `restricted_sources` в `config.py` |
| Graceful degradation при недоступности API LLM (выдача сырых релевантных фрагментов без LLM) | `AssistantService._degraded_reply` в `services/assistant_service.py`, `LLMUnavailableError` в `exceptions.py` |
| Docker / docker-compose (GPU, кэш модели в volume) | `src/Dockerfile`, `docker-compose.yaml` |
| Smoke-тесты (pytest) | `tests/` |

_Пути в таблице — относительно `src/` (кроме `tests/` и файлов сборки)._
