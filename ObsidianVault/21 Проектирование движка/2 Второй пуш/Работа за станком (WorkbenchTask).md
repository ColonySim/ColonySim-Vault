Пример работы над конкретной заготовкой у станка.

Наследует
- [[Задача пешки (PawnTask)|Задача пешки (PawnTask)]]

Поля
- `SimObject Workbench` — станок.
- `SimObject Workpiece` — заготовка.

Методы
- `IReadOnlyList<TaskRequirement> GetRequirements(ISimulationContext context)` — проверяет известные требования, например наличие ключа и близость к станку.
- `TaskResult Execute(ISimulationContext context)` — при необходимости запускает [[Перемещение (WalkTask)|перемещение (WalkTask)]], а у станка запрашивает операцию обработки. При смене исполнителя уже выполненная работа учитывается по состоянию процесса или заготовки.
