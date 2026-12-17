# Sequence-діаграми UC-01

Кожен блок — окрема діаграма для відповідного сценарію з lab2/scenarios.feature. Mermaid-діаграми відображаються в GitHub у режимі перегляду Markdown.

## S1 — Успішний ремонт від приймання до видачі
Receptionist->>UI: Перевірити комплектність
    UI->>Flow: checkAccessories(orderId, actualAccessories)
    Flow->>OR: getAccessories(orderId)
    OR-->>Flow: Перелік прийнятих аксесуарів
    Flow-->>UI: Комплектність підтверджено
    UI-->>Receptionist: Видачу дозволено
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
    Flow->>CR: findClientByPhone(phone)
    activate CR
    CR-->>Flow: Клієнта не знайдено
    deactivate CR
    Flow->>CR: createClient(phone, name)
    activate CR
    CR-->>Flow: clientId
    deactivate CR
    Flow->>IR: saveInstrument(clientId, category, condition)
    activate IR
    IR-->>Flow: instrumentId
    deactivate IR
    Flow->>OR: createOrder(instrumentId, received)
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
    Flow->>OR: saveDiagnosis(orderId, diagnosis, estimate)
    activate OR
    OR-->>Flow: Дані збережено
    deactivate OR
    Flow-->>UI: Діагностику зафіксовано
    deactivate Flow
    UI-->>Receptionist: Показати діагноз та оцінку
    deactivate UI
    Receptionist->>Client: Повідомити діагноз і вартість
    Client-->>Receptionist: Погоджую ремонт
    Receptionist->>UI: Зафіксувати згоду
    activate UI
    UI->>Flow: recordApproval(orderId, approved)
    activate Flow
    Flow->>OR: saveApproval(orderId, approved)
    activate OR
    OR-->>Flow: saved
    deactivate OR
    Flow-->>UI: approved
    deactivate Flow
    UI-->>Receptionist: Згоду збережено
    deactivate UI
    Technician->>UI: Зафіксувати виконання робіт
    activate UI
    UI->>Flow: Почати ремонт
    activate Flow
    Flow->>OR: getApproval(orderId)
    activate OR
    OR-->>Flow: approved
    deactivate OR
    Flow->>OR: setStatus(orderId, in_progress)
    activate OR
    OR-->>Flow: updated
    deactivate OR
    Flow->>WR: createWorkRecord(orderId, technicianId, description)
    activate WR
    WR-->>Flow: workRecordId
    deactivate WR
    opt Під час ремонту потрібні комплектуючі
        Flow->>PR: recordPartUsage(orderId, partId, quantity)
        activate PR
        PR->>Part: decrementStock(quantity)
        activate Part
        Part-->>PR: updated
        deactivate Part
        PR-->>Flow: Використання зафіксовано
        deactivate PR
    end
    Flow->>OR: setStatus(orderId, quality_check)
    activate OR
    OR-->>Flow: status=quality_check
    deactivate OR
    Flow-->>UI: Роботи завершені
    deactivate Flow
    UI-->>Technician: Показати для контролю якості
    deactivate UI
    Technician->>UI: Зафіксувати успішний контроль
    activate UI
    UI->>Flow: setStatus(orderId, ready)
    activate Flow
    Flow->>OR: setStatus(orderId, ready)
    activate OR
    OR-->>Flow: status=ready
    deactivate OR
    Flow-->>UI: result
    deactivate Flow
    UI-->>Receptionist: Інструмент готовий
    deactivate UI
    Receptionist->>Client: Видати інструмент
    Client-->>Receptionist: Приймає інструмент
    Receptionist->>UI: Підтвердити видачу
    activate UI
    UI->>Flow: handover(orderId, date)
    activate Flow
    Flow->>OR: handover(orderId, date)
    activate OR
    OR-->>Flow: Видачу зафіксовано
    deactivate OR
    Flow-->>UI: result
    deactivate Flow
    UI-->>Receptionist: Показати підтвердження
    deactivate UI
```

## S2 — Повторний клієнт не створюється вдруге

```mermaid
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
    Flow->>CR: findClientByPhone(phone)
    activate CR
    CR-->>Flow: Результат пошуку клієнта
    alt Клієнта знайдено
        Note over Flow,CR: Використати наявний Client
        Flow->>IR: findInstrument(clientId)
        activate IR
        IR-->>Flow: instrumentId та ownerClientId
        deactivate IR
    else Клієнта не знайдено
        Flow->>CR: createClient(phone, name)
        CR-->>Flow: Новий clientId
        Flow->>IR: saveInstrument(clientId, category, condition)
        activate IR
        IR-->>Flow: instrumentId
        deactivate IR
    end
    deactivate CR
    Flow->>OR: createOrder(instrumentId, received)
    activate OR
    OR-->>Flow: orderId
    deactivate OR
    Flow-->>UI: Замовлення пов'язане з вибраним Client
    deactivate Flow
    UI-->>Receptionist: Показати нове замовлення
    deactivate UI
