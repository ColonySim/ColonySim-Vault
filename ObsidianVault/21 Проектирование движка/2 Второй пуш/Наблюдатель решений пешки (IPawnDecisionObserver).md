Интерфейс наблюдения за выбором [[Пешка (Pawn)|пешки (Pawn)]].

Мод — [[Мод журналирования пешек (PawnLoggingMod)|Мод журналирования пешек (PawnLoggingMod)]].

Методы
- `void OnDecision(ISimulationContext context, IReadOnlyList<IDecisionOption> options, PawnDecision choice)` — получает повод, рассмотренные варианты и результат выбора. При использовании [[Оценка приоритета задачи (ITaskScorer)|оценки приоритета (ITaskScorer)]] журнал может сохранить оценки вариантов.

`IDecisionOption` — контракт одного варианта, рассмотренного при выборе.

Для журнала исполнения обсуждаются события `TaskSelected`, `TaskAssigned`, `TaskStarted`, `TaskBlocked`, `TaskInterrupted` и `TaskCompleted`.

Словарь — [[Наблюдаемость и логирование|Наблюдаемость и логирование]].
