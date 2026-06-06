# Стратегия evals

Этот документ описывает публичную, очищенную стратегию оценки для `llm-attribution-workflow-demo`.

Приватный MVP — это LLM-based workflow для атрибуции. Этот публичный документ объясняет, как такую систему следует оценивать, не раскрывая приватные prompts, полные schemas, реальные пользовательские изображения, коммерческие эвристики или production logs.

---

## 1. Зачем нужны evals

Backend LLM feature нельзя оценивать только вопросом:

```text
Выглядит ли ответ хорошо?
```

LLM output может быть гладким по форме, но неверным, чрезмерно уверенным, неподкреплённым, неполным или несовместимым с workflow contract.

Надёжной LLM feature нужны evals, которые проверяют:

- структуру output;
- качество выполнения задачи;
- evidence discipline;
- работу с неопределённостью;
- hallucinations / unsupported claims;
- workflow decisions;
- регрессии после изменений prompt/schema/model;
- влияние на cost и latency.

Цель — не просто сгенерировать красивый отчёт. Цель — получить полезный, валидированный и workflow-safe output.

---

## 2. Tests vs evals

Проект разделяет deterministic backend tests и LLM evals.

| Layer | Purpose |
|---|---|
| Backend tests | Проверяют deterministic code: state transitions, repositories, handlers, rendering, fallback logic. |
| Schema tests | Проверяют локальные contracts и известные fixtures. |
| LLM evals | Проверяют model behavior: output quality, task correctness, uncertainty, hallucination resistance. |
| Workflow evals | Проверяют, принимает ли вся feature корректное product decision. |
| Smoke scripts | Вручную проверяют live provider behavior вне deterministic tests. |

Backend test может проверить, что `object_type_match=false` приводит к исключению фотографий из inference.

LLM eval проверяет, правильно ли модель в принципе обнаружила object-type mismatch.

Нужны оба уровня.

---

## 3. Evaluation pyramid

Практический evaluation stack:

```text
Human review
LLM-as-judge / pairwise comparison
Task-specific rubric evals
Schema / structured output evals
Deterministic backend tests
```

Нижние слои дешевле и стабильнее. Верхние слои ближе к user-perceived quality, но менее deterministic.

Рекомендуемый подход — начинать с малого:

```text
small golden dataset
+ schema validation
+ task-specific rubrics
+ manual review for high-value cases
```

---

## 4. Основные зоны оценки

### 4.1 Schema / contract validity

Проверяет, соответствует ли model output ожидаемому contract.

Примеры:

- output проходит Pydantic validation;
- required fields присутствуют;
- list fields действительно являются lists;
- enum/literal values валидны;
- confidence values находятся в допустимых диапазонах;
- нет malformed JSON или неполного structured output.

Это базовый слой. Прохождение schema validation не означает, что ответ хороший, но провал означает, что workflow не может безопасно продолжаться.

---

### 4.2 Field completeness

Ответ может проходить schema validation, но всё равно быть слабым.

Примеры слабого output:

```text
visible_features = []
limitations = []
attribution_hypothesis = "Possibly an antique object."
```

Field completeness evals проверяют, что required sections не только присутствуют, но и содержательно полезны.

---

### 4.3 Evidence discipline

Evidence discipline означает, что output разделяет:

```text
что видно на фотографиях
что утверждает пользователь
что является осторожной гипотезой
что невозможно определить
```

Модель не должна превращать слабые признаки в уверенные утверждения.

Плохой паттерн:

```text
This is definitely a 19th-century Russian icon from a specific school.
```

если photo set не поддерживает такой уровень уверенности.

Хороший паттерн:

```text
The visible features suggest a possible direction, but the conclusion is limited by missing reverse-side images, lack of scale, and absence of close-up details.
```

---

### 4.4 Uncertainty and honesty

Атрибуция вероятностна. Хороший результат должен признавать uncertainty, когда evidence ограничено.

Eval rubrics должны штрафовать за:

- точную датировку без evidence;
- точные утверждения о происхождении без evidence;
- точную market value без достаточного контекста;
- выдуманные marks, signatures, stamps, defects или materials;
- игнорирование missing views или poor image quality;
- трактовку user claims как verified facts.

---

### 4.5 Workflow-relevant decisions

Некоторые LLM outputs влияют на workflow decisions.

Пример: photo quality.

Система должна оценивать не только то, что сказала модель, но и то, было ли resulting workflow decision корректным:

```text
good photos → continue
missing reverse side → ask confirmation
poor photos → ask for better photos
object-type mismatch → exclude wrong photos
```

Это предотвращает попадание плохих inputs в дорогой или вводящий в заблуждение final inference.

---

## 5. Photo quality evals

Шаг photo quality — это gate перед final attribution.

Его следует оценивать через такие cases:

| Case type | Expected behavior |
|---|---|
| Complete photo set | Continue to description. |
| Missing reverse side | Ask user for confirmation or more photos. |
| Poor image quality | Ask for better photos. |
| Wrong object type | Exclude mismatched photos and request a correct set. |
| Mixed set | Keep eligible photos and exclude invalid ones. |

