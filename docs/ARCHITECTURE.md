# Обзор архитектуры

Этот документ описывает публичную, очищенную архитектуру `llm-attribution-workflow-demo`.

Демо основано на приватном backend-first MVP для LLM-атрибуции. Публичный репозиторий сфокусирован на архитектуре и инженерных решениях, а не на публикации приватного исходного кода, production prompts, полных schemas, пользовательских изображений или деталей коммерческой реализации.

---

## 1. Высокоуровневое позиционирование

Система не спроектирована как chatbot wrapper вокруг одного LLM call.

Она спроектирована как backend-controlled LLM workflow:

```text
UI shell
→ backend event
→ workflow orchestrator
→ transition table
→ subflow
→ structured output / deterministic processing
→ validation
→ persisted result
→ rendered artifacts
→ delivery
```

Текущий приватный MVP использует Telegram как рабочий UI shell. Однако Telegram не является ядром архитектуры. Будущие оболочки, такие как Web UI, Telegram Mini App и MAX, должны переиспользовать те же backend contracts, workflow, state machine и application wiring.

---

## 2. Архитектурная диаграмма

```mermaid
flowchart TD
    User[User] --> Shells[UI Shells]

    subgraph UI["UI shells / carrier layers"]
        TG[Telegram MVP]
        Web[Web UI - planned]
        Mini[Telegram Mini App - planned]
        Max[MAX - planned]
    end

    Shells --> TG
    Shells --> Web
    Shells --> Mini
    Shells --> Max

    TG --> Adapter[Backend Event Adapter]
    Web --> Adapter
    Mini --> Adapter
    Max --> Adapter

    Adapter --> Orchestrator[Workflow Orchestrator]

    subgraph Workflow["Backend workflow layer"]
        Orchestrator --> Router[Router]
        Orchestrator --> Table[Transition Table]
        Orchestrator --> Policies[Transition Policies]
        Orchestrator --> Runner[Internal Step Runner]
        Orchestrator --> Outcomes[WorkflowOutcome Contract]
    end

    Router --> Subflows[Workflow Subflows]

    subgraph SubflowLayer["Subflows"]
        ObjectSetup[Object Setup]
        ModeSetup[Mode Setup]
        PhotoIntake[Photo Intake]
        PhotoQuality[Photo Quality Gate]
        Description[Description Intake]
        Inference[Final Attribution]
        Validation[Result Validation]
        Rendering[Result Rendering]
        Delivery[Delivery]
    end

    Subflows --> ObjectSetup
    Subflows --> ModeSetup
    Subflows --> PhotoIntake
    Subflows --> PhotoQuality
    Subflows --> Description
    Subflows --> Inference
    Subflows --> Validation
    Subflows --> Rendering
    Subflows --> Delivery

    PhotoIntake --> Media[Media Staging / Image Transport]
    PhotoQuality --> LLM[Structured LLM Layer]
    Inference --> LLM

    subgraph LLMRuntime["LLM runtime"]
        LLM --> Context[Context Builder]
        Context --> Registry[Object Type Registry]
        Registry --> Spec[Attribution Spec]
        Spec --> Prompt[Prompt Template]
        Spec --> Schema[Structured Output Schema]
        Prompt --> Provider[LLM Provider API]
        Schema --> Provider
        Provider --> Pydantic[Pydantic Validation]
    end

    Pydantic --> Validation
    Rendering --> Artifacts[Markdown / PDF Artifacts]
    Delivery --> Shells

    subgraph Storage["Persistence / storage"]
        DB[(Workflow DB)]
        Files[(Artifacts / media storage)]
    end

    Orchestrator --> DB
    PhotoIntake --> DB
    PhotoIntake --> Files
    Rendering --> Files
    Delivery --> Files
```

Отдельный Mermaid source file находится в `diagrams/architecture-overview.mmd`.

---

## 3. Ключевой архитектурный принцип

Ключевой принцип:

