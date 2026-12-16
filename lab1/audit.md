# Повторний аудит ЛР1

Підстава: відгук викладача щодо версії 829bc11. Виправлення виконані за допомогою ChatGPT.

| Розбіжність | Пункт старої специфікації | Коміт |
|---|---|---|
| Текст вимагав щонайменше один WorkRecord, діаграма дозволяла нуль | §3 | [05fd1a6](https://github.com/balickijandrij53-droid/KPI-lab/commit/05fd1a6215654001897432ed55a0e1ecaf2ae414) |
| PK/FK/UK та фізичні ключі суперечили концептуальному рівню | §2, §4, §6 | [7e51363](https://github.com/balickijandrij53-droid/KPI-lab/commit/7e51363e6a87f0df55766be117e415c52b495b2c), [83071de](https://github.com/balickijandrij53-droid/KPI-lab/commit/83071deedfc19e948e4188056d76df514dc2f6d4) |
| usage_id дублював ідентифікацію за парою замовлення і комплектуючої | §2, RepairPartUsage | [7e51363](https://github.com/balickijandrij53-droid/KPI-lab/commit/7e51363e6a87f0df55766be117e415c52b495b2c), [26a9d9c](https://github.com/balickijandrij53-droid/KPI-lab/commit/26a9d9c8079d96be2da8a07229aa74abe2004a86) |

Це фактичні зміни після відгуку, а не реконструкція попередньої історії.
