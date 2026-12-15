# Игнатий Фирулев — AI Automation & CRM Integration Portfolio

> Я помогаю компаниям сокращать ручную работу, связывать CRM и внутренние сервисы, не терять заявки и данные, автоматизировать контроль и отчётность и внедрять AI там, где он даёт практическую пользу.

**Роль:** AI Automation & CRM Integration Specialist  
**Фокус:** автоматизация бизнес-процессов · CRM · AI/LLM/RAG · API · данные · QA/RCA  
**Контакты:** [Telegram @yamamot00](https://t.me/yamamot00) · ignatiyfirulev691@gmail.com

---

## Что здесь важно

Это портфолио основано на реальных коммерческих задачах и личных технических проектах.

Production-код, клиентские данные, внутренние URL, токены, ключи и конфигурации работодателя не публикуются. Для коммерческих проектов здесь размещены **обезличенные case studies**: бизнес-задача, моя роль, архитектурный подход, проверки и результат.

Статусы:
- **Production** — решение работало/работает в рабочем контуре.
- **QA / Pilot** — решение реализовано и проверено, но ограничено тестовым или пилотным контуром.
- **PoC** — исследовательский прототип.

---

## Флагманские проекты

| Проект | Статус | Что решал |
|---|---|---|
| [AI/RAG Lead Qualification & CRM Handoff](portfolio/01-ai-rag-lead-qualification.md) | **Production** | AI первым отвечает клиенту, собирает ключевые данные, использует базу знаний, создаёт/обновляет CRM и передаёт клиента сотруднику |
| [CRM Lead Routing Engine](portfolio/02-crm-lead-routing-engine.md) | **Production** | Автоматическое распределение заявок по направлению, языку, доступности и весам |
| [CRM Data Mirror & Stale-Write Protection](portfolio/03-crm-data-mirror.md) | **Production** | Надёжная синхронизация CRM → PostgreSQL/Supabase и защита данных от устаревших обновлений |
| [Messaging Reliability Audit](portfolio/04-messaging-reliability-audit.md) | **Production RCA** | Аудит 12 000+ сообщений и поиск причин, почему коммуникации не попадали в CRM |
| [Sales Performance Analytics & Reporting](portfolio/05-sales-performance-analytics.md) | **Production** | Автоматические отчёты и контроль скорости реакции, follow-up, задач и качества CRM |
| [Telegram Business → AI/RAG](portfolio/06-telegram-business-ai-channel.md) | **QA / Pilot** | Новый канал Telegram Business без переписывания основной AI-логики |

---

## Другие проекты

| Проект | Статус | Что решал |
|---|---|---|
| [Property Multilisting Automation](portfolio/07-property-multilisting-automation.md) | **Production / QA validated** | Из материалов застройщика — структурированные данные и черновики объектов для сайта и площадок |
| [CRM Task Catcher & Silent-Deal Monitoring](portfolio/08-crm-task-catcher-monitoring.md) | **Production** | Автоматический контроль сделок без следующего шага и напоминания сотрудникам |
| [Multi-Agent Orchestrator](portfolio/09-multi-agent-orchestrator-poc.md) | **PoC** | Coordinator разбивает задачу, запускает специализированных агентов и собирает общий результат |
| [Website Lead Intake Watchdog](portfolio/10-website-lead-watchdog.md) | **Production** | Контроль падений цепочки заявок с сайта до CRM и оповещение только по новым сбоям |
| [GA4 Content Analytics & Weekly Reporting](portfolio/11-ga4-content-analytics.md) | **Production** | События чтения статей, CTA и автоматический еженедельный отчёт по сайту и блогу |
| [Telephony Integration Architecture](portfolio/12-telephony-integration-architecture.md) | **QA / Architecture** | Провайдер-независимая схема телефонии, звонков, записей и CRM-интеграции |

---

## Отдельный технический проект с кодом

### [Customer Support Intake & Routing System](README.md)

Личный portfolio MVP с рабочим **n8n workflow**, двумя **Python/Flask REST API**, маршрутизацией по данным из нескольких источников, human handoff и четырьмя проверенными сценариями.

В отличие от коммерческих кейсов, здесь код и тестовые данные можно посмотреть напрямую.

---

## Что я могу сделать для команды

- разобрать процесс и найти ручные/ненадёжные участки;
- связать CRM, сайт, мессенджеры, базы данных и внешние API;
- автоматизировать обработку заявок, назначение ответственных и контроль следующих действий;
- внедрить AI-помощника с базой знаний и передачей сложных кейсов человеку;
- построить отчётность и мониторинг без ручного сбора данных;
- локализовать причину production-сбоя по всей цепочке систем;
- довести изменение от требования до QA, безопасного rollout и проверки после запуска.

## Инструменты

n8n · REST API · Webhooks · HTTP/JSON · PostgreSQL · Supabase · SQL · amoCRM · Telegram · WhatsApp/WABA · LLM · RAG · AI Agents · MCP · Python/Flask · QA · Regression Testing · RCA · Rollout/Rollback
