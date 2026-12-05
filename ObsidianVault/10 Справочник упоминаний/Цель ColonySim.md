---
id: "bfaae2af-e9f8-4e82-a9e6-ffda011b3a9f"
created: "2026-11-30"
parents:
  - "[[03 Структура/ColonySim]]"
source_revisions:
  - path: "ObsidianVault/03 Структура/ColonySim.md"
    revision: "4A17CD0D99F495DE6AF7E02465B557347F4D62B20819856B79A998132A31B6D7"
review_status: не проверено
reviewed_at:
reviewed_revision:
review_changed_at:
review_history: []
agent_revision: ""
agent_revision_path: ""
decision_status:
tags: []
cssclasses:
  - review-clean-pilot
rules_version: "2026-11-30"
aliases: []
kind: "замысел"
---

<!-- review-panel:start -->
```js-engine
const path = "90 Служебное/review-buttons.js";
const target = await engine.internal.getContextForMarkdownCallingJSFile(context.file.path, path);
await engine.internal.executeFile(path, {context: target, component, container});
```
<!-- review-panel:end -->

О карточке: Как менялась **цель ColonySim** и какое место в замысле занимали игра и движок симуляции.

## [[03 Структура/ColonySim|ColonySim]]

_Ранний замысел владельца в структурированной редакции. Точная дата высказывания неизвестна._

> [[03 Структура/ColonySim#^002|И]]гра колони-сим на мультиплатформу. Главная площадка — телефон. Необходимо уйти в [[Риски производительности|оптимизацию]] по процессу и памяти. [[Риски производительности|Многопоточность]]? Разные [[Уровни глубины моделирования (SML)|уровни симуляции]] разных процессов. Пользователь выбирает, какие системы до какого уровня надо симулировать, исходя из своего железа и ожидаемой [[Риски производительности|производительности]]. Фактически, при дальнейшем развитии проекта получится очень масштабный движок для моделирования сущностей и их связей.

^initial-vision

## Сообщение владельца в чате о ProjectMindMap · 2026-11-30

_Источник — сообщение владельца о переходе к ProjectMindMap от 30 ноября 2026 года. Сохранена точная реплика._

> Всё же, согластно текущей архитектуре, это уже не просто кроссплатформенный симулятор колоний, а полноценный движок симуляции.

^engine-vision

<!-- review-feedback:start -->

---

## Для ИИ


---
<!-- review-feedback:end -->
