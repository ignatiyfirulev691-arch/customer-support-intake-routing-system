# CRM Data Mirror & Stale-Write Protection

**Статус:** Production  
**Тип:** data integration · CRM · PostgreSQL/Supabase

## Бизнес-задача

Отчёты, AI-боты и внутренние сервисы не должны каждый раз читать CRM напрямую. Нужен актуальный слой данных, которому можно доверять.

## Решение

Развитие зеркала CRM → PostgreSQL/Supabase:
- синхронизация сделок и связанных данных;
- использование зеркала для отчётности и автоматизаций;
- анализ нескольких процессов, которые могли писать в одну и ту же запись;
- защита от ситуации, когда более старое событие перезаписывает новые данные;
- проверка прав и поведения после изменений.

```mermaid
flowchart LR
  A[CRM events / sync] --> B[Validation]
  B --> C{Newer than stored?}
  C -- Yes --> D[(PostgreSQL / Supabase)]
  C -- No --> E[Ignore stale write]
  D --> F[Reports]
  D --> G[Automation]
  D --> H[AI services]
```

## Моя роль

- аудит data flow и writer-ов;
- поиск race/stale-write рисков;
- постановка acceptance criteria;
- QA исправления и проверка регрессий;
- контроль rollout.

## Результат

Зеркало стало устойчивее к конфликтующим и устаревшим обновлениям, что снизило риск искажений в отчётах и downstream-автоматизациях.
