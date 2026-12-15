# Telegram Business → AI/RAG Integration

**Статус:** QA / Pilot  
**Тип:** messaging integration · AI · channel architecture

## Бизнес-задача

Подключить Telegram Business к существующей AI/RAG-логике, не создавая второй независимый бот и не дублируя CRM-бизнес-правила.

## Решение

Новый канал спроектирован как отдельный intake, который приводит события Telegram к общему формату и дальше использует существующие routing/RAG/CRM-компоненты.

Особенности:
- webhook intake;
- буферизация короткой серии сообщений в один turn;
- защита от повторной обработки;
- пауза AI, когда в диалог вошёл сотрудник;
- безопасное хранение токена через backend secrets;
- отдельный QA-контур до production.

```mermaid
flowchart LR
  A[Telegram Business] --> B[Webhook Intake]
  B --> C[Message Buffer]
  C --> D[Common Router]
  D --> E[RAG / AI]
  E --> F[CRM / Handoff]
```

## Моя роль

- проектирование канального адаптера;
- сохранение общей бизнес-логики без копирования;
- QA буферизации и handoff;
- проработка безопасной работы с токеном;
- acceptance testing.

## Результат

Подтверждена архитектура, при которой новый канал можно добавить без отдельной логики квалификации и CRM.
