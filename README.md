# LLM Attribution Workflow Demo

> Публичная документационная демонстрация закрытого MVP-проекта: управляемый бекендом LLM-workflow для AI-assisted атрибуции антикварных предметов.

Этот репозиторий не является open-source-версией коммерческого продукта и не раскрывает приватный исходный код, реальные prompts/schemas, пользовательские данные или production secrets. Его цель — показать архитектуру, инженерные решения и подход к построению надежной LLM-функции.

---

## 1. Краткое описание

**LLM Attribution Workflow Demo** основан на приватном проекте **Antique Attribution AI** — backend-first MVP для первичной AI-атрибуции антикварных предметов.

Система построена не как «чат с моделью» и не как один большой prompt, а как **workflow, управляемый бекендом**:

```text
UI-событие
→ backend event adapter
→ workflow orchestrator
→ transition table
→ subflow
→ structured LLM output
→ Pydantic validation
→ rendering
→ delivery
```

Текущая рабочая оболочка приватного MVP — Telegram. Однако backend workflow спроектирован как shell-neutral слой: будущие Web, Telegram Mini App и MAX-интерфейсы должны переиспользовать те же backend contracts, workflow transitions и application wiring, а не копировать Telegram-specific routing.

---

## 2. Что показывает эта демонстрация

Этот demo-repository показывает:

- явную workflow/state-machine architecture;
- transitions, validation, persistence и delivery, которыми владеет backend;
- photo quality gate перед final inference;
- structured LLM outputs и backend Pydantic validation;
- object-type registry/spec approach для расширения под разные типы предметов;
- deterministic Markdown/PDF rendering поверх structured result;
- separation of concerns между UI shell, workflow, LLM layer, storage и delivery;
- production-oriented design boundaries без публикации приватной реализации.

---

## 3. Что намеренно не включено

Этот публичный репозиторий намеренно не включает:

- приватный исходный код закрытого MVP;
- реальные prompts и полные schemas;
- API keys, tokens, provider credentials и `.env`;
- пользовательские фото, пользовательские данные и реальные commercial cases;
- полную реализацию payment/balance layer;
- deployment secrets и production configuration;
- коммерчески чувствительную attribution logic.

Цель репозитория — показать **engineering approach**, а не раскрыть коммерческую реализацию.

---

## 4. Текущий статус приватного MVP

Приватный MVP реализует end-to-end happy path:

```text
start attribution
→ choose object type
→ choose mode
→ upload photos
→ check photo quality
→ continue / upload more photos
→ provide description
→ final LLM attribution
→ result validation
→ Markdown/PDF rendering
→ delivery
→ completed
```

Текущий UI shell: **Telegram MVP**.

Планируемые surfaces:

```text
Web
Telegram Mini App
MAX
```

Ключевой принцип: новые интерфейсы должны подключаться к backend workflow как event adapters, а не переписывать product logic внутри UI layer.

---

## 5. Обзор архитектуры

```mermaid
flowchart TD
    User[Пользователь] --> TG[Telegram UI]
    User --> Web[Web UI - planned]
    User --> MiniApp[Telegram Mini App - planned]
    User --> Max[MAX - planned]

    TG --> Adapter[Backend Event Adapter]
    Web --> Adapter
    MiniApp --> Adapter
    Max --> Adapter

    Adapter --> App[Application Wiring]
    App --> Orchestrator[Workflow Orchestrator]

    Orchestrator --> Table[Transition Table]
    Orchestrator --> Policies[Transition Policies]
    Orchestrator --> Subflows[Workflow Subflows]

    Subflows --> Setup[Object / Mode Setup]
    Subflows --> PhotoIntake[Photo Intake]
    Subflows --> PhotoQuality[Photo Quality Gate]
    Subflows --> Inference[Final Attribution]
    Subflows --> Validation[Result Validation]
    Subflows --> Rendering[Markdown / PDF Rendering]
    Subflows --> Delivery[Result Delivery]

    PhotoIntake --> Media[Media Staging]
    PhotoQuality --> LLM[Structured LLM Layer]
    Inference --> LLM

    LLM --> Provider[OpenAI-compatible Provider]
    Subflows --> DB[(MVP Storage)]
    Rendering --> Artifacts[Markdown + PDF Artifacts]
    Delivery --> User
```

---

## 6. Базовый принцип workflow

Главный принцип проекта:

```text
WorkflowEvent
→ WorkflowOrchestrator
→ transition rule
→ handler/subflow
→ WorkflowOutcome
→ persisted WorkflowState
```

UI layer не владеет workflow state. UI только нормализует пользовательские действия в backend events.

LLM не управляет:

- workflow transitions;
- persistence;
- delivery;
- retry/fallback logic;
- rendering;
- payment/business decisions.

LLM используется как probabilistic component внутри ограниченных AI-subflows, например:

- photo quality / visual suitability check;
- final attribution / structured analysis.

Backend owns:

- state;
- validation;
- routing;
- transition decisions;
- result persistence;
- rendering;
- delivery.

---

## 7. Workflow State Machine

```mermaid
stateDiagram-v2
    [*] --> AWAITING_OBJECT_TYPE

    AWAITING_OBJECT_TYPE --> AWAITING_MODE: object_type_selected
    AWAITING_MODE --> AWAITING_OBJECT_TYPE: safe_back

    AWAITING_MODE --> AWAITING_MAIN_PHOTOS: mode_selected
    AWAITING_MAIN_PHOTOS --> AWAITING_MODE: safe_back_before_check

    AWAITING_MAIN_PHOTOS --> PHOTO_QUALITY_CHECK: check_photos

    PHOTO_QUALITY_CHECK --> AWAITING_DESCRIPTION: quality_good
    PHOTO_QUALITY_CHECK --> AWAITING_PHOTO_CONFIRMATION: acceptable_with_missing_views
    PHOTO_QUALITY_CHECK --> AWAITING_MAIN_PHOTOS: insufficient_or_mismatch

    AWAITING_PHOTO_CONFIRMATION --> AWAITING_DESCRIPTION: continue_with_current_photos
    AWAITING_PHOTO_CONFIRMATION --> AWAITING_MAIN_PHOTOS: upload_more_photos

    AWAITING_DESCRIPTION --> READY_FOR_INFERENCE: description_valid

    READY_FOR_INFERENCE --> INFERENCE_RUNNING: internal_start
    INFERENCE_RUNNING --> RESULT_VALIDATION: model_output_received

    RESULT_VALIDATION --> RESULT_RENDERING: output_valid
    RESULT_VALIDATION --> FAILED: validation_failed_max_retries

    RESULT_RENDERING --> DELIVERY: artifacts_created
    DELIVERY --> COMPLETED: delivered

    COMPLETED --> [*]
    FAILED --> [*]
```

---

## 8. Photo Quality Gate

Photo quality — это не косметический шаг, а workflow gate перед дорогим final inference.

Он проверяет:

- читаемость и пригодность фото;
- наличие ключевых ракурсов;
- missing views;
- соответствие выбранному object type;
- возможность продолжать с текущими фото;
- необходимость запросить дополнительные фото;
- необходимость заблокировать плохой input.

Пример decision logic:

```text
quality = good
→ continue to description

quality = acceptable + missing views
→ ask user confirmation

quality = insufficient
→ ask for better photos

object type mismatch
→ exclude mismatched photos from inference
```

---

## 9. Structured LLM Runtime

LLM runtime строится вокруг structured outputs и backend validation.

Основные правила:

- LLM response должен быть structured;
- backend всегда валидирует output через Pydantic/contracts;
- prompt-only JSON не считается надежным production-like contract;
- photo quality и final attribution — разные LLM tasks с разными output sizes и token budgets;
- deterministic tests не должны вызывать real LLM/API;
- manual smoke/eval scripts могут использовать real provider только под явным контролем.

---

## 10. Object-Type Registry

Система спроектирована так, чтобы поддерживать разные типы предметов без переписывания общего workflow.

Концепция:

