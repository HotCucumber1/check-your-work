# Диаграмма классов приложения

Backend строится по чистой архитектуре с DDD (см. [adr/002-app-type.md](../adr/002-app-type.md) и [adr/004-domain-model.md](../adr/004-domain-model.md)):

- **Domain** — агрегаты, инварианты, доменные сервисы; не зависит ни от чего.
- **Application** — use cases, политики прав, транзакционные границы, outbox.
- **Infrastructure** — реализации портов: PostgreSQL, File Storage, RabbitMQ, адаптеры LMS/TurnItIn, HTTP.

Зависимости направлены строго внутрь: Infrastructure → Application → Domain. Порты (интерфейсы) объявлены в Domain/Application, реализованы в Infrastructure.

```mermaid
classDiagram
    direction TB

    %% ===================== DOMAIN =====================
    namespace Domain {
        class User {
            <<aggregate root>>
            +UserId id
            +string displayName
            +Email email
            +Role role
            +anonymize()
        }

        class Course {
            <<aggregate root>>
            +CourseId id
            +string title
            +LmsCourseId lmsId
            +enrollments() Enrollment
        }

        class Assignment {
            <<aggregate root>>
            +AssignmentId id
            +string title
            +DateTime deadline
            +AssignmentStatus status
            +publish(now)
            +changeDeadline(dt, now)
            +currentCriteria() GradingCriteriaVersion
        }

        class GradingCriteriaVersion {
            <<entity, immutable>>
            +CriteriaVersionId id
            +int versionNumber
            +list~TestDefinition~ tests
            +list~MetricDefinition~ metrics
            +ScoreFormula formula
        }

        class Submission {
            <<aggregate root>>
            +SubmissionId id
            +StudentId studentId
            +AssignmentId assignmentId
            +CriteriaVersionId criteriaVersion
            +DateTime submittedAt
            +SubmissionStatus status
            +SourceRef source
            +accept(now, isEnrolled) Result
            +transitionTo(next) Result
        }

        class GradingResult {
            <<entity, append-only>>
            +GradingResultId id
            +SubmissionId submissionId
            +CriteriaVersionId criteriaVersion
            +list~TestOutcome~ testOutcomes
            +list~Metric~ metrics
            +Score score
            +DateTime gradedAt
        }

        class PlagiarismReport {
            <<entity, append-only>>
            +ReportId id
            +SubmissionId submissionId
            +list~InternalMatch~ internalMatches
            +ExternalSimilarityReport external
            +PlagiarismStatus status
        }

        class GradeSync {
            <<entity>>
            +SyncId id
            +AssignmentId assignmentId
            +list~GradeEntry~ entries
            +SyncStatus status
            +recordError(entry, cause)
        }

        class AuditEntry {
            <<entity>>
            +AuditId id
            +DateTime occurredAt
            +ActorRef actor
            +string action
            +string details
        }

        class ScoreCalculator {
            <<domain service>>
            +calculate(GradingCriteriaVersion, list~TestOutcome~, list~Metric~) Score
        }

        class SimilarityDetector {
            <<domain service>>
            +compareTokens(SourceRef, SourceRef) SimilarityScore
        }

        class SubmissionRepository {
            <<repository, port>>
            +byId(SubmissionId) Submission
            +add(Submission)
        }

        class AssignmentRepository {
            <<repository, port>>
            +byId(AssignmentId) Assignment
            +add(Assignment)
        }

        class UserRepository {
            <<repository, port>>
            +byId(UserId) User
        }
    }

    %% ===================== APPLICATION =====================
    namespace Application {
        class SubmitSolutionUseCase {
            <<use case>>
            -SubmissionRepository submissions
            -AssignmentRepository assignments
            -UserRepository users
            -StoragePort storage
            -QueuePort queue
            -AccessPolicy policy
            +execute(SubmitCommand) Result
        }

        class RunGradingUseCase {
            <<use case, worker-side result handling>>
            -SubmissionRepository submissions
            -GradingResultRepository results
            -ScoreCalculator calculator
            -QueuePort queue
            +execute(ExecutionResult) Result
        }

        class SyncGradesToLmsUseCase {
            <<use case>>
            -AssignmentRepository assignments
            -LmsPort lms
            -QueuePort queue
            -AccessPolicy policy
            +execute(SyncCommand) Result
        }

        class AuditQueryUseCase {
            <<use case>>
            -AuditRepository audit
            -AccessPolicy policy
            +execute(AuditQuery) AuditReport
        }

        class AccessPolicy {
            <<policy>>
            +check(Actor, Action, ResourceId) bool
        }

        class OutboxDispatcher {
            <<background>>
            -OutboxRepository outbox
            -QueuePort queue
            +dispatchPending()
        }

        class SubmissionRepository {
            <<interface>>
        }
        class AssignmentRepository {
            <<interface>>
        }
        class UserRepository {
            <<interface>>
        }
        class AuditRepository {
            <<interface>>
        }
        class OutboxRepository {
            <<interface>>
        }
        class QueuePort {
            <<port>>
            +publish(QueueMessage)
        }
        class StoragePort {
            <<port>>
            +save(SubmissionId, bytes) SourceRef
            +load(SourceRef) bytes
        }
        class SandboxPort {
            <<port>>
            +enqueue(ExecutionTask)
            +results() ExecutionResult
        }
        class LmsPort {
            <<port>>
            +fetchDirectory() LmsDirectory
            +submitGrades(list~GradeEntry~) list~GradeEntryResult~
        }
        class PlagiarismPort {
            <<port>>
            +submit(Submission) ExternalCheckRef
            +pollResult(ExternalCheckRef) ExternalSimilarityReport
        }
    }

    %% ===================== INFRASTRUCTURE =====================
    namespace Infrastructure {
        class PostgresSubmissionRepository {
            <<adapter>>
        }
        class PostgresAssignmentRepository {
            <<adapter>>
        }
        class PostgresUserRepository {
            <<adapter>>
        }
        class PostgresAuditRepository {
            <<adapter>>
        }
        class PostgresOutboxRepository {
            <<adapter>>
        }
        class FileStorageAdapter {
            <<adapter>>
            +SHA256 verification
        }
        class RabbitMqAdapter {
            <<adapter>>
        }
        class SandboxAdapter {
            <<adapter, VM-2>>
            +Docker + runsc
        }
        class LmsRestAdapter {
            <<adapter>>
            +retry, idempotency keys
        }
        class TurnItInAdapter {
            <<adapter>>
            +polling, idempotency keys
        }
        class HttpRouter {
            <<adapter>>
            +auth middleware
        }
    }

    %% --- Доменные связи ---
    User "1" --> "0..*" Submission : author
    Course "1" o-- "0..*" Assignment
    Assignment "1" *-- "1..*" GradingCriteriaVersion
    Submission "1" --> "1" GradingCriteriaVersion : fixed
    Submission "1" --> "0..*" GradingResult
    Submission "1" --> "0..1" PlagiarismReport
    Assignment "1" --> "0..*" GradeSync
    ScoreCalculator ..> GradingCriteriaVersion
    ScoreCalculator ..> GradingResult
    SimilarityDetector ..> PlagiarismReport

    %% --- Application зависит от домена и портов ---
    SubmitSolutionUseCase ..> Submission
    SubmitSolutionUseCase ..> Assignment
    SubmitSolutionUseCase ..> AccessPolicy
    RunGradingUseCase ..> GradingResult
    RunGradingUseCase ..> ScoreCalculator
    SyncGradesToLmsUseCase ..> GradeSync
    AuditQueryUseCase ..> AuditEntry
    OutboxDispatcher ..> QueuePort

    %% --- Infrastructure реализует порты ---
    PostgresSubmissionRepository ..|> SubmissionRepository
    PostgresAssignmentRepository ..|> AssignmentRepository
    PostgresUserRepository ..|> UserRepository
    PostgresAuditRepository ..|> AuditRepository
    PostgresOutboxRepository ..|> OutboxRepository
    FileStorageAdapter ..|> StoragePort
    RabbitMqAdapter ..|> QueuePort
    SandboxAdapter ..|> SandboxPort
    LmsRestAdapter ..|> LmsPort
    TurnItInAdapter ..|> PlagiarismPort
```

Правила, фиксируемые архитектурными тестами (см. [adr/010-testing.md](../adr/010-testing.md)):

1. `Domain` не импортирует `Application` и `Infrastructure`.
2. `Application` не импортирует конкретные адаптеры — только порты.
3. Модули (Identity, Assignments, Submissions, Grading, Plagiarism, LMS Gateway, Audit) не обращаются к внутренностям друг друга — только через порты и доменные события.
4. Репозитории и порты объявлены на стороне Domain/Application, реализации — только в Infrastructure.
