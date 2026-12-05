`abstract class PawnTask` — базовый класс работы. При возврате из подзадачи родитель заново проверяет условия исполнения.

Поля
- `PawnTaskState State` — состояние исполнения.
- `PawnTask? Parent` — непосредственный родитель.
- `IReadOnlyList<PawnTask> Children` — созданные подзадачи, включая ожидающие.
- `PawnTask? ActiveChild` — текущая подзадача.

Методы
- `IReadOnlyList<TaskRequirement> GetRequirements(ISimulationContext context)` — возвращает известные требования к работе. Например, для начала обработки могут понадобиться и ключ, и доступ к станку.
- `abstract TaskResult Execute(ISimulationContext context)` — наследник выполняет очередной шаг в переданном [[Контекст симуляции (ISimulationContext)|контексте симуляции (ISimulationContext)]] и возвращает [[Результат задачи (TaskResult)|результат (TaskResult)]].

Примеры наследников
- [[Работа за станком (WorkbenchTask)|Работа за станком (WorkbenchTask)]]
- [[Перемещение (WalkTask)|Перемещение (WalkTask)]]
- [[Совместная задача (SharedTask)|Совместная задача (SharedTask)]] — из [[Мод совместных задач (SharedTaskMod)|мода совместных задач (SharedTaskMod)]].

Прогресс может храниться у задачи, процесса или заготовки. Учёт качества по вкладу каждого исполнителя — возможное расширение.

Словарь — [[Работа пешки (Job)|Работа пешки (Job)]].
