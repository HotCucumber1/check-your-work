# Check your work

Architectural implementation of [nealford.com](https://nealford.com/katas/list.html)'s kata "Check Your Work"

A university has greatly expanded its CS course and wants to be able to automate the grading of simple programming
assignments.

* Users: 300+ students per year, plus staff and admin.
* Requirements:
    1. students must be able to upload their source code, which will be run and graded
    2. grades and runs must be persistent and audit-able
    3. required plagiarism detection system involving comparing with other submissions and also submitting to a
       web-based service (TurnItIn).
    4. integration required with the University's learning management system (LMS)
    5. professor sets due date and time, after which submissions are rejected
    6. students can submit as many attempts as they want to improve their grade
    7. professors determine grading criteria, which may include metrics and/or tests
* Additional Context:
    1. University's LMS is mainframe based and quite difficult to make changes to grades are audited each year by
       state-based regulatory body
    3. University has very little budget for IT as it is building a spare stadium for SportsBall
    4. University has a record for highest-performing CS graduates in the country

## Навигация по репозиторию

| Файл                                         | Содержание                                           |
|----------------------------------------------|------------------------------------------------------|
| [use_cases.md](use_cases.md)                 | Сценарии использования системы (Use Cases)           |
| [step_sequences.md](step_sequences.md)       | Пошаговые sequence-сценарии для каждого Use Case     |
| [c4/context.mmd](c4/context.mmd)             | C4-диаграмма контекста системы                       |
| [c4/container.mmd](c4/container.mmd)         | C4-диаграмма контейнеров                             |
| [adr/sandbox.md](adr/sandbox.md)             | ADR: изолированное выполнение пользовательского кода |
| [presentation_plan.md](presentation_plan.md) | План презентации                                     |