```

## S3 — Відсутній або некоректний телефон

```mermaid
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
    Flow->>CR: validatePhone(phone)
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
```

## S4 — Клієнт відмовляється від запропонованого ремонту

```mermaid
sequenceDiagram
    autonumber
    actor Client as Клієнт
    actor Receptionist as Приймальник
    participant UI as Інтерфейс майстерні
    participant Flow as Координатор замовлення
    participant OR as Репозиторій замовлень
    Receptionist->>UI: Відкрити діагностоване замовлення
    activate UI
    UI->>Flow: findOrder(orderId)
    activate Flow
    Flow->>OR: findOrder(orderId)
    activate OR
    OR-->>Flow: status=diagnosed, діагноз та оцінка
    deactivate OR
    Flow-->>UI: result
    deactivate Flow
    UI-->>Receptionist: Показати результат діагностики
    deactivate UI
    Receptionist->>Client: Повідомити діагноз і вартість
    Client-->>Receptionist: Не погоджую ремонт
    Receptionist->>UI: Зафіксувати відповідь клієнта
    activate UI
    UI->>Flow: Обробити результат погодження
    activate Flow
    alt Клієнт відмовився
        Flow->>OR: getStatus(orderId)
        activate OR
        OR-->>Flow: status=diagnosed
        deactivate OR
        Flow->>OR: saveApproval(orderId, rejected)
        activate OR
        OR-->>Flow: saved
        deactivate OR
        Note over Flow,OR: Статус залишається diagnosed
        Flow-->>UI: Передати факт відмови приймальнику
    else Клієнт погодив ремонт
        Flow->>OR: saveApproval(orderId, approved)
        activate OR
        OR-->>Flow: saved
        deactivate OR
        Flow-->>UI: Дозволити перехід до виконання
    end
    deactivate Flow
    UI-->>Receptionist: Показати результат погодження
    deactivate UI
```

## S5 — Недостатній залишок комплектуючої

```mermaid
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
    Flow->>OR: getStatus(orderId)
    activate OR
    OR-->>Flow: status=in_progress
    deactivate OR
    Flow->>PR: recordPartUsage(orderId, partId, quantity)
    activate PR
    PR->>Part: getStockQuantity()
    activate Part
    Part-->>PR: Поточний залишок
    deactivate Part
    alt Залишку недостатньо
        PR-->>Flow: Відмова — недостатній залишок
        Note over PR,Usage: RepairPartUsage не створюється; залишок не змінюється
    else Залишку достатньо
        PR->>Usage: createUsage(orderId, partId, quantity, price)
        activate Usage
        Usage-->>PR: orderId, partId
        deactivate Usage
        PR->>Part: decrementStock(quantity)
        activate Part
        Part-->>PR: updated
        deactivate Part
        PR-->>Flow: Використання зафіксовано
    end
    deactivate PR
    Flow-->>UI: Показати результат перевірки
    deactivate Flow
    UI-->>Technician: Показати результат обліку комплектуючої
    Note over UI,OR: При нестачі замовлення не переходить у ready
    deactivate UI