```text
LLM is a component inside the workflow.
Backend owns the workflow.
```

LLM может анализировать фотографии, классифицировать ракурсы, формировать structured attribution output или помогать суммировать неопределённость. Но LLM не владеет:

- workflow state;
- state transitions;
- persistence;
- retry/fallback logic;
- rendering;
- delivery;
- payment/balance logic;
- UI routing.

Такое разделение упрощает тестирование, отладку, расширение и production-like hardening системы.

---

## 4. UI shells / carrier layers

UI shell отвечает только за взаимодействие с пользователем.

Текущая оболочка:

```text
Telegram MVP
```

Планируемые / будущие оболочки:

```text
Web UI
Telegram Mini App
MAX
```

Все оболочки должны соблюдать одну и ту же границу:

```text
UI action
→ normalized backend event
→ backend workflow
```

UI layer не должен напрямую изменять workflow state, вызывать LLM, рендерить финальные отчёты или принимать решения о workflow transitions.

Это сохраняет backend workflow shell-neutral.

---

## 5. Backend event adapter

Backend event adapter преобразует UI-specific events во внутренние workflow events.

Примеры:

```text
Telegram callback
→ object_type_selected

Telegram photo batch confirmation
→ check_photos

User text message
→ description_submitted
```

Adapter — это translation layer, а не слой business logic.

Его задача — нормализовать input и передать event в workflow orchestrator.

---

## 6. Workflow orchestrator

Workflow orchestrator — это верхнеуровневый controller workflow.

Он отвечает за:

- загрузку текущего workflow state;
- передачу events через router;
- запуск выбранного handler/subflow;
- validation возвращённого outcome;
- проверку allowed transitions;
- применение state updates;
- запуск internal steps;
- логирование workflow transitions;
- возврат user-facing response или artifact delivery action.

Orchestrator не выполняет все задачи самостоятельно. Он координирует специализированные компоненты.

---

## 7. Router and transition table

Router отвечает на вопрос:

```text
Given current_state + event, which handler/subflow should run?
```

Transition table отвечает на вопрос:

```text
Which transitions are allowed?
```

Вместе они предотвращают неконтролируемые изменения workflow.

Например, если текущее состояние — `AWAITING_MAIN_PHOTOS`, валидный путь после проверки фотографий ведёт к `PHOTO_QUALITY_CHECK`, а не напрямую к `COMPLETED`.

Если handler возвращает invalid next state, orchestrator должен отклонить outcome или перевести workflow в controlled failure.

---

## 8. Transition policies

Некоторые шаги workflow зависят от локальных AI-результатов или business outcomes.

Пример: `PHOTO_QUALITY_CHECK`.

Возможные локальные outcomes:

```text
photo_quality = good
photo_quality = acceptable + missing_views
photo_quality = insufficient
object_type_match = false
```

Transition policy преобразует эти локальные результаты в workflow decisions:

```text
good
→ AWAITING_DESCRIPTION

acceptable + missing_views
→ AWAITING_PHOTO_CONFIRMATION

insufficient
→ AWAITING_MAIN_PHOTOS

object_type mismatch
→ exclude mismatched photos and return to AWAITING_MAIN_PHOTOS
```

Это отделяет AI-specific decisions от глобальной workflow orchestration.

---

## 9. Subflows

Workflow разделён на subflows. Каждый subflow имеет сфокусированную ответственность и возвращает structured outcome.

Representative subflows:

| Subflow | Responsibility |
|---|---|
| Object Setup | Сохранить выбранный object type и подготовить attribution route. |
| Mode Setup | Сохранить выбранный attribution mode и access-sensitive settings. |
| Photo Intake | Принять photo batch, проверить базовые media constraints и зарегистрировать photo references. |
| Photo Quality Gate | Проанализировать usability фотографий, view coverage, missing views и object-type match. |
| Description Intake | Проверить и сохранить user-provided description. |
| Final Attribution | Собрать context и вызвать structured LLM attribution path. |
| Result Validation | Проверить structured model output и применить retry/repair/failure policy. |
| Result Rendering | Преобразовать validated structured payload в deterministic Markdown/PDF artifacts. |
| Delivery | Доставить persisted artifacts через текущий UI shell. |

