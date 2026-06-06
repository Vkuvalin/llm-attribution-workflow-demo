# Политика LLM runtime

Этот документ описывает публичную, очищенную политику LLM runtime, лежащую в основе `llm-attribution-workflow-demo`.

Приватный MVP использует LLM как контролируемые компоненты внутри backend workflow. Этот публичный документ объясняет инженерный подход без раскрытия приватных prompts, полных schemas, provider credentials, пользовательских данных или коммерческой логики атрибуции.

---

## 1. Ключевой принцип

Ключевой принцип:

```text
LLM производит структурированный результат для конкретной задачи.
Backend владеет управлением workflow.
```

LLM не управляет:

- состоянием workflow;
- переходами workflow;
- persistence;
- delivery;
- rendering;
- payment или balance logic;
- владением retry/fallback logic;
- user-facing routing.

Backend валидирует output модели, применяет transition policies, сохраняет результаты, рендерит artifacts и доставляет их через активный UI shell.

---

## 2. Позиция runtime внутри workflow

LLM layer используется только внутри отдельных AI subflows.

Основные классы LLM-задач:

| Task | Purpose |
|---|---|
| Photo Quality | Проверить пригодность изображений, покрытие ракурсов, missing views и object-type mismatch перед final inference. |
| Final Attribution | Сформировать структурированный результат атрибуции для выбранного object type. |

Обе задачи являются частью backend workflow. Они не являются независимыми chat-сессиями.

---

## 3. Поток LLM runtime

```mermaid
flowchart TD
    Start[Внутренний шаг workflow] --> Task{Тип LLM-задачи}

    Task --> PQ[Photo Quality]
    Task --> FA[Final Attribution]

    PQ --> PQContext[Context Builder для Photo Quality]
    FA --> FAContext[Context Builder для Attribution]

    PQContext --> EligiblePhotos[Только eligible photos]
    FAContext --> EligiblePhotos

    FAContext --> ObjectType[Object Type]
    ObjectType --> Registry[Attribution Spec Registry]
    Registry --> Prompt[Prompt Template]
    Registry --> Schema[Structured Output Schema]
    Registry --> RendererHint[Renderer / Field Semantics]

    PQContext --> PQPrompt[Photo Quality Prompt]
    PQContext --> PQSchema[Photo Quality Schema]

    PQPrompt --> Provider[LLM Provider API]
    PQSchema --> Provider
    Prompt --> Provider
    Schema --> Provider

    Provider --> RawOutput[Provider Structured Output]
    RawOutput --> Pydantic[Pydantic Validation]

    Pydantic --> Valid{Valid?}

    Valid -->|yes| StructuredResult[Structured Result]
    Valid -->|no| RetryPolicy[Retry / Repair / Controlled Failure Policy]

    StructuredResult --> Persist[Persist Result]
    Persist --> TransitionPolicy[Transition Policy]
    TransitionPolicy --> WorkflowState[Workflow State Update]

    RetryPolicy --> RetryAllowed{Retry allowed?}
    RetryAllowed -->|yes| Provider
    RetryAllowed -->|no| Failed[Controlled Failure]

    Failed --> WorkflowState
```

Отдельный Mermaid-файл с исходником диаграммы находится в `diagrams/llm-runtime-flow.mmd`.

---

## 4. Structured outputs

Runtime строится вокруг structured outputs, а не вокруг свободного текста.

Ожидается, что модель возвращает данные, которые можно валидировать через backend contracts.

Примеры зон ответственности structured output:

```text
photo_quality
missing_views
object_type_match
visible_features
attribution_hypothesis
limitations
confidence
recommendations
```

Публичный demo не раскрывает приватные production schemas. Важный архитектурный тезис: output модели считается ненадежным, пока не пройдет validation.

---

## 5. Backend validation обязательна

Structured output от provider сам по себе недостаточен.

Backend всё равно валидирует результат через Pydantic или эквивалентные runtime contracts.

Validation может проверять:

- обязательные поля;
- типы полей;
- enum/literal values;
- числовые диапазоны;
- непустые обязательные секции;
- несовпадения list vs string;
- object-type specific constraints;
- требования к uncertainty/limitations;
- forbidden или unsupported claims.

Если validation не проходит, workflow не продолжает выполнение молча.

---

## 6. Prompt-only JSON не является production contract

Инструкция в prompt вида:

```text
Return valid JSON.
```

не считается надежным contract.

Предпочтительный подход:

```text
provider-level structured output
+ backend schema validation
+ workflow-level fallback policy
```

Это снижает риск malformed responses, partial JSON, missing fields, type mismatches и некорректного downstream behavior.

---

## 7. Photo quality и final attribution

Photo quality и final attribution — это разные LLM-задачи с разными профилями риска.

### Photo quality

Photo quality task является gate перед final inference.

Она может оценивать:

- пригодность изображения;
- missing views;
- тип ракурса;
- object-type mismatch;
- должен ли пользователь загрузить больше фотографий;
- требуется ли explicit confirmation.

