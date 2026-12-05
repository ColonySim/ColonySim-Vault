Компонент [[Объект симуляции (SimObject)|объекта симуляции (SimObject)]]. Отвечает за операции с содержимым инвентаря.

Реализует
- [[Компонент (ISimComponent)|Компонент (ISimComponent)]]

Поля
- `IReadOnlyList<Item> Items` — [[Предмет (Item)|предметы (Item)]].
- `IReadOnlyList<Resource> Resources` — [[Ресурс (Resource)|ресурсы (Resource)]].

Методы
- `bool Add(Item item)` и `bool Add(Resource resource)` — добавить содержимое.
- `bool Remove(Item item)` и `bool Remove(Resource resource)` — удалить содержимое.

Операции возвращают `true` при успехе.

Словарь — [[Предметы и ресурсы|Предметы и ресурсы]].