```

## S6 — Ремонт не проходить контроль якості з першого разу

```mermaid
sequenceDiagram
    autonumber
    actor Technician as Майстер
    participant UI as Інтерфейс майстерні
    participant Flow as Координатор замовлення
    participant OR as Репозиторій замовлень
    participant WR as Сервіс робіт
    Technician->>UI: Відкрити замовлення на контроль
    activate UI
    UI->>Flow: findOrder(orderId)
    activate Flow
    Flow->>OR: findOrder(orderId)
    activate OR
    OR-->>Flow: status=quality_check
    deactivate OR
    Flow-->>UI: result
    deactivate Flow
    UI-->>Technician: Показати дані ремонту
    deactivate UI
    Technician->>UI: Зафіксувати результат перевірки
    activate UI
    UI->>Flow: Обробити результат контролю
    activate Flow
    alt Виявлено недоліки
        Flow->>OR: setStatus(orderId, in_progress)
        activate OR
        OR-->>Flow: Статус оновлено
        deactivate OR
        Flow-->>UI: Передати перелік недоліків
        UI-->>Technician: Показати недоліки
        loop Поки контроль не пройдено
            Technician->>UI: Зафіксувати виправлення
            UI->>Flow: createWorkRecord(orderId, technicianId, description)
            Flow->>WR: createWorkRecord(orderId, technicianId, description)
            activate WR
            WR-->>Flow: Запис збережено
            deactivate WR
            Flow-->>UI: result
            UI->>Flow: setStatus(orderId, quality_check)
            Flow->>OR: setStatus(orderId, quality_check)
            activate OR
            OR-->>Flow: status=quality_check
            deactivate OR
            Flow-->>UI: result
            Technician->>UI: Перевірити результат повторно
            UI->>Flow: checkQuality(orderId, result)
            alt Недоліки залишилися
                Flow->>OR: setStatus(orderId, in_progress)
                activate OR
                OR-->>Flow: updated
                deactivate OR
            else Контроль пройдено
                Note over Flow: Вийти з циклу
            end
        end
        UI->>Flow: Підтвердити успішний контроль
        Flow->>OR: setStatus(orderId, ready)
        activate OR
        OR-->>Flow: status=ready
        deactivate OR
        Flow-->>UI: Замовлення готове
    else Недоліків не виявлено
        Flow->>OR: setStatus(orderId, ready)
        activate OR
        OR-->>Flow: status=ready
        deactivate OR
        Flow-->>UI: Замовлення готове
    end
    deactivate Flow
    UI-->>Technician: Показати підсумковий статус ready
    deactivate UI
```

## S7 — Діагноз не встановлено

```mermaid
sequenceDiagram
    autonumber
    actor Technician as Майстер
    actor Receptionist as Приймальник
    participant UI as Інтерфейс майстерні
    participant Flow as Координатор замовлення
    participant OR as Репозиторій замовлень
    Technician->>UI: Відкрити замовлення для діагностики
    activate UI
    UI->>Flow: findOrder(orderId)
    activate Flow
    Flow->>OR: findOrder(orderId)
    activate OR
    OR-->>Flow: status=received
    deactivate OR
    Flow-->>UI: result
    deactivate Flow
    UI-->>Technician: Показати дані інструмента
    deactivate UI
    Technician->>UI: Причину несправності не встановлено
    activate UI
    UI->>Flow: Завершити діагностику без діагнозу
    activate Flow
    alt Діагноз не встановлено
        Flow->>OR: getStatus(orderId)
        activate OR
        OR-->>Flow: status=received
        deactivate OR
        Note over Flow,OR: Не зберігати непідтверджений діагноз та оцінку
        Flow-->>UI: Повернути результат «діагноз не встановлено»
    else Діагноз встановлено
        Flow->>OR: saveDiagnosis(orderId, diagnosis, estimate)
        activate OR
        OR-->>Flow: Дані збережено
        deactivate OR
        Flow-->>UI: Діагностику завершено
    end
    ## S8 - Термін гарантії закінчився

```mermaid
sequenceDiagram
    autonumber
    actor Client as Клієнт
    actor Receptionist as Приймальник
    participant UI as Інтерфейс майстерні
    participant Flow as Координатор замовлення
    participant OR as Репозиторій замовлень

    Client->>Receptionist: Повторне звернення
    Receptionist->>UI: Перевірити гарантію
    UI->>Flow: checkWarranty(orderId)
    Flow->>OR: getWarrantyDate(orderId)
    OR-->>Flow: warranty_until

    alt Гарантія закінчилася
        Flow-->>UI: Гарантія недійсна
        UI-->>Receptionist: Запропонувати платний ремонт
        Receptionist->>Client: Пропонує звичайний платний ремонт
    else Термін гарантії ще діє
        Flow-->>UI: Потрібна перевірка причини несправності
        UI-->>Receptionist: Направити на діагностику
    end
```
    ## S9 - Відсутній аксесуар під час видачі

```mermaid
sequenceDiagram
    autonumber
    actor Receptionist as Приймальник
    participant UI as Інтерфейс майстерні
    participant Flow as Координатор замовлення
    participant OR as Репозиторій замовлень

    Receptionist->>UI: Перевірити комплектність
    UI->>Flow: checkAccessories(orderId, actualAccessories)
    Flow->>OR: getAccessories(orderId)
    OR-->>Flow: Перелік прийнятих аксесуарів

    alt Аксесуар відсутній
        Flow-->>UI: Видачу заблоковано
        UI-->>Receptionist: Усунути невідповідність
        Note over Flow,OR: Статус залишається ready
    else Комплектність підтверджено
        Flow-->>UI: Видачу дозволено
        UI-->>Receptionist: Можна видати інструмент
    end
```
    deactivate Flow
    UI-->>Technician: Показати результат діагностики
    UI-->>Receptionist: Передати результат діагностики
    deactivate UI
```
