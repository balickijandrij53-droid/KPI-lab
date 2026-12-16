# Повторний аудит після відгуку

| Розбіжність | Виправлення | Коміт |
|---|---|---|
| spec §4 не визначав збереження погодження | approval_state і критерії | [3489341](https://github.com/balickijandrij53-droid/KPI-lab/commit/34893416e78ee368ea9f384456a244839bd3c31b) |
| UC-діаграма не мала узагальнення, spec §4 описував декомпозицію | окремі цілі працівників, узагальнення та критерій | [e2f83db](https://github.com/balickijandrij53-droid/KPI-lab/commit/e2f83dbfc6f7fe16662f81c50754df82b0082b6f), [3489341](https://github.com/balickijandrij53-droid/KPI-lab/commit/34893416e78ee368ea9f384456a244839bd3c31b) |
| FR-01 поєднувала дві поведінки | FR-01 та FR-14, критерій атомарності | [6efa79c](https://github.com/balickijandrij53-droid/KPI-lab/commit/6efa79ca976a5fa45a30a74615bbe17a07881c38), [26a1d09](https://github.com/balickijandrij53-droid/KPI-lab/commit/26a1d095ce3d7ed86abeda16d6fc863702a81d2b) |

Попередня правка include → extend для комплектуючих: ace0ee6. Кардинальність WorkRecord виправлено в main ЛР1: [05fd1a6](https://github.com/balickijandrij53-droid/KPI-lab/commit/05fd1a6215654001897432ed55a0e1ecaf2ae414).

Залишилось: підтвердити NFR автором, перевірити рендер, деталізувати успішний сценарій, синхронізувати approval_state з ER та ЛР3–5. Зміни виконано за допомогою AI.