```text
object_type
→ AttributionSpec
→ prompt/schema family
→ photo quality rules
→ final attribution schema
→ renderer behavior
→ eval cases
```

Примеры supported/planned object types в приватном MVP:

```text
icon
cross
folding_icon
watch
coin
paper_money
jewelry
book
gzhel
```

Новый object type должен добавляться через predictable integration points:

- domain labels;
- UI options;
- photo quality expectations;
- final attribution spec;
- renderer behavior;
- scripts/smoke checks;
- tests/evals;
- documentation.

---

## 11. Rendering and Delivery

LLM не рендерит финальный PDF.

Pipeline:

```text
validated structured result
→ deterministic Markdown renderer
→ PDF renderer
→ persisted artifacts
→ delivery layer
```

Это позволяет:

- переиспользовать structured result;
- менять формат вывода без повторного LLM call;
- доставлять artifacts через разные UI shells;
- тестировать rendering отдельно от inference.

---

## 12. Testing and Evaluation Strategy

Проект разделяет deterministic backend tests и LLM evals.

Backend tests проверяют:

- workflow transitions;
- router behavior;
- fallback paths;
- state persistence;
- rendering/delivery logic;
- отсутствие прямых LLM calls из UI layer.

LLM evals должны проверять:

- schema/contract validity;
- photo quality decisions;
- object type mismatch detection;
- final attribution field completeness;
- evidence discipline;
- uncertainty handling;
- hallucination / unsupported claims;
- regression after prompt/schema/model changes.

Примеры eval dimensions:

```text
schema pass rate
missing view accuracy
false pass rate
false block rate
unsupported claim rate
uncertainty handling
object-specific rubric score
```

---

## 13. Почему это технически интересно

Проект технически интересен, потому что рассматривает LLM-функцию как backend workflow system, а не как prompt wrapper.

Ключевые инженерные решения:

- explicit state machine;
- backend-controlled transitions;
- subflow-based workflow composition;
- structured outputs with validation;
- deterministic rendering;
- shell-neutral backend contracts;
- object-type extensibility;
- photo quality gate before expensive inference;
- recovery paths for bad input and object mismatch;
- evaluation-readiness.

---

## 14. Roadmap

Реализовано в приватном MVP:

- Telegram shell;
- backend workflow happy path;
- object type selection;
- mode selection;
- photo upload batch check;
- photo quality gate;
- final LLM attribution;
- Pydantic validation;
- Markdown/PDF rendering;
- delivery artifacts;
- multi-object expansion path.

Planned / in progress:

- Web UI;
- Telegram Mini App;
- MAX integration;
- payment/balance layer;
- stronger persistence for pending uploads;
- hosting/deployment hardening;
- observability/tracing;
- eval dataset and regression runners;
- expanded object-specific rubrics.

---

## 15. Темы для обсуждения на собеседовании

Эту демонстрацию можно обсуждать через несколько инженерных углов:

1. Почему backend-controlled workflow безопаснее, чем one-shot prompting.
2. Как state machine architecture помогает надежности и восстановлению после ошибок.
3. Как structured outputs и Pydantic validation снижают риски LLM-интеграции.
4. Как photo quality gate защищает качество final inference.
5. Как object-type registry поддерживает расширение предметной области.
6. Как deterministic rendering отделяет продуктовый вывод от вероятностной генерации.
7. Как должны проектироваться evals для LLM-функций.
8. Как будущие UI shells могут переиспользовать тот же backend workflow.

---

## 16. Статус репозитория

Этот репозиторий — **публичная документационная демонстрация** приватного MVP-проекта.

Он намеренно легковесный и фокусируется на:

```text
architecture
workflow design
LLM runtime policy
state machine
diagrams
engineering decisions
roadmap
```

Он не предназначен для запуска как standalone product.

---

## 17. License / Disclosure

Этот репозиторий опубликован для портфолио и технического обсуждения.

Он не содержит приватных деталей реализации, реальных пользовательских данных, коммерческих prompts, production schemas, API credentials или deployment secrets.
