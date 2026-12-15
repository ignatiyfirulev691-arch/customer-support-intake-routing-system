# Multi-Agent Orchestrator PoC

**Статус:** PoC  
**Тип:** AI agents · orchestration · task decomposition

## Цель

Проверить модель работы, в которой один Coordinator получает большую задачу, сам разбивает её на независимые направления, запускает специализированных subagents и собирает общий результат.

## Архитектура

```mermaid
flowchart TD
  A[User task] --> B[Coordinator]
  B --> C[Messaging Agent]
  B --> D[CRM Agent]
  B --> E[Data / Audit Agent]
  C --> F[Coordinator synthesis]
  D --> F
  E --> F
  F --> G[Final result]
```

Проверяемые свойства:
- минимум несколько subagents;
- независимые контексты;
- параллельное выполнение независимых веток;
- steering конкретного агента без перезапуска остальных;
- продолжение отдельной ветки следующим turn;
- durable session/context.

## Моя роль

- постановка acceptance criteria;
- проектирование сценария live acceptance;
- проверка изоляции контекстов и steering;
- разделение архитектурного PoC и доказательства реального API-выполнения.

## Ценность

PoC показывает, как убрать ручное копирование задач между несколькими AI-чатами и превратить это в управляемую оркестрацию.