Output должен поддерживать workflow decisions, а не формировать финальный report.

### Final attribution

Final attribution task формирует структурированный аналитический результат.

Он может включать:

- visible features;
- attribution hypothesis;
- condition notes;
- uncertainty;
- limitations;
- recommendations;
- object-type specific fields.

Output должен оставаться grounded in available evidence и не должен завышать certainty.

---

## 8. Только eligible photos

Контекст final attribution должен использовать только фотографии, eligible for inference.

Фотографии могут быть исключены из final inference, если они:

- не соответствуют выбранному object type;
- не прошли quality policy;
- были заменены более поздним валидным набором;
- явно исключены backend recovery logic.

Это предотвращает попадание старых или неверных фотографий в контекст final attribution.

---

## 9. Object-type registry

Final attribution зависит от object type.

Runtime выбирает object-specific behavior через registry/spec pattern:

```text
object_type
→ AttributionSpec
→ prompt template
→ structured output schema
→ renderer behavior
→ eval cases
```

Это позволяет workflow оставаться стабильным, пока attribution logic развивается отдельно для каждого object type.

Примеры object-type families:

```text
icon
cross
folding icon
watch
coin
paper money
jewelry
book
gzhel
```

Публичный demo не раскрывает приватные commercial prompts или полные schemas.

---

## 10. Context builder

Context builder подготавливает model input для конкретной LLM-задачи.

Он должен включать только данные, необходимые для текущей задачи.

Типовые источники context:

- выбранный object type;
- выбранный attribution mode;
- eligible photo references;
- photo quality result;
- пользовательское описание;
- object-specific prompt/schema spec;
- workflow-safe metadata.

Context builder не должен передавать модели internal secrets, payment data, unrelated user information, raw logs или лишние workflow internals.

---

## 11. Retry, repair и controlled failure

LLM output может быть ошибочным.

Типовые failure modes:

- provider timeout;
- malformed или invalid structured output;
- schema validation failure;
- missing required fields;
- unsupported claims;
- task-level inconsistency.

Возможные fallback strategies:

| Failure | Possible policy |
|---|---|
| Provider timeout | Retry with limit / controlled failure. |
| Invalid structured output | Retry with validation feedback. |
| Small deterministic shape issue | Safe repair, если это явно разрешено. |
| Repeated validation failure | Controlled failure. |
| Unsafe or unsupported content | Reject output и остановка unsafe continuation. |

Workflow никогда не должен выполнять retry бесконечно.

---

## 12. Testing и smoke checks

Deterministic tests не должны зависеть от live LLM calls.

Рекомендуемое разделение:

| Check type | Purpose |
|---|---|
| Unit/integration tests | Проверяют backend state machine, transition rules, adapters, validators, renderers. |
| Schema tests | Проверяют local contracts и known fixture outputs. |
| Smoke scripts | Вручную проверяют live provider behavior, когда это нужно. |
| Evals | Сравнивают model quality при изменениях prompt/schema/model. |

Live provider calls должны быть controlled, explicit и отделены от deterministic CI-style tests.

---

## 13. Готовность к evals

Runtime policy спроектирована с учетом evaluation.

Полезные eval dimensions:

- schema pass rate;
- required field completeness;
- hallucination / unsupported claim rate;
- uncertainty handling;
- object-specific rubric score;
- photo quality decision accuracy;
- false pass / false block rate;
- regression after prompt/schema/model changes;
- cost and latency per successful run.

Цель — не просто получить valid response, а сделать model behavior измеримым и сопоставимым во времени.

---

## 14. Граница rendering

LLM не рендерит финальный PDF.

Ожидаемый flow:

```text
validated structured payload
→ deterministic Markdown renderer
→ deterministic PDF renderer
→ persisted artifacts
→ delivery
```

Это делает финальные user-facing reports воспроизводимыми и отделяет их от variability форматирования модели.

---

## 15. Provider и model policy

Приватный MVP использует provider-backed LLM runtime. Provider, model, cost, latency, output quality, image transport и fallback behavior должны быть проверены перед production use.

Публичный demo намеренно не hardcode-ит production provider policy.

Production-grade версия должна оценивать:

- model quality;
- schema adherence;
- latency;
- cost;
- image input support;
- structured output support;
- failure behavior;
- provider availability;
- fallback strategy.

---

## 16. Что намеренно опущено

Этот публичный demo не включает:

- provider credentials;
- production API keys;
- private prompts;
- полные private schemas;
- user images;
- production logs;
- commercial attribution logic;
- чувствительные provider-specific runtime settings.

Цель — показать runtime architecture и reliability boundaries, а не публиковать приватную реализацию.

---

## 17. Summary

LLM runtime policy следует такому pattern:

```text
task-specific context
→ object-specific spec
→ structured LLM call
→ backend validation
→ transition policy
→ persisted workflow result
```

Центральная инженерная идея:

```text
Не доверяйте model output только потому, что он выглядит хорошо отформатированным.
Валидируйте его, оценивайте его и сохраняйте управление workflow на стороне backend.
```