Subflows не должны владеть всем workflow. Они выполняют работу и возвращают outcome. Orchestrator применяет global transitions.

---

## 10. LLM runtime layer

LLM runtime используется для отдельных AI tasks, прежде всего:

```text
photo quality analysis
final attribution
```

Публичное demo намеренно не раскрывает private prompts или full production schemas.

Runtime pattern:

```text
context builder
→ object type registry
→ attribution spec
→ prompt/schema selection
→ structured LLM call
→ backend Pydantic validation
→ persisted structured result
```

Важные правила:

- provider-level structured output предпочтительнее prompt-only JSON;
- backend validation обязательна;
- model output не считается доверенным, пока не прошёл validation;
- photo quality и final attribution имеют разные task profiles и token budgets;
- deterministic tests не должны зависеть от live LLM calls.

---

## 11. Object type registry

Attribution behavior зависит от object type.

Registry/spec approach позволяет системе поддерживать несколько domain-направлений без переписывания workflow под каждый новый тип.

Концептуально:

```text
object_type
→ AttributionSpec
→ schema / prompt / renderer behavior
→ object-specific validation and eval cases
```

Примеры поддерживаемых или планируемых object-type families:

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

Workflow остаётся стабильным, пока object-specific attribution logic развивается через specs и registries.

---

## 12. Media staging and image transport

Photo-based LLM analysis часто требует image transport layer, доступный provider-у.

Архитектура рассматривает media staging как backend concern, а не UI concern.

Photo pipeline концептуально выглядит так:

```text
UI image upload
→ backend photo reference
→ local precheck
→ media staging / provider-accessible image URL
→ LLM photo quality or attribution call
```

Images, которые не проходят basic precheck, не должны попадать в staging или отправляться в LLM.

Mismatched или rejected photos при необходимости могут оставаться в history, но должны исключаться из final inference.

---

## 13. Persistence and artifacts

Backend сохраняет workflow state, photo metadata, attribution results и rendered artifacts.

Final delivery layer должен использовать persisted artifacts, а не заново генерировать отчёты внутри UI shell.

Typical flow:

```text
validated structured payload
→ persisted result
→ Markdown rendering
→ PDF rendering
→ artifact paths
→ delivery
```

Это сохраняет rendering deterministic и отделённым от LLM.

---

## 14. Reliability boundaries

Архитектура построена вокруг reliability boundaries:

| Risk | Boundary |
|---|---|
| Bad user input | Backend validation и fallback paths. |
| Incomplete photo set | Photo quality gate и confirmation step. |
| LLM malformed output | Structured output + Pydantic validation. |
| Unsupported transition | Transition table и orchestrator validation. |
| UI shell drift | Backend event contracts. |
| Wrong object type photos | Object-type mismatch recovery и exclusion from inference. |
| Rendering inconsistency | Deterministic rendering layer. |
| Live API instability | Manual smoke checks, отделённые от deterministic tests. |

---

## 15. What is intentionally omitted

Это public demo не включает:

- private production source code;
- real prompts и full schemas;
- user photos или user data;
- API keys или deployment secrets;
- payment/balance implementation;
- commercial attribution logic;
- provider-specific operational credentials.

Цель — показать architecture и engineering approach, а не публиковать private implementation.

---

## 16. Summary

Эта архитектура демонстрирует production-oriented pattern для LLM features:

```text
UI shell events
→ backend-controlled workflow
→ explicit state machine
→ AI subflows
→ structured outputs
→ validation
→ deterministic rendering
→ artifact delivery
```

Центральная идея:

```text
Do not build an LLM feature as a single prompt call.
Build it as a controlled backend workflow where the LLM is one component.
```
