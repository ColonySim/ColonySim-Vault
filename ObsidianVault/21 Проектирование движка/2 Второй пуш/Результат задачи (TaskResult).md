Результат одного вызова `Execute` у [[Задача пешки (PawnTask)|задачи (PawnTask)]].

Варианты
- `TaskResult Completed()` — текущая задача завершилась.
- `TaskResult Blocked(TaskObstacle obstacle)` — возникло препятствие.
- `TaskResult WaitUntil(long tick)` — возобновить исполнение в указанный тик модельного времени.
- `TaskResult StartChild(PawnTask task)` — перейти к дочерней задаче.
- `TaskResult RequestOperation(WorldOperation operation)` — передать [[Операция мира (WorldOperation)|операцию мира (WorldOperation)]] на исполнение.

[[Пешка (Pawn)|Пешка (Pawn)]] обрабатывает исход. После завершения дочерней задачи управление возвращается к родителю.
