# Машина состояний workflow

Этот документ описывает публичную, очищенную модель машины состояний, лежащую в основе приватного MVP `llm-attribution-workflow-demo`.

Демо основано на приватном backend-first LLM-проекте для атрибуции антикварных предметов. Цель документа — показать архитектуру workflow и инженерные решения без раскрытия приватных деталей реализации, prompts, schemas, пользовательских данных или production credentials.

---

## 1. Ключевая идея

Система спроектирована как backend-controlled workflow, а не как chat-style prompt wrapper.

Пользовательские оболочки, такие как Telegram, будущий Web UI, TG Mini App или MAX, не владеют бизнес-workflow. Они нормализуют действия пользователя в backend events. Backend проверяет текущее состояние, маршрутизирует event, запускает нужный подпроцесс, применяет transition, сохраняет состояние и возвращает пользовательский ответ или artifact.

```text
UI shell event
→ backend event adapter
→ workflow orchestrator
→ transition table
→ subflow / handler
→ workflow outcome
→ persisted workflow state
→ user response / internal step / terminal state
```

LLM используется только внутри выбранных AI-subflows, например для анализа качества фотографий и финальной атрибуции. Она не управляет workflow state, persistence, rendering, delivery или retry/fallback logic.

---

## 2. Диаграмма машины состояний

```mermaid
stateDiagram-v2
    [*] --> AWAITING_OBJECT_TYPE

    AWAITING_OBJECT_TYPE --> AWAITING_MODE: object_type_selected
    AWAITING_MODE --> AWAITING_OBJECT_TYPE: safe_back

    AWAITING_MODE --> AWAITING_MAIN_PHOTOS: mode_selected
    AWAITING_MAIN_PHOTOS --> AWAITING_MODE: safe_back_before_photo_check

    AWAITING_MAIN_PHOTOS --> PHOTO_QUALITY_CHECK: check_photos

    PHOTO_QUALITY_CHECK --> AWAITING_DESCRIPTION: quality_good
    PHOTO_QUALITY_CHECK --> AWAITING_PHOTO_CONFIRMATION: acceptable_with_missing_views
    PHOTO_QUALITY_CHECK --> AWAITING_MAIN_PHOTOS: insufficient_quality
    PHOTO_QUALITY_CHECK --> AWAITING_MAIN_PHOTOS: object_type_mismatch

    AWAITING_PHOTO_CONFIRMATION --> AWAITING_DESCRIPTION: continue_with_current_photos
    AWAITING_PHOTO_CONFIRMATION --> AWAITING_MAIN_PHOTOS: upload_more_photos

    AWAITING_DESCRIPTION --> READY_FOR_INFERENCE: description_valid

    READY_FOR_INFERENCE --> INFERENCE_RUNNING: internal_start
    INFERENCE_RUNNING --> RESULT_VALIDATION: model_output_received

    RESULT_VALIDATION --> RESULT_RENDERING: output_valid
    RESULT_VALIDATION --> INFERENCE_RUNNING: retry_allowed
    RESULT_VALIDATION --> FAILED: validation_failed_max_retries

    RESULT_RENDERING --> DELIVERY: artifacts_created
    DELIVERY --> COMPLETED: delivered

    AWAITING_OBJECT_TYPE --> CANCELLED: cancel
    AWAITING_MODE --> CANCELLED: cancel
    AWAITING_MAIN_PHOTOS --> CANCELLED: cancel
    AWAITING_PHOTO_CONFIRMATION --> CANCELLED: cancel
    AWAITING_DESCRIPTION --> CANCELLED: cancel

    FAILED --> [*]
    CANCELLED --> [*]
    COMPLETED --> [*]
```

Отдельный Mermaid source file находится в `diagrams/workflow-state-machine.mmd`.

---

## 3. Группы состояний

Workflow можно понимать через четыре группы состояний.

### 3.1 Пользовательские состояния

Эти состояния ожидают пользовательского ввода.

| State | Назначение |
|---|---|
| `AWAITING_OBJECT_TYPE` | Пользователь выбирает тип предмета для атрибуции. |
| `AWAITING_MODE` | Пользователь выбирает режим атрибуции. |
| `AWAITING_MAIN_PHOTOS` | Пользователь загружает или заменяет набор фотографий. |
| `AWAITING_PHOTO_CONFIRMATION` | Пользователь подтверждает, продолжать ли с неполными ракурсами или загрузить дополнительные фотографии. |
| `AWAITING_DESCRIPTION` | Пользователь даёт краткое описание предмета. |

### 3.2 Внутренние состояния обработки

Эти состояния выполняются backend без ожидания нового действия пользователя.

| State | Назначение |
|---|---|
| `PHOTO_QUALITY_CHECK` | Проверить пригодность фотографий, полноту ракурсов, соответствие типу предмета и отсутствующие ракурсы. |
| `READY_FOR_INFERENCE` | Подтвердить, что все необходимые входные данные присутствуют перед финальной атрибуцией. |
| `INFERENCE_RUNNING` | Выполнить финальный structured LLM call для атрибуции. |
| `RESULT_VALIDATION` | Провалидировать structured output через backend contracts. |
| `RESULT_RENDERING` | Сформировать deterministic Markdown/PDF artifacts. |
| `DELIVERY` | Доставить сохранённые artifacts в активную UI shell. |

### 3.3 Терминальные состояния

