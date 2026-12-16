# Лабораторна робота №1. Домен і модель даних

Майстерня реставрації та ремонту музичних інструментів.

- [Специфікація](spec.md)
- [ER-модель Mermaid](er-model.mmd)
- [ADR](ADR.md)
- [Аудит](audit.md)
- [DEFENSE](DEFENSE.md)
- [Використання AI](ai/README.md)

Рендер моделі доступний нижче через Mermaid у GitHub.

```mermaid
erDiagram
    CLIENT ||--o{ INSTRUMENT : owns
    INSTRUMENT ||--o{ REPAIR_ORDER : has
    REPAIR_ORDER ||--o{ WORK_RECORD : contains
    TECHNICIAN ||--o{ WORK_RECORD : performs
    REPAIR_ORDER ||--o{ REPAIR_PART_USAGE : uses
    PART ||--o{ REPAIR_PART_USAGE : is_used_by

    CLIENT {
        string client_id
        string full_name
        string phone
        string email
        datetime created_at
    }

    INSTRUMENT {
        string instrument_id

        string category
        string manufacturer
        string model_name
        string serial_number
        string received_condition
    }

    REPAIR_ORDER {
        string order_id

        string diagnosis
        string status
        decimal estimated_price
        decimal final_price
        datetime created_at
        datetime handed_over_at
    }

    TECHNICIAN {
        string technician_id
        string full_name
        string specialization
        string phone
        boolean is_active
    }

    WORK_RECORD {
        string work_record_id

        string description
        datetime started_at
        datetime finished_at
        decimal labor_cost
    }

    PART {
        string part_id
        string name
        string sku
        decimal unit_price
        integer stock_quantity
    }

    REPAIR_PART_USAGE {
        string usage_id

        integer quantity
        decimal unit_price_at_usage
    }
```
