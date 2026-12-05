Компонент объекта симуляции, который выбирает занятие и ведёт активную ветвь работ. 

Реализует
- [[Компонент (ISimComponent)|Компонент (ISimComponent)]]

Поля
- `PawnTask? RootTask` — принятая [[Задача пешки (PawnTask)|задача пешки (PawnTask)]]. Исполняемая подзадача определяется по цепочке `ActiveChild`.
- `IPawnDecisionMaker DecisionMaker` — [[Выбор действий пешки (IPawnDecisionMaker)|Выбор действий пешки (IPawnDecisionMaker)]].

Методы
- `void ExecuteCurrentTask()` — вызывает `Execute` активной задачи и обрабатывает [[Результат задачи (TaskResult)|результат (TaskResult)]].
- `void Decide()` — получает контекст через [[Сборщик контекста (ContextBuilder)|сборщик контекста (ContextBuilder)]], вызывает `DecisionMaker.Decide(context)` и применяет решение.


Словарь — [[Пешка|Пешка]].

---

После завершения подзадачи пешка возвращается к родительской задаче. При завершении корневой задачи или обнаружении препятствия вызывает `Decide()`.