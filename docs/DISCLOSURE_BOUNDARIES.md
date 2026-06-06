# Границы раскрытия информации

Этот документ объясняет, что намеренно включено и что намеренно исключено из `llm-attribution-workflow-demo`.

Репозиторий является публичной documentation-first портфолио-демонстрацией, основанной на приватном MVP-проекте. Его цель — показать архитектуру, инженерные решения, workflow design и паттерны надежности LLM feature без раскрытия приватного source code или коммерчески чувствительных деталей.

---

## 1. Назначение публичной демонстрации

Этот репозиторий не является полной open-source публикацией приватного MVP.

Это очищенная публичная демонстрация, предназначенная для показа:

- backend-controlled архитектуры LLM workflow;
- явного state-machine design;
- workflow orchestration и transition policies;
- photo quality gate перед final inference;
- structured outputs и backend validation;
- object-type registry/spec pattern;
- границы deterministic Markdown/PDF rendering;
- подхода к evals и roadmap.

Цель — сделать engineering approach доступным для ревью, сохраняя защиту приватных деталей реализации.

---

## 2. Что включено

Публичная демонстрация может включать:

```text
README
architecture documentation
workflow state-machine documentation
Mermaid diagrams
sanitized runtime policy
object-type registry explanation
evaluation strategy
roadmap
high-level examples
```

Включенные материалы предназначены для объяснения системы с инженерной точки зрения.

Они намеренно фокусируются на:

- системных границах;
- обязанностях компонентов;
- data/control flow;
- reliability patterns;
- risk management;
- будущих направлениях production hardening.

---

## 3. Что намеренно исключено

Этот публичный репозиторий намеренно не включает:

- приватный production source code;
- production prompts;
- полные приватные schemas;
- API keys;
- environment files;
- provider credentials;
- пользовательские изображения;
- пользовательские данные;
- production logs;
- приватные datasets;
- commercial attribution heuristics;
- детали payment implementation;
- внутренние business rules;
- полную deployment configuration.

Эти исключения являются намеренными и входят в дизайн репозитория.

---

## 4. Почему репозиторий documentation-first

Приватный проект содержит детали реализации, которые не должны раскрываться публично.

Documentation-first портфолио-репозиторий позволяет рассматривать архитектуру без публикации:

- коммерческой логики;
- чувствительных model prompts;
- приватных schemas;
- реальных пользовательских artifacts;
- security-sensitive configuration;
- provider-specific credentials;
- внутренних деталей payment или access control.

Репозиторий демонстрирует, как система спроектирована, а не полную приватную реализацию.

---

## 5. Приватный MVP vs публичная демонстрация

| Область | Приватный MVP | Публичная демонстрация |
|---|---|---|
| Source code | Приватный | Исключен |
| Prompts | Приватные | Описаны на уровне паттерна |
| Schemas | Приватные | Описаны на уровне contracts |
| Пользовательские изображения | Приватные | Исключены |
| API keys | Приватные | Исключены |
| Workflow architecture | Реализована | Задокументирована |
| State machine | Реализована | Задокументирована |
| LLM runtime policy | Реализована / развивается | Очищена |
| Object-type registry | Реализован / развивается | Задокументирован |
| Evals | Планируются / развиваются | Стратегия задокументирована |
| Roadmap | Внутренний / развивается | Очищен |

---

## 6. Что можно обсуждать на собеседовании

Эта демонстрация предназначена для поддержки технического обсуждения.

Темы, которые можно обсуждать:

- почему система backend-controlled, а не LLM-controlled;
- как устроена workflow state machine;
- зачем полезны transition tables и transition policies;
- как photo quality работает как gate перед final inference;
- как валидируются structured outputs;
- почему rendering является deterministic и отделен от LLM;
- как object-type registry/specs поддерживают расширяемость;
- как evals могут измерять качество output и regressions;
- как будущие UI shells могут переиспользовать тот же backend workflow.

Публичный репозиторий дает достаточно контекста для архитектурного ревью без раскрытия приватных деталей реализации.

---

## 7. Что не следует выводить из демонстрации

Публичную демонстрацию не следует интерпретировать как заявление о:

- полной production readiness;
- публичной доступности полного source code продукта;
- статусе commercial launch;
- полной payment implementation;
- полностью реализованных Web / Mini App / MAX;
- expert-grade точности атрибуции, подтвержденной на масштабе;
- публичной доступности приватных prompts или schemas.

Проект следует понимать как приватный MVP с публичной архитектурной демонстрацией.

---

## 8. Границы безопасности и приватности

Демонстрация следует этим границам:

```text
No secrets.
No real user data.
No real user images.
No production credentials.
No private prompts.
No full private schemas.
No commercial heuristics.
No payment internals.
```

Если в будущем будут добавлены implementation snippets, они должны оставаться:

- очищенными;
- минимальными;
- некоммерческими;
- нечувствительными;
- явно помеченными как illustrative;
- не скопированными напрямую из приватного production code, если это не было явно одобрено.

---

## 9. Возможные будущие варианты раскрытия

Позже репозиторий может быть расширен безопасными иллюстративными материалами, например:

- очищенным pseudocode;
- упрощенными interface contracts;
- mock-примерами transition table;
- toy-примерами structured output;
- synthetic eval cases;
- fake-примерами Markdown/PDF report;
- architecture skeleton без business logic.

Любое будущее расширение должно сохранять те же disclosure boundaries.

---

## 10. Summary

Этот репозиторий является публичной архитектурной демонстрацией, а не релизом source code.

Он предназначен для показа:

```text
how the LLM feature is engineered
not the private commercial implementation itself
```

Ключевой принцип раскрытия:

```text
Show architecture, boundaries, and engineering decisions.
Do not expose secrets, users, prompts, private schemas, or commercial logic.
```
