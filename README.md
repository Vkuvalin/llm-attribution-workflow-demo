# LLM Attribution Workflow Demo

> Публичная documentation-first демонстрация закрытого MVP-проекта: backend-controlled LLM workflow для AI-assisted атрибуции антикварных предметов.

Этот репозиторий не является open-source версией коммерческого продукта и не раскрывает private source code, реальные prompts/schemas, пользовательские данные или production secrets. Его цель — показать архитектуру, инженерные решения и подход к построению надежной LLM feature.

---

## 1. Short Summary

**LLM Attribution Workflow Demo** основан на приватном проекте **Antique Attribution AI** — backend-first MVP для первичной AI-атрибуции антикварных предметов.

Система построена не как “чат с моделью” и не как один большой prompt, а как **backend-controlled workflow**:

```text
UI event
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

## 2. What This Demo Shows

Этот demo-repository показывает:

- explicit workflow/state-machine architecture;
- backend-owned transitions, validation, persistence and delivery;
- photo quality gate перед final inference;
- structured LLM outputs и backend Pydantic validation;
- object-type registry/spec approach для расширения под разные предметы;
- deterministic Markdown/PDF rendering поверх structured result;
- separation of concerns между UI shell, workflow, LLM layer, storage и delivery;
- production-oriented design boundaries без публикации приватной реализации.

---

## 3. What Is Intentionally Omitted

Этот публичный репозиторий намеренно не включает:

- private source code закрытого MVP;
- real prompts и full schemas;
- API keys, tokens, provider credentials и `.env`;
- user photos, user data и реальные commercial cases;
- полную payment/balance implementation;
- deployment secrets и production configuration;
- коммерчески чувствительную attribution logic.

Цель репозитория — показать **engineering approach**, а не раскрыть коммерческую реализацию.

---

## 4. Current Private MVP Status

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

## 5. Architecture Overview

```mermaid
flowchart TD
    User[User] --> TG[Telegram UI]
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

## 6. Core Workflow Principle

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
- manual smoke/eval scripts могут использовать real provider only under explicit control.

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
- no direct LLM calls from UI layer.

LLM evals должны проверять:

- schema/contract validity;
- photo quality decisions;
- object type mismatch detection;
- final attribution field completeness;
- evidence discipline;
- uncertainty handling;
- hallucination / unsupported claims;
- regression after prompt/schema/model changes.

Example eval dimensions:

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

## 13. Why This Is Technically Interesting

The project is technically interesting because it treats an LLM feature as a backend workflow system rather than a prompt wrapper.

Key engineering decisions:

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

Implemented in private MVP:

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

## 15. Interview Discussion Points

This demo can be discussed through several engineering angles:

1. Why backend-controlled workflow is safer than one-shot prompting.
2. How state machine architecture helps with reliability and recovery.
3. How structured outputs and Pydantic validation reduce LLM integration risk.
4. How photo quality gate protects final inference quality.
5. How object-type registry supports domain expansion.
6. How deterministic rendering separates product output from probabilistic generation.
7. How evals should be designed for LLM features.
8. How future UI shells can reuse the same backend workflow.

---

## 16. Repository Status

This repository is a **public documentation demo** of a private MVP project.

It is intentionally lightweight and focuses on:

```text
architecture
workflow design
LLM runtime policy
state machine
diagrams
engineering decisions
roadmap
```

It is not intended to run as a standalone product.

---

## 17. License / Disclosure

This repository is published for portfolio and technical discussion purposes.

It does not include private implementation details, real user data, commercial prompts, production schemas, API credentials or deployment secrets.

