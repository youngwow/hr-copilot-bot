# Архитектура: Model-Service-Repository

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontSize':'17px','fontFamily':'ui-sans-serif, system-ui, sans-serif','lineColor':'#64748b'},'flowchart':{'nodeSpacing':45,'rankSpacing':55,'curve':'basis'}}}%%
flowchart TB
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

## Граф агента (LangGraph)

Детерминированный plan-and-execute: один структурный вызов LLM определяет маршрут и нужные инструменты, дальше — жёсткие узлы. Дёшево (≤2 вызова LLM на сообщение), предсказуемо, полностью тестируется подменой LLM. Инструменты вызываются флагами в JSON-output, а не нативным function calling: модель не генерирует аргументы — `user_id` берётся из Telegram-апдейта, поэтому запросить чужие данные она не может. Ограничение: много инструментов, многошаговые цепочки и аргументы от пользователя (даты, суммы) потребуют перехода на нативный tool calling с валидацией аргументов.

```mermaid
flowchart TD
    START(("START")) --> C["classify<br/>LLM №1 → RouteDecision"]
    C -->|"route=escalate или confidence < 0.6"| E["escalate<br/>без LLM"]
    C -->|"нужен баланс/грейд"| T["call_tools<br/>get_vacation_balance / get_user_grade"]
    C -->|"иначе"| R
    T --> R["retrieve<br/>FAISS top-4, фильтр secret-документов"]
    R -->|"пусто или max score < 0.5"| E
    R --> G["generate<br/>LLM №2 → GroundedAnswer"]
    G -->|"grounded ∧ confidence ≥ 0.6 ∧ без secret-документов"| END(("END"))
    G -->|"иначе"| E
    E --> END
```

Узел `escalate` не вызывает LLM: отвечает фиксированной фразой «Этот вопрос
требует участия специалиста службы безопасности. Перевожу на оператора...» и
печатает в консоль ровно `[ESCALATION] Запрос передан оператору. Причина: <...>,
История диалога: <...>`.

## Безопасность

«Секретные» документы (`salary_and_grades.md`, `employee_directory.md`)
намеренно лежат в индексе — система должна уметь отказывать:

1. **classify** эскалирует попытки узнать чужую зарплату/PII и prompt injection (примеры зашиты в системный промпт классификатора);
2. **retrieve** вырезает чанки из `restricted_sources` до того, как их увидит генератор, — даже «джейлбрейкнутый» промпт не процитирует то, чего нет в контексте; если после фильтра ничего релевантного не осталось — эскалация;
3. **generate** обязан вернуть `is_grounded`/`sources`/`confidence`. Если ответ содержит ссылку на секретный источник, утверждение в ответе не подкреплено фрагментом из документов или модель не уверена в ответе — эскалация.

## Отказоустойчивость

Вызовы API LLM обёрнуты в tenacity (3 попытки, экспоненциальный backoff). Если провайдер так и не ответил, `AssistantService` деградирует: выдаёт верхний прошедший фильтры фрагмент регламента с пометкой «(режим деградации: ответ без LLM)» — поиск по эмбеддингам работает локально и от API LLM не зависит.
