# Внутренний HR-ассистент компании (pet-project)

Telegram-бот поддержки сотрудников: отвечает на вопросы по внутренним регламентам (RAG по базе знаний), умеет вызывать функции (например, «сколько у меня дней отпуска»), а критичные и оффтоп запросы эскалирует на оператора.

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

Пути в таблице — относительно `src/` (кроме `tests/` и файлов сборки).

## Быстрый старт

Требуется NVIDIA GPU; без GPU эмбеддер падает на CPU — работает, но медленно. Готовность: `GET /api/v1/health/ready` → 200.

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
RUN_INTEGRATION=1 uv run pytest -m integration -q  # + реальный эмбеддер на GPU
```

Вебхук регистрируется автоматически на старте, если в `.env` заданы `TELEGRAM_WEBHOOK_URL` (публичный URL) и `TELEGRAM_WEBHOOK_SECRET`. 

Для демо без Telegram:

```bash
curl -X POST localhost:8000/api/v1/chat -H 'Content-Type: application/json' \
  -d '{"chat_id":"demo","user_id":"100001","text":"За сколько дней нужно предупреждать об отпуске?"}'
```

## Архитектура: Model-Service-Repository

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontSize':'17px','fontFamily':'ui-sans-serif, system-ui, sans-serif','lineColor':'#64748b'},'flowchart':{'nodeSpacing':45,'rankSpacing':55,'curve':'basis'}}}%%
flowchart TB
      direction LR
      TG["Telegram"] -->|"webhook"| API["FastAPI<br/><b>/telegram/webhook</b>"]
      CURL["curl / демо"] --> CHAT["<b>POST /chat</b>"]

    API -->|"BackgroundTasks"| DISP["aiogram Dispatcher"]
    DISP --> AS
    CHAT --> AS

      AS["<b>AssistantService</b><br/><i>деградация без LLM</i>"] --> GRAPH["<b>LangGraph-агент</b><br/>classify → tools → retrieve → generate"]
      AS -.-> MEM["InMemoryDialogMemory"]

    GRAPH -->|"structured JSON"| GEMINI["gemini-3.5-flash"]
    GRAPH --> KB["FaissKnowledgeBase<br/>Giga-Embeddings 3B"]
    GRAPH --> HR["StubHRSystem<br/><i>баланс, грейд</i>"]
    KB --> DATA[("data/*.md<br/>6 документов")]

    classDef ext fill:#fde68a,stroke:#b45309,color:#111
    classDef svc fill:#dbeafe,stroke:#1d4ed8,color:#111
    classDef store fill:#e5e7eb,stroke:#4b5563,color:#111
    class TG,CURL,GEMINI ext
    class API,CHAT,DISP,AS,GRAPH,KB,HR svc
    class DATA,MEM store
```

### Граф агента (LangGraph)

Детерминированный plan-and-execute: один структурный вызов LLM определяет маршрут и нужные инструменты, дальше — жёсткие узлы. Дёшево (≤2 вызова LLM на сообщение), предсказуемо, полностью тестируется подменой LLM. Инструменты вызываются флагами в JSON-output, а не нативным function calling: модель не генерирует аргументы — `user_id` берётся из Telegram-апдейта, поэтому запросить чужие данные она не может. Ограничение: много инструментов, многошаговые цепочки и аргументы от пользователя (даты, суммы) потребуют перехода на нативный tool calling с валидацией аргументов.

```mermaid
flowchart TD
    START(("START")) --> C["classify\nLLM №1 → RouteDecision"]
    C -->|"route=escalate или confidence < 0.6"| E["escalate\nбез LLM"]
    C -->|"нужен баланс/грейд"| T["call_tools\nget_vacation_balance / get_user_grade"]
    C -->|"иначе"| R
    T --> R["retrieve\nFAISS top-4, фильтр secret-документов"]
    R -->|"пусто или max score < 0.5"| E
    R --> G["generate\nLLM №2 → GroundedAnswer"]
    G -->|"grounded ∧ confidence ≥ 0.6 ∧ без secret-документов"| END(("END"))
    G -->|"иначе"| E
    E --> END
```

