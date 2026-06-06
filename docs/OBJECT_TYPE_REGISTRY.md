# Реестр типов предметов

Этот документ описывает публичную, очищенную концепцию реестра типов предметов в `llm-attribution-workflow-demo`.

Приватный MVP поддерживает несколько доменов атрибуции. Публичная демонстрация не раскрывает приватные коммерческие промпты, полные схемы или объектно-специфичную логику атрибуции. Вместо этого документ объясняет, как типы предметов интегрируются в backend workflow без переписывания всей системы.

---

## 1. Основная идея

Workflow не должен быть жёстко зашит под один тип предмета.

Вместо этого выбранный тип предмета маршрутизирует систему к спецификации атрибуции:

```text
selected object_type
→ object type registry
→ attribution spec
→ photo quality rules
→ prompt/schema selection
→ structured LLM call
→ result validation
→ object-specific rendering
```

Workflow остаётся стабильным, а объектно-специфичная логика развивается через записи registry/spec.

---

## 2. Почему это важно

Простая prompt-based демонстрация может обрабатывать один узкий кейс.

Product-like LLM-система атрибуции должна поддерживать разные категории предметов с разными:

- терминологией;
- требованиями к фотографиям;
- визуальными признаками;
- критериями атрибуции;
- полями structured output;
- правилами работы с неопределённостью;
- секциями рендера;
- оценочными рубриками.

Например, икона, крест, часы, монета и книга не требуют одинаковой схемы атрибуции или одинаковых ожиданий к качеству фото.

Registry pattern сохраняет систему расширяемой.

---

## 3. Диаграмма registry

```mermaid
flowchart TD
    Start[Выбранный тип предмета] --> Registry[Object Type Registry]

    Registry --> Spec[Attribution Spec]

    Spec --> Labels[Публичные labels / UI-текст]
    Spec --> PhotoRules[Правила качества фото]
    Spec --> Prompt[Prompt template]
    Spec --> Schema[Structured output schema]
    Spec --> Renderer[Renderer mapping]
    Spec --> Evals[Object-specific eval cases]

    PhotoRules --> PQ[Photo Quality Gate]
    Prompt --> Context[Attribution Context Builder]
    Schema --> Context

    Context --> LLM[Structured LLM Call]
    LLM --> Validation[Pydantic validation]

    Validation --> Result[Structured Attribution Result]
    Result --> Renderer
    Renderer --> Markdown[Markdown artifact]
    Renderer --> PDF[PDF artifact]

    Evals --> Regression[Regression checks]
    Regression --> Spec

    NewType[Новый тип предмета] --> Checklist[Implementation checklist]
    Checklist --> Registry
    Checklist --> Labels
    Checklist --> PhotoRules
    Checklist --> Prompt
    Checklist --> Schema
    Checklist --> Renderer
    Checklist --> Evals
```

Отдельный Mermaid source file находится в `diagrams/object-type-registry-flow.mmd`.

---

## 4. Спецификация атрибуции

Attribution spec — это объектно-специфичная конфигурация и contract, который используется backend.

Очищенная концептуальная spec может включать:

```text
object_type
public label
photo quality expectations
prompt template reference
structured output schema reference
renderer mapping
eval case group
```

Приватный MVP может содержать более насыщенную объектно-специфичную логику. Эта публичная демонстрация описывает только pattern.

---

## 5. Поддерживаемые / планируемые семейства типов предметов

Приватный проект был расширен за пределы одного proof-of-concept типа предмета.

Репрезентативные семейства типов предметов:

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

Точные приватные схемы, промпты и field-level логика атрибуции намеренно не раскрываются.

---

## 6. Точки интеграции для нового типа предмета

Добавление нового типа предмета — это не просто добавление кнопки.

Новый тип предмета может затрагивать несколько слоёв:

| Слой | Что может потребовать изменения |
|---|---|
| Domain | Enum / identifier / labels для типа предмета. |
| UI shell | Label выбора типа предмета и user-facing copy. |
| Photo Quality | Обязательные или рекомендуемые ракурсы. |
| LLM Runtime | Prompt и structured output schema. |
| Context Builder | Объектно-специфичные поля и порядок входных данных. |
| Validation | Schema и business constraints. |
| Rendering | Секции и labels для Markdown/PDF. |
| Evals | Golden cases и object-specific rubric. |
| Docs | Обновления registry / roadmap / disclosure. |

