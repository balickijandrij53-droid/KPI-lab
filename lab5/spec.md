# Компонентна архітектура майстерні

Мета: розподілити відповідальність за UC-01 між компонентами. Архітектура логічна, не програмна реалізація.

| Компонент | Відповідальність | Надає | Потребує |
|---|---|---|---|
| Робоче місце приймальника | Приймання, погодження, видача | - | IReception |
| Робоче місце майстра | Діагностика, роботи, деталі, контроль | - | ITechnician |
| Координатор замовлення | Переходи статусів, координація операцій | IReception, ITechnician | IClientInstrument, IRepair, IInventory, IQuality, IOrderRepository |
| Сервіс клієнтів та інструментів | Пошук клієнта, перевірка власника | IClientInstrument | IClientRepository |
| Сервіс ремонту | Діагностика та записи робіт | IRepair | IWorkRepository |
| Сервіс комплектуючих | Перевірка запасу та списання | IInventory | IPartRepository |
| Контроль якості | Перевірка результату та повноти записів | IQuality | IWorkRepository, IPartRepository |
| Доступ до даних | Збереження та читання сутностей | IClientRepository, IOrderRepository, IWorkRepository, IPartRepository | ISQL |
| База даних | Збереження даних | ISQL | - |

## Контракти
- IReception: registerOrder, recordApproval, handOver.
- ITechnician: diagnose, recordWork, usePart, submitQualityResult.
- IClientInstrument: findOrCreateClient, selectInstrument.
- IRepair: validateDiagnosis, recordWork.
- IInventory: consumePart (відхилення без зміни запасу при нестачі).
- IQuality: checkRecords, evaluateResult.
- IOrderRepository: loadOrder, saveStatus, saveApproval.
- IClientRepository: findClient, saveClient, loadInstrument, saveInstrument.
- IWorkRepository: saveWork, listWorks.
- IPartRepository: consumeAndRecord, listUsage.
- ISQL: виконання запитів та транзакцій.

Координатор не дозволяє починати роботи без approved, а видачу без ready. При негативному контролі повертає in_progress. Списання і запис використання мають бути атомарними. Це вимога до майбутньої реалізації.

## Межі
Клієнт спілкується через приймальника. Закупівлі, платежі та зовнішні повідомлення поза межею. Коло інтерфейсу позначає надання, пунктирна залежність від компонента до інтерфейсу позначає потребу. Джерело діаграми: component.puml.

## Критерії прийняття
Кожен необхідний інтерфейс має постачальника; UI не звертається до БД напряму; кожен сценарій UC-01 має відповідальні компоненти; статуси контролює координатор.
