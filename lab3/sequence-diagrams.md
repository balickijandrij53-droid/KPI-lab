# Sequence-діаграми UC-01

Кожен блок — окрема діаграма для відповідного сценарію з lab2/scenarios.feature. Mermaid-діаграми відображаються в GitHub у режимі перегляду Markdown.

## S1 — Успішний ремонт від приймання до видачі

```mermaid
sequenceDiagram
    autonumber
    actor Client as Клієнт
    actor Receptionist as Приймальник
    actor Technician as Майстер
    participant UI as Інтерфейс майстерні
    participant Flow as Координатор замовлення
    participant CR as Репозиторій клієнтів
    participant IR as Репозиторій інструментів
    participant OR as Репозиторій замовлень
    participant WR as Сервіс робіт
    participant PR as Сервіс комплектуючих
    Client->>Receptionist: Передає інструмент і контактні дані
    Receptionist->>UI: Вводить телефон, інструмент і стан
    activate UI
    UI->>Flow: Оформити приймання
    activate Flow
    Flow->>CR: Знайти клієнта за телефоном
    activate CR
    CR-->>Flow: Клієнта не знайдено
    deactivate CR
    Flow->>CR: Створити Client
    activate CR
    CR-->>Flow: clientId
    deactivate CR
    Flow->>IR: Зберегти Instrument власника
    activate IR
    IR-->>Flow: instrumentId
    deactivate IR
    Flow->>OR: Створити RepairOrder(received)
    activate OR
    OR-->>Flow: orderId, status=received
    deactivate OR
    Flow-->>UI: Замовлення прийнято
    deactivate Flow
    UI-->>Receptionist: Показати номер замовлення
    deactivate UI
    Technician->>UI: Внести діагноз та оцінку
    activate UI
    UI->>Flow: Зберегти діагноз
    activate Flow
    Flow->>OR: Оновити діагноз, status=diagnosed
    activate OR
    OR-->>Flow: Дані збережено
    deactivate OR
    Flow-->>UI: Діагностику зафіксовано
    deactivate Flow
    UI-->>Receptionist: Показати діагноз та оцінку
    deactivate UI
    Receptionist->>Client: Повідомити діагноз і вартість
    Client-->>Receptionist: Погоджую ремонт
    Technician->>UI: Зафіксувати виконання робіт
    activate UI
    UI->>Flow: Почати ремонт
    activate Flow
    Flow->>WR: Створити WorkRecord
    activate WR
    WR-->>Flow: workRecordId
    deactivate WR
    opt Під час ремонту потрібні комплектуючі
        Flow->>PR: Перевірити Part і записати RepairPartUsage
        activate PR
        PR-->>Flow: Використання зафіксовано
        deactivate PR
    end
    Flow->>OR: Встановити status=in_progress
    activate OR
    OR-->>Flow: Статус оновлено
    deactivate OR
    Flow->>OR: Передати на quality_check
    OR-->>Flow: status=quality_check
    Flow-->>UI: Роботи завершені
    deactivate Flow
    UI-->>Technician: Показати для контролю якості
    deactivate UI
    Technician->>UI: Зафіксувати успішний контроль
    activate UI
    UI->>OR: Встановити status=ready
    activate OR
    OR-->>UI: status=ready
    deactivate OR
    UI-->>Receptionist: Інструмент готовий
    deactivate UI
    Receptionist->>Client: Видати інструмент
    Client-->>Receptionist: Приймає інструмент
    Receptionist->>UI: Підтвердити видачу
    activate UI
    UI->>OR: Встановити handed_over і дату видачі
    activate OR
    OR-->>UI: Видачу зафіксовано
    deactivate OR
    UI-->>Receptionist: Показати підтвердження
    deactivate UI
\`\`\`

## S2 — Повторний клієнт не створюється вдруге

\`\`\`mermaid
sequenceDiagram
    autonumber
    actor Receptionist as Приймальник
    participant UI as Інтерфейс майстерні
    participant Flow as Координатор замовлення
    participant CR as Репозиторій клієнтів
    participant IR as Репозиторій інструментів
    participant OR as Репозиторій замовлень
    Receptionist->>UI: Ввести телефон +380501112233
    activate UI
    UI->>Flow: Оформити замовлення
    activate Flow
    Flow->>CR: Знайти Client за телефоном
    activate CR
    CR-->>Flow: Наявний clientId
    alt Клієнта знайдено
        Note over Flow,CR: Використати наявний Client
        Flow->>IR: Отримати інструмент цього клієнта
        activate IR
        IR-->>Flow: instrumentId та ownerClientId
        deactivate IR
    else Клієнта не знайдено
        Flow->>CR: Створити Client
        CR-->>Flow: Новий clientId
        Flow->>IR: Зареєструвати Instrument
        IR-->>Flow: instrumentId
    end
    deactivate CR
    Flow->>OR: Створити RepairOrder(received)
    activate OR
    OR-->>Flow: orderId
    deactivate OR
    Flow-->>UI: Замовлення пов'язане з наявним Client
    deactivate Flow
    UI-->>Receptionist: Показати нове замовлення без дубля
    deactivate UI
\`\`\`

## S3 — Відсутній або некоректний телефон

\`\`\`mermaid
sequenceDiagram
    autonumber
    actor Receptionist as Приймальник
    participant UI as Інтерфейс майстерні
    participant Flow as Координатор замовлення
    participant CR as Репозиторій клієнтів
    participant IR as Репозиторій інструментів
    participant OR as Репозиторій замовлень
    Receptionist->>UI: Ввести дані нового клієнта
    activate UI
    UI->>Flow: Перевірити та зареєструвати клієнта
    activate Flow
    Flow->>CR: Перевірити обов'язковий телефон
    activate CR
    alt Телефон відсутній
        CR-->>Flow: Помилка — телефон не задано
    else Телефон має некоректний формат
        CR-->>Flow: Помилка — формат неправильний
    end
    deactivate CR
    Flow-->>UI: Відхилити збереження та повернути причину
    deactivate Flow
    UI-->>Receptionist: Показати помилку поля телефону
    Note over UI,OR: Instrument і RepairOrder не створюються
    deactivate UI
\`\`\`

## S4 — Клієнт відмовляється від запропонованого ремонту

\`\`\`mermaid
sequenceDiagram
    autonumber
    actor Client as Клієнт
    actor Receptionist as Приймальник
    participant UI as Інтерфейс майстерні
    participant Flow as Координатор замовлення
    participant OR as Репозиторій замовлень
    Receptionist->>UI: Відкрити діагностоване замовлення
    activate UI
    UI->>OR: Отримати RepairOrder
    activate OR
    OR-->>UI: status=diagnosed, діагноз та оцінка
    deactivate OR
    UI-->>Receptionist: Показати результат діагностики
    deactivate UI
    Receptionist->>Client: Повідомити діагноз і вартість
    Client-->>Receptionist: Не погоджую ремонт
    Receptionist->>UI: Зафіксувати відповідь клієнта
    activate UI
    UI->>Flow: Обробити результат погодження
    activate Flow
    alt Клієнт відмовився
        Flow->>OR: Перевірити поточний статус
        activate OR
        OR-->>Flow: status=diagnosed
        deactivate OR
        Note over Flow,OR: Не встановлювати in_progress; статусу відмови немає
        Flow-->>UI: Передати факт відмови приймальнику
    else Клієнт погодив ремонт
        Flow-->>UI: Дозволити перехід до виконання
    end
    deactivate Flow
    UI-->>Receptionist: Показати, що ремонт не розпочато
    deactivate UI
\`\`\`

## S5 — Недостатній залишок комплектуючої

\`\`\`mermaid
sequenceDiagram
    autonumber
    actor Technician as Майстер
    participant UI as Інтерфейс майстерні
    participant Flow as Координатор замовлення
    participant OR as Репозиторій замовлень
    participant PR as Сервіс комплектуючих
    participant Part as Об'єкт Part
    participant Usage as Об'єкт RepairPartUsage
    Technician->>UI: Ввести потрібну кількість комплектуючої
    activate UI
    UI->>Flow: Зафіксувати використання
    activate Flow
    Flow->>OR: Перевірити статус замовлення
    activate OR
    OR-->>Flow: status=in_progress
    deactivate OR
    Flow->>PR: Перевірити доступний залишок
    activate PR
    PR->>Part: Прочитати stockQuantity
    activate Part
    Part-->>PR: Залишок менший за потрібну кількість
    deactivate Part
    alt Залишку недостатньо
        PR-->>Flow: Відмова — недостатній залишок
        Note over PR,Usage: RepairPartUsage не створюється; залишок не змінюється
    else Залишку достатньо
        PR->>Usage: Створити RepairPartUsage
        activate Usage
        Usage-->>PR: usageId
        deactivate Usage
        PR-->>Flow: Використання зафіксовано
    end
    deactivate PR
    Flow-->>UI: Показати результат перевірки
    deactivate Flow
    UI-->>Technician: Повідомити про нестачу
    Note over UI,OR: Замовлення не переходить у ready
    deactivate UI
\`\`\`

## S6 — Ремонт не проходить контроль якості з першого разу

\`\`\`mermaid
sequenceDiagram
    autonumber
    actor Technician as Майстер
    participant UI as Інтерфейс майстерні
    participant Flow as Координатор замовлення
    participant OR as Репозиторій замовлень
    participant WR as Сервіс робіт
    Technician->>UI: Відкрити замовлення на контроль
    activate UI
    UI->>OR: Отримати замовлення
    activate OR
    OR-->>UI: status=quality_check
    deactivate OR
    UI-->>Technician: Показати дані ремонту
    deactivate UI
    Technician->>UI: Зафіксувати результат перевірки
    activate UI
    UI->>Flow: Обробити результат контролю
    activate Flow
    alt Виявлено недоліки
        Flow->>OR: Повернути status=in_progress
        activate OR
        OR-->>Flow: Статус оновлено
        deactivate OR
        Flow-->>UI: Передати перелік недоліків
        UI-->>Technician: Показати недоліки
        loop Повторне усунення недоліків і перевірка
            Technician->>UI: Зафіксувати виправлення
            UI->>WR: Додати WorkRecord
            activate WR
            WR-->>UI: Запис збережено
            deactivate WR
            UI->>OR: Повторно передати на quality_check
            OR-->>UI: status=quality_check
            Technician->>UI: Перевірити результат повторно
        end
        UI->>Flow: Підтвердити успішний контроль
        Flow->>OR: Встановити status=ready
        OR-->>Flow: status=ready
        Flow-->>UI: Замовлення готове
    else Недоліків не виявлено
        Flow->>OR: Встановити status=ready
        OR-->>Flow: status=ready
        Flow-->>UI: Замовлення готове
    end
    deactivate Flow
    UI-->>Technician: Показати підсумковий статус ready
    deactivate UI
\`\`\`

## S7 — Діагноз не встановлено

\`\`\`mermaid
sequenceDiagram
    autonumber
    actor Technician as Майстер
    actor Receptionist as Приймальник
    participant UI as Інтерфейс майстерні
    participant Flow as Координатор замовлення
    participant OR as Репозиторій замовлень
    Technician->>UI: Відкрити замовлення для діагностики
    activate UI
    UI->>OR: Отримати RepairOrder
    activate OR
    OR-->>UI: status=received
    deactivate OR
    UI-->>Technician: Показати дані інструмента
    deactivate UI
    Technician->>UI: Причину несправності не встановлено
    activate UI
    UI->>Flow: Завершити діагностику без діагнозу
    activate Flow
    alt Діагноз не встановлено
        Flow->>OR: Перевірити поточний статус
        activate OR
        OR-->>Flow: status=received
        deactivate OR
        Note over Flow,OR: Не зберігати непідтверджений діагноз та оцінку
        Flow-->>UI: Повернути результат «діагноз не встановлено»
    else Діагноз встановлено
        Flow->>OR: Зберегти діагноз та оцінку; status=diagnosed
        OR-->>Flow: Дані збережено
        Flow-->>UI: Діагностику завершено
    end
    deactivate Flow
    UI-->>Technician: Показати результат діагностики
    UI-->>Receptionist: Передати інформацію про невстановлений діагноз
    deactivate UI
\`\`\`
