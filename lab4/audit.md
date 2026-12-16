# Аудит Activity-діаграми

Джерела: [Gherkin](https://github.com/balickijandrij53-droid/KPI-lab/blob/lab2/lab2/scenarios.feature), [Sequence](https://github.com/balickijandrij53-droid/KPI-lab/blob/lab3/lab3/sequence-diagrams.md).

## Фактичні виправлення

| Розбіжність | Зміна | Коміт |
|---|---|---|
| Нескінченне очікування | Запропоновано тайм-аут 48 годин, нагадування і завершення поточного очікування без закриття замовлення | [3509842](https://github.com/balickijandrij53-droid/KPI-lab/commit/3509842a25fc7643dcb11dd7560bb4f49e0efc7d) |
| FORK/JOIN були текстовими вузлами | Створено PlantUML activity з fork / fork again / end fork | [c879b3c](https://github.com/balickijandrij53-droid/KPI-lab/commit/c879b3c6fbeb7b66bc99eeebc456a1e8fab3a8e1) |
| WorkRecord перед in_progress у S1 | Змінено порядок у ЛР3 | [3c2dbba](https://github.com/balickijandrij53-droid/KPI-lab/commit/3c2dbba3131de77be1edd99efbd7443971a517f4) |

Коміт 3509842 також позначає повідомлення майстру та збереження погодження.
Попередні коміти: 25c8dc0 змінює повернення повторного ремонту до перевірки деталей; 77a55ad уточнює accept event і передачу результатів. Вони не створювали fork/join.

## Зіставлення сценаріїв
S1: приймання, діагностика, погодження, ремонт, контроль, видача.
S2: використання наявного Client.
S3: повідомлення про телефон, завершення без замовлення.
S4: rejected, diagnosed.
S5: відхилення запису без списання.
S6: повторний ремонт і контроль.
S7: received без підтвердженої оцінки.

## Межі перевірки
Паралельна перевірка записів та тайм-аут є запропонованими розширеннями, не підтвердженими автором. Потрібно узгодити їх із ЛР2 та ЛР3, визначити відновлення процесу після пізньої відповіді, перевірити рендер PlantUML. Критерії прийняття у spec.md та DEFENSE має сформулювати автор. Зміни внесено за допомогою AI.