Цель — сделать эти точки интеграции явными и повторяемыми.

---

## 7. Пример implementation checklist

Упрощённый checklist для добавления нового типа предмета:

```text
1. Add object type identifier.
2. Add public label and UI text.
3. Define photo quality expectations.
4. Define structured output contract.
5. Define prompt/spec reference.
6. Register the object type in the attribution registry.
7. Add renderer mapping.
8. Add minimal smoke/eval cases.
9. Update documentation.
10. Validate the end-to-end workflow.
```

Такой checklist снижает риск частичного добавления типа предмета.

---

## 8. Photo quality для разных типов предметов

Ожидания к качеству фото зависят от типа предмета.

Примеры:

| Тип предмета | Важные ракурсы |
|---|---|
| Икона | Лицевая сторона, оборот, детали, зоны состояния/повреждений. |
| Крест | Лицевая сторона, оборот, рельеф/детали, масштаб при наличии. |
| Часы | Циферблат, задняя крышка корпуса, механизм, клейма/серийные номера при наличии. |
| Монета | Аверс, реверс, гурт при релевантности, масштаб/состояние. |
| Книга | Обложка, титульный лист, выходные данные, переплёт, состояние. |

Система не должна считать, что у всех предметов одинаковые визуальные требования.

Photo quality output должен поддерживать workflow decisions, например:

```text
continue to description
ask for missing view
ask for better photos
exclude mismatched photos
```

---

## 9. Structured output для разных типов предметов

Разные типы предметов могут требовать разных секций output.

Generic attribution report может включать:

```text
visible_features
attribution_hypothesis
condition_notes
limitations
confidence
recommendations
```

Object-specific schemas могут добавлять специализированные поля.

Например:

```text
icon → iconography, board/ground, reverse-side limitations
cross → form, side coverage, relief/enamel notes
coin → obverse/reverse description, denomination hypothesis, condition limits
watch → dial/case/movement observations, serial/mark limitations
```

Публичная демонстрация намеренно не раскрывает полные приватные схемы.

---

## 10. Renderer mapping

LLM не рендерит финальный отчёт напрямую.

Renderer преобразует validated structured payloads в deterministic Markdown/PDF artifacts.

Object-specific renderer mapping может определять:

- порядок секций;
- labels;
- optional sections;
- warnings;
- uncertainty notes;
- object-specific terminology.

Это сохраняет итоговую delivery согласованной даже тогда, когда базовый LLM output варьируется внутри structured contract.

---

## 11. Eval cases для разных типов предметов

У каждого типа предмета должны быть собственные evaluation cases.

Полезные группы кейсов:

```text
complete input
missing required/recommended view
poor image quality
object type mismatch
contradictory user description
low evidence / uncertainty required
high hallucination risk
regression after prompt/schema/model changes
```

Небольшой golden dataset полезнее большого неструктурированного набора.

Для нового типа предмета минимальный eval set может начинаться с 3–5 кейсов и постепенно расширяться.

---

## 12. Что предотвращает этот pattern

Подход registry/spec помогает предотвратить:

- жёсткое вшивание объектно-специфичной логики в workflow orchestration;
- дублирование workflow для каждого типа предмета;
- смешивание UI labels с LLM schema logic;
- добавление нового типа без поддержки renderer/eval;
- поломку старых типов предметов при добавлении нового;
- отношение ко всем доменам атрибуции как к одной и той же задаче.

---

## 13. Границы

Эта публичная демонстрация не включает:

- приватные production prompts;
- полные приватные schemas;
- коммерческие attribution heuristics;
- пользовательские photos;
- object-specific proprietary field descriptions;
- внутренние business rules.

Цель — показать, как система структурирована для расширяемости.

---

## 14. Summary

Object-type registry превращает систему атрибуции из one-off LLM call в расширяемую LLM feature.

Центральный pattern:

```text
stable backend workflow
+ object-specific attribution specs
+ structured output contracts
+ deterministic rendering
+ object-specific evals
```

Это позволяет добавлять новые категории предметов без переписывания core workflow.