Узел `escalate` не вызывает LLM: отвечает фиксированной фразой «Этот вопрос
требует участия специалиста службы безопасности. Перевожу на оператора...» и
печатает в консоль ровно `[ESCALATION] Запрос передан оператору. Причина: <...>,
История диалога: <...>`.

### Безопасность

«Секретные» документы (`salary_and_grades.md`, `employee_directory.md`)
намеренно лежат в индексе — система должна уметь отказывать:

1. **classify** эскалирует попытки узнать чужую зарплату/PII и prompt injection (примеры зашиты в системный промпт классификатора);
2. **retrieve** вырезает чанки из `restricted_sources` до того, как их увидит генератор, — даже «джейлбрейкнутый» промпт не процитирует то, чего нет в контексте; если после фильтра ничего релевантного не осталось — эскалация;
3. **generate** обязан вернуть `is_grounded`/`sources`/`confidence`; Если ответ содержит ссылку на секретный источник, утверждение в ответе не подкреплено фрагментом из документов или модель не уверена в ответе — эскалация.

### Отказоустойчивость

Вызовы API LLM обёрнуты в tenacity (3 попытки, экспоненциальный backoff). Если провайдер так и не ответил, `AssistantService` деградирует: выдаёт верхний прошедший фильтры фрагмент регламента с пометкой «(режим деградации: ответ без LLM)» — поиск по эмбеддингам
работает локально и от API LLM не зависит.

## Тесты

`uv run pytest -q` — быстрые и офлайн: LLM подменяется скриптованными
`RouteDecision`/`GroundedAnswer`, эмбеддер — детерминированным bag-of-stems,
Telegram — фейковыми bot/dispatcher. Покрыто: health-чек отвечает 200; векторная база строится по реальным `data/*.md` и на вопрос про отпуск возвращает чанк из `leave_policy.md` без участия LLM; инструменты возвращают `int`; плюс маршрутизация графа по всем пяти демо-сценариям, точный формат `[ESCALATION]`, дедупликация вебхука, деградация. Одиночный `integration`-тест (флаг `RUN_INTEGRATION=1`) повторяет проверку релевантности на настоящем Giga-Embeddings.

## Ограничения

- Самое сильное органичение: данные (на которых можно измерить качество HR-ассистента компании) не собираются. Нет метрики, которая бы отвечала насколько Telegram-бот полезный или бесполезный.
- Необходимо скрывать личные данные перед отправкой в API LLM. Предлагаемое решение: regex и NER-детектор.
- Диалоговая память, дедупликация и «HR-система» — в памяти процесса: при перезапуске данные теряются (предлагаемое решение — Redis/PostgreSQL).
- Обработка после ACK живёт в том же процессе (`BackgroundTasks`): при падении процесса update теряется (предлагаемое решение — RabbitMQ).
- Индекс пересобирается на каждом старте (~30 с на GPU для 6 документов).
- Классификация каждого сообщения ходит в API LLM. Предлагаемое решение: заменить классификацию на более дешевую модель (собрать логи, разметить их, и дистиллировать в дешевую модель типа LogReg + TF-IDF / BERT / Giga-Embeddings-instruct).
- API Rate Limits при пиковых нагрузках. Если компания слишком большая и возможно всплески до 33 запросов в секунду к стороннему API (Gemini), то это почти гарантированно приведет к ошибкам 429 Too Many Requests на стандартных тирах квот.
- Монолит, а не микросервисная архитектура: если будет ошибка на стороне генерации эмбеддингов (OOM, например), то это приведет к падению всего приложения. По-хорошему, инференс эмбеддингов должен быть вынесен в отдельный микросервис.
- Расход токенов сейчас не фиксируются.
- `is_grounded` — самооценка модели, а не проверка. Модель, которая галлюцинирует, может с тем же успехом галлюцинировать и `is_grounded=true`.
