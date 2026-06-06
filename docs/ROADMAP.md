# Roadmap

Этот документ описывает публичную, очищенную roadmap для `llm-attribution-workflow-demo`.

Приватный MVP уже демонстрирует end-to-end backend-controlled LLM workflow. Этот roadmap объясняет, что уже реализовано, что намеренно отложено и какие области production-hardening должны идти дальше.

---

## 1. Текущий статус приватного MVP

Приватный MVP сейчас демонстрирует полный workflow атрибуции через Telegram shell.

High-level path:

```text
start attribution
→ select object type
→ select mode
→ upload photos
→ check photo quality
→ confirm or upload more photos
→ provide description
→ run final attribution
→ validate structured result
→ render Markdown/PDF
→ deliver artifacts
→ completed workflow
```

Публичный demo-repository не публикует private production code. Он документирует архитектуру и инженерные решения, лежащие в основе проекта.

---

## 2. Реализованные архитектурные основания

Приватный MVP включает или проектируется вокруг следующих оснований:

- backend-controlled workflow;
- explicit workflow state machine;
- transition table;
- workflow orchestrator;
- subflow-based architecture;
- photo quality gate;
- object-type registry/spec pattern;
- structured LLM outputs;
- backend Pydantic validation;
- Markdown/PDF rendering;
- artifact delivery;
- shell-neutral backend direction;
- Telegram как первый рабочий UI shell.

---

## 3. Текущий UI shell

Текущая рабочая оболочка:

```text
Telegram MVP
```

Telegram используется для проверки:

- user onboarding;
- выбора object type;
- выбора attribution mode;
- UX загрузки фотографий;
- confirmation loops;
- description intake;
- доставки результата;
- end-to-end user flow.

Telegram не предполагается как единственная product surface.

---

## 4. Планируемые product surfaces

Будущие UI/product shells могут включать:

```text
Web UI
Telegram Mini App
MAX
```

Backend workflow должен оставаться переиспользуемым для этих оболочек.

Планируемый принцип:

```text
new shell
→ shell-specific adapter
→ shared backend workflow
```

Будущие surfaces не должны копировать Telegram-specific routing или напрямую изменять workflow state.

---

## 5. Платежи и контроль доступа

Реальная логика payments, balance, subscription или paid access намеренно отложена.

Будущая работа должна включать:

- интеграцию payment provider;
- lifecycle платной задачи;
- idempotent charge handling;
- предотвращение double-charge;
- refund/failure policies;
- access gates по mode;
- audit trail для financial events;
- safe retry behavior.

Payments должны обрабатываться детерминированной backend-логикой, а не LLM.

---

## 6. Усиление storage и hosting

Архитектуру MVP можно усилить для hosting и production-like использования.

Будущие области:

- hosted database;
- artifact storage;
- media retention policy;
- privacy пользовательских изображений;
- cleanup jobs;
- deployment environment configuration;
- backup/recovery;
- failure recovery after restart;
- persistent photo upload sessions при необходимости.

Temporary или process-local компоненты допустимы для MVP validation, но перед production use их нужно пересмотреть.

---

## 7. Media staging

Photo-based LLM workflows требуют надежного image transport.

Будущие области hardening:

- оценка media staging backend;
- provider-accessible image URLs;
- TTL и expiry safety;
- download verification;
- strict failure behavior;
- privacy review;
- provider cost/limits;
- fallback handling.

Media staging должен оставаться backend concern, а не UI-shell concern.

---

## 8. Evals

Eval strategy должна перейти от проектирования к реализации.

Near-term eval priorities:

- photo quality golden cases;
- final attribution golden cases;
- schema pass rate tracking;
- unsupported claim checks;
- object-type mismatch evals;
- regression evals для prompt/schema/model changes;
- object-specific rubrics;
- cost/latency tracking для successful runs.

Evals должны быть отделены от deterministic backend tests.

---

## 9. Observability

Будущая production-oriented работа должна включать observability.

Возможные области:

- workflow transition logs;
- error codes и failure classes;
- LLM request metadata;
- prompt/schema/model versions;
- cost and latency tracking;
- trace IDs;
- artifact delivery logs;
- eval run reports;
- incident debugging reports.

Цель — понимать не только факт сбоя, но и где и почему он произошел.

---

## 10. Расширение object types

Система спроектирована для поддержки нескольких object types через registry/spec patterns.

Будущее расширение может включать:

- новые object type labels;
- object-specific photo quality requirements;
- structured output schema;
- prompt/spec update;
- renderer mapping;
- eval cases;
- documentation updates.

Новый object type не должен требовать переписывания core workflow.

---

## 11. Rendering и качество отчета

Текущий deterministic rendering можно улучшать со временем.

Будущие области:

- улучшенная структура Markdown report;
- более polished PDF layout;
- object-specific sections;
- отображение confidence/limitations;
- warnings and disclaimers;
- более понятные user-facing explanations;
- localization options;
- branded report templates.

LLM не должен напрямую рендерить финальные PDFs.

---

## 12. Security and privacy

Будущий hardening должен включать:

- user data handling policy;
- image retention policy;
- secrets management;
- provider data exposure review;
- access control;
- artifact access boundaries;
- logs without sensitive data;
- safe deletion/cleanup processes.

Публичный demo не должен содержать secrets, user data или private prompts/schemas.

---

## 13. Reliability and failure handling

Будущие области reliability:

- retry policies with limits;
- controlled failure states;
- stale UI action handling;
- restart recovery;
- duplicate job prevention;
- idempotent delivery;
- provider timeout handling;
- model output validation failures;
- safe fallback paths.

Система должна предпочитать controlled failure вместо unsafe continuation.

---

## 14. Возможная последовательность production-hardening

Практичная последовательность следующих шагов:

```text
1. Implement minimal eval dataset.
2. Add workflow/LLM observability.
3. Harden media staging and artifact storage.
4. Add payment/access lifecycle with idempotency.
5. Add Web or Mini App shell using shared backend contracts.
6. Improve PDF/report presentation.
7. Expand object-type coverage with evals.
8. Add deployment/recovery procedures.
```

Эта последовательность сохраняет backend workflow стабильным, постепенно повышая product maturity.

---

## 15. Что намеренно не заявляется

Этот публичный demo не заявляет:

- full production readiness;
- commercial launch;
- complete payment system;
- полностью реализованные Web/Mini App/MAX;
- expert-grade attribution accuracy, доказанную large-scale evals;
- публичную доступность private code или prompts.

Demo предназначен для демонстрации архитектуры, engineering discipline и зрелости MVP.

---

## 16. Summary

Roadmap ведет проект от:

```text
Telegram MVP with backend-controlled LLM workflow
```

к:

```text
multi-surface, evaluated, observable, payment-enabled,
production-hardened LLM attribution system
```

Текущий приоритет — сохранить core architecture:

```text
shared backend workflow
+ shell-neutral event contracts
+ structured outputs
+ validation
+ deterministic rendering
+ eval-driven improvement
```
