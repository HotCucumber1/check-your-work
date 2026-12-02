# [Check your work](https://fundamentalsofsoftwarearchitecture.com/katas/kata?id=CheckYourWork)

## Навигация по репозиторию

### Анализ требований

| Файл                                   | Содержание                                       |
|----------------------------------------|--------------------------------------------------|
| [use_cases.md](use_cases.md)           | Сценарии использования системы (Use Cases)       |
| [step_sequences.md](step_sequences.md) | Пошаговые sequence-сценарии для каждого Use Case |

### Архитектурные решения (ADR)

| Файл                                                       | Содержание                                                             |
|------------------------------------------------------------|------------------------------------------------------------------------|
| [adr/001-sandbox.md](adr/001-sandbox.md)                   | ADR-001: изолированное выполнение кода (Docker + gVisor)               |
| [adr/002-app-type.md](adr/002-app-type.md)                 | ADR-002: тип приложения и архитектурный стиль (веб + Go, монолит)      |
| [adr/003-grading-pipeline.md](adr/003-grading-pipeline.md) | ADR-003: конвейер проверки и асинхронная обработка (RabbitMQ)          |
| [adr/004-domain-model.md](adr/004-domain-model.md)         | ADR-004: доменная модель (анемичная: сущности-данные, сервисы, репозитории) + диаграмма |
| [adr/005-database.md](adr/005-database.md)                 | ADR-005: БД и хранение данных (PostgreSQL + File Storage, append-only) |
| [adr/006-infrastructure.md](adr/006-infrastructure.md)     | ADR-006: инфраструктура (две VM, Docker Compose)                       |
| [adr/007-rbac.md](adr/007-rbac.md)                         | ADR-007: ролевая модель и права доступа                                |
| [adr/008-lms-integration.md](adr/008-lms-integration.md)   | ADR-008: интеграция с LMS (REST, anti-corruption layer, outbox)        |
| [adr/009-plagiarism.md](adr/009-plagiarism.md)             | ADR-009: обнаружение плагиата и интеграция с TurnItIn                  |
| [adr/010-testing.md](adr/010-testing.md)                   | ADR-010: стратегия тестирования                                        |

### Документы и диаграммы

| Файл                                               | Содержание                                                |
|----------------------------------------------------|-----------------------------------------------------------|
| [docs/security-model.md](docs/security-model.md)   | Модель угроз и границы доверия (таблица угроз T1–T18)     |
| [c4/context.c4](c4/context.c4)                     | C4 System Context (LikeC4)                                |
| [c4/container.c4](c4/container.c4)                 | C4 Container (LikeC4)                                     |
| [c4/component.c4](c4/component.c4)                 | C4 Component — Backend (LikeC4)                           |
| [c4/deployment.c4](c4/deployment.c4)               | C4 Deployment (LikeC4)                                    |

## Описание каты:

> Architectural implementation of [nealford.com](https://nealford.com/katas/list.html)'s kata "Check Your Work"
>
> A university has greatly expanded its CS course and wants to be able to automate the grading of simple programming
> assignments.
>
> * Users: 300+ students per year, plus staff and admin.
> * Requirements:
>    1. students must be able to upload their source code, which will be run and graded
>    2. grades and runs must be persistent and audit-able
>    3. required plagiarism detection system involving comparing with other submissions and also submitting to a
> web-based service (TurnItIn).
>    4. integration required with the University's learning management system (LMS)
>    5. professor sets due date and time, after which submissions are rejected
>    6. students can submit as many attempts as they want to improve their grade
>    7. professors determine grading criteria, which may include metrics and/or tests
>* Additional Context:
>    1. University's LMS is mainframe based and quite difficult to make changes to grades are audited each year by
> state-based regulatory body
>    3. University has very little budget for IT as it is building a spare stadium for SportsBall
>    4. University has a record for highest-performing CS graduates in the country