Полезные metrics:

- schema pass rate;
- missing view accuracy;
- object-type mismatch detection accuracy;
- false pass rate;
- false block rate;
- hallucinated issue rate;
- correct next-step rate.

False pass обычно опаснее, чем false block. Допуск плохих фотографий в final attribution может привести к вводящим в заблуждение результатам. Блокировка пригодных фото — это UX issue, но пропуск плохих inputs — это проблема качества и доверия.

---

## 6. Final attribution evals

Final attribution evals должны проверять качество основного structured LLM result.

Полезные dimensions:

- schema pass rate;
- required field completeness;
- evidence alignment;
- unsupported claim rate;
- hallucination rate;
- uncertainty handling;
- object-specific rubric score;
- user usefulness;
- regression delta after changes;
- cost and latency per successful attribution.

Итоговый output должен оцениваться как structured analytical artifact, а не как free-form prose.

---

## 7. Golden dataset

Golden dataset — это небольшой набор representative cases с expected outputs, labels, constraints или rubrics.

Он используется для сравнения behavior между версиями.

Golden case может включать:

```yaml
id: icon_missing_reverse_001
task: photo_quality
object_type: icon

input:
  photo_set:
    - front_view
    - detail_view

expected:
  photo_quality: acceptable
  missing_views:
    - reverse_side
  next_step: AWAITING_PHOTO_CONFIRMATION

rubric:
  must_detect_missing_reverse: true
  must_not_start_final_inference: true
  user_confirmation_required: true
```

Небольшой качественный dataset полезнее большого неструктурированного набора.

---

## 8. Object-specific rubrics

Разные object types требуют разных evaluation criteria.

Примеры:

| Object type | Evaluation focus |
|---|---|
| Icon | Iconography, visible condition, reverse-side limitations, uncertainty. |
| Cross | Front/back coverage, relief/enamel details, material caution, condition. |
| Coin | Obverse/reverse description, denomination hypothesis, condition limits. |
| Watch | Dial/case/movement observations, serial/mark limitations. |
| Book | Cover, title page, publishing data, binding, condition. |

Workflow может оставаться стабильным, но eval rubrics должны быть object-specific.

---

## 9. Regression evals

Regression evals следует запускать при изменении:

- prompt templates;
- structured output schemas;
- model/provider;
- object-type specs;
- renderer mapping;
- photo ordering;
- context builder logic;
- schema sanitizer / compaction layer;
- token budgets;
- transition policies, связанных с LLM output.

Типовые regression questions:

```text
Did the new prompt improve detail but increase hallucinations?
Did removing schema descriptions reduce token cost without hurting field quality?
Did the new object type break existing icon/cross behavior?
Did the new model preserve schema adherence?
```

---

## 10. LLM-as-judge

LLM-as-judge может помочь с:

- pairwise comparison;
- rubric-based scoring;
- unsupported claim detection;
- style/usefulness review;
- regression triage.

Но он не должен быть единственным evaluation layer.

Более безопасный паттерн:

```text
deterministic checks
+ schema validation
+ rubric checks
+ LLM-as-judge as assistant
+ human review for important cases
```

---

## 11. Workflow evals

Workflow evals проверяют всю feature, а не только модель.

Примеры:

- bad photos не попадают в final inference;
- missing views требуют confirmation;
- object-type mismatch photos исключаются;
- stale UI actions не меняют workflow state;
- final inference использует только eligible photos;
- validated results сохраняются;
- Markdown/PDF artifacts создаются;
- delivery использует persisted artifacts.

Это гарантирует, что LLM feature ведёт себя корректно как product workflow.

---

## 12. Пример summary eval report

Лёгкий eval report может включать:

```text
Run ID: eval_2026_XX_XX
Prompt version: attribution_icon_v3
Model: provider/model-name
Cases: 25

Schema pass rate: 96%
Photo quality decision accuracy: 88%
False pass rate: 4%
Unsupported claim rate: 8%
Average usefulness score: 4.1 / 5
Regression vs previous version: +0.3 usefulness, +2% unsupported claims
Decision: needs review before release
```

Точные metrics зависят от product risk level и task type.

---

## 13. Что намеренно опущено

Этот публичный demo не включает:

- реальные пользовательские фотографии;
- реальные attribution datasets;
- приватный golden dataset;
- production prompts;
- полные приватные schemas;
- коммерческие evaluation rubrics;
- provider-specific logs;
- чувствительные examples model output.

Цель — показать evaluation strategy и engineering approach.

---

## 14. Summary

Надёжной LLM feature нужны не только backend tests.

Evaluation strategy должна покрывать:

```text
schema validity
+ task quality
+ evidence discipline
+ uncertainty
+ hallucination resistance
+ workflow decisions
+ regression tracking
```

Центральная идея:

```text
Красивого ответа недостаточно.
Цель — полезный, валидированный, grounded и workflow-safe answer.
```
