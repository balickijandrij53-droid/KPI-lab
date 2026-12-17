# Специфікація моделі даних

## 1. Межі
Майстерня приймає інструменти, веде замовлення, облік робіт майстрів і витрат комплектуючих. Платежі, зарплата та роздрібний продаж поза межами.

## 2. Сутності
- Client: client_id, full_name, phone (унікальний), email, created_at.
- Instrument: instrument_id, category, manufacturer, model_name, serial_number (за наявності унікальний), received_condition.
- RepairOrder: order_id, diagnosis, status, estimated_price, final_price, created_at, handed_over_at.
- Technician: technician_id, full_name, specialization, phone, is_active.
- WorkRecord: work_record_id, description, started_at, finished_at, labor_cost.
- Part: part_id, name, sku (унікальний), unit_price, stock_quantity.
- RepairPartUsage: quantity, unit_price_at_usage. Унікальна пара замовлення і комплектуючої.

Ідентифікатори позначають окремі об'єкти домену, а не фізичні ключі БД.

## 3. Зв'язки
Кожен інструмент належить одному клієнту, кожне замовлення одному інструменту. Клієнт може мати 0..* інструментів, інструмент 0..* замовлень.
Кожен WorkRecord належить одному замовленню та одному майстру. Замовлення і майстер можуть мати 0..* записів робіт.
Кожен RepairPartUsage належить одному замовленню та одній комплектуючій; кожне з них може мати 0..* таких записів.

## 4. Правила
Кількість використання додатна, залишок невід'ємний. Ціна використання зберігається незалежно від поточної ціни Part. Статуси: received, diagnosed, in_progress, quality_check, ready, handed_over.

## 5. Критерії прийняття
Сім сутностей, явні кардинальності, відповідність діаграмі, унікальність пари замовлення і комплектуючої, відсутність PK/FK/UK та usage_id.
6.гарантійни ремонт 
Гарантія на виконані роботи становить 30 днів після видачі інструмента. Якщо несправність повторюється через недоліки попереднього ремонту, повторний ремонт безкоштовний