| State | Значение |
|---|---|
| `COMPLETED` | Workflow успешно завершён, пользователь получил результат. |
| `FAILED` | Workflow дошёл до контролируемой ошибки после исчерпания validation/retry/fallback limits. |
| `CANCELLED` | Пользователь отменил workflow до завершения. |

---

## 4. Таблица переходов

В приватной реализации используется явный подход на основе transition table. Ниже приведена очищенная публичная версия.

| Текущее состояние | Event / condition | Handler / subflow | Допустимое следующее состояние |
|---|---|---|---|
| `AWAITING_OBJECT_TYPE` | `object_type_selected` | Настройка объекта | `AWAITING_MODE` |
| `AWAITING_MODE` | `mode_selected` | Настройка режима | `AWAITING_MAIN_PHOTOS` |
| `AWAITING_MAIN_PHOTOS` | `check_photos` | Приём фотографий | `PHOTO_QUALITY_CHECK` |
| `PHOTO_QUALITY_CHECK` | `quality_good` | Политика качества фотографий | `AWAITING_DESCRIPTION` |
| `PHOTO_QUALITY_CHECK` | `acceptable_with_missing_views` | Политика качества фотографий | `AWAITING_PHOTO_CONFIRMATION` |
| `PHOTO_QUALITY_CHECK` | `insufficient_quality` | Политика качества фотографий | `AWAITING_MAIN_PHOTOS` |
| `PHOTO_QUALITY_CHECK` | `object_type_mismatch` | Политика восстановления после ошибки фото | `AWAITING_MAIN_PHOTOS` |
| `AWAITING_PHOTO_CONFIRMATION` | `continue_with_current_photos` | Подтверждение фотографий | `AWAITING_DESCRIPTION` |
| `AWAITING_PHOTO_CONFIRMATION` | `upload_more_photos` | Подтверждение фотографий | `AWAITING_MAIN_PHOTOS` |
| `AWAITING_DESCRIPTION` | `description_valid` | Приём описания | `READY_FOR_INFERENCE` |
| `READY_FOR_INFERENCE` | `internal_start` | Запуск inference | `INFERENCE_RUNNING` |
| `INFERENCE_RUNNING` | `model_output_received` | Анализатор атрибуции | `RESULT_VALIDATION` |
| `RESULT_VALIDATION` | `output_valid` | Валидация результата | `RESULT_RENDERING` |
| `RESULT_VALIDATION` | `retry_allowed` | Retry policy | `INFERENCE_RUNNING` |
| `RESULT_VALIDATION` | `validation_failed_max_retries` | Политика контролируемой ошибки | `FAILED` |
| `RESULT_RENDERING` | `artifacts_created` | Rendering | `DELIVERY` |
| `DELIVERY` | `delivered` | Delivery | `COMPLETED` |

Orchestrator должен отклонять нарушения переходов. Например, `AWAITING_MAIN_PHOTOS → COMPLETED` не является допустимым переходом, даже если ошибочный handler вернёт такой outcome.

---

## 5. Photo quality gate

Шаг проверки качества фотографий — это workflow gate перед финальной атрибуцией. Его задача не только в том, чтобы определить, выглядят ли изображения хорошо. Он определяет, достаточно ли набор фотографий безопасен и полезен для final inference.

Шаг может оценивать:

- пригодность изображения;
- полноту ракурсов;
- missing views;
- object-type mismatch;
- eligible vs excluded photos;
- рекомендуемое следующее действие;
- требуется ли подтверждение пользователя.

Типичные outcomes:

| Photo quality outcome | Workflow decision |
|---|---|
| Хороший и полный набор | Перейти к описанию. |
| Приемлемо, но отсутствует важный ракурс | Запросить подтверждение пользователя. |
| Недостаточное качество | Попросить пользователя загрузить более качественные фотографии. |
| Несоответствие типу предмета | Исключить неподходящие фотографии и запросить корректный набор. |

Финальная атрибуция должна использовать только eligible photos, прошедшие workflow rules.

---

## 6. Внутренний runner

Некоторые состояния не требуют пользовательского ввода. После применения перехода во внутреннее состояние orchestrator может продолжить выполнение через internal runner.

Пример:

```text
AWAITING_MAIN_PHOTOS
→ check_photos
→ PHOTO_QUALITY_CHECK
→ internal runner starts PhotoQuality subflow
→ transition policy decides the next user-facing or terminal state
```

Internal runner должен быть ограничен лимитами, чтобы не допускать бесконечных циклов обработки.

---

## 7. Guardrails

Машина состояний защищена backend guardrails:

- UI shells не могут напрямую изменять workflow state;
- stale callbacks отклоняются;
- unexpected events не меняют состояние молча;
- LLM outputs валидируются перед использованием;
- internal transitions должны быть явно разрешены;
- result rendering и delivery являются deterministic backend responsibilities;
- controlled failure предпочтительнее небезопасного продолжения.

---

## 8. Почему это важно

Простое LLM-демо может напрямую отправлять пользовательский ввод в модель и показывать ответ. В этом проекте используется другой подход.

Workflow спроектирован так, чтобы быть:

- предсказуемым;
- тестируемым;
- расширяемым;
- shell-neutral;
- более безопасным при неполных входных данных;
- устойчивым к malformed LLM outputs;
- готовым к будущим слоям Web, TG Mini App, MAX, payment и hosting.

Ключевой архитектурный принцип:

```text
LLM is a component inside the workflow.
Backend owns the workflow.
```
