# Architecture Deep Dive

## Clean Architecture Layers

The project strictly follows **Clean Architecture** principles with four layers:

```
┌─────────────────────────────────────────────────────────────────┐
│                    DEPI.API (Presentation Layer)                 │
│  Controllers · Middleware · Filters · Program.cs · SeedData     │
│  Rate Limiting · CORS · Swagger · Health Checks                 │
│                                                                 │
│  Responsibility: HTTP concerns, routing, serialization          │
│  Depends on: DEPI.Application, DEPI.Infrastructure (via DI)     │
├─────────────────────────────────────────────────────────────────┤
│                DEPI.Application (Application Layer)              │
│  UseCases (CQRS) · DTOs · Interfaces · MappingProfiles          │
│  Common (Result, Errors) · Behaviors · Services                 │
│                                                                 │
│  Responsibility: Business logic orchestration, validation,      │
│                 mapping, use case execution                     │
│  Depends on: DEPI.Domain                                        │
├─────────────────────────────────────────────────────────────────┤
│                   DEPI.Domain (Domain Layer)                     │
│  Entities · ValueObjects · Enums · DomainEvents                 │
│  Interfaces (IRepository<T>) · Common (Base Classes)            │
│                                                                 │
│  Responsibility: Core business rules, entities, invariants      │
│  Depends on: Nothing (core of the onion)                        │
├─────────────────────────────────────────────────────────────────┤
│             DEPI.Infrastructure (Infrastructure Layer)           │
│  Persistence (DbContext, Configurations, Migrations)            │
│  Repositories · Services · Identity Setup                      │
│                                                                 │
│  Responsibility: Data access, external services, configurations │
│  Depends on: DEPI.Application (interfaces), DEPI.Domain          │
└─────────────────────────────────────────────────────────────────┘
```

---

## CQRS Pattern with MediatR

Every use case is split into **Commands** (writes) and **Queries** (reads):

### File Structure Convention

```
UseCases/
└── {FeatureArea}/
    ├── {Action}{Entity}/
    │   ├── {Action}{Entity}Command.cs      ← IRequest<T>
    │   └── {Action}{Entity}CommandHandler.cs ← IRequestHandler<,>
    └── Get{Entity}s/
        ├── Get{Entity}sQuery.cs
        └── Get{Entity}sQueryHandler.cs
```

### Example: Create Project Flow

```csharp
// 1. Command Definition (CreateProjectCommand.cs)
public record CreateProjectCommand(
    Guid OwnerId,
    string Title,
    string Description,
    ProjectType Type,
    decimal? BudgetMin,
    decimal? BudgetMax,
    decimal? FixedPrice,
    DateTime Deadline,
    List<Guid> Skills,
    ExperienceLevel RequiredLevel,
    bool NDARequired
) : IRequest<Result<ProjectResponse>>;

// 2. Validator (co-located) uses FluentValidation
public class CreateProjectCommandValidator : AbstractValidator<CreateProjectCommand>
{
    // Rules: Title required, max 200, Description max 2000,
    //        BudgetMax >= BudgetMin, Deadline > now
}

// 3. Handler (CreateProjectCommandHandler.cs)
public class CreateProjectCommandHandler
    : IRequestHandler<CreateProjectCommand, Result<ProjectResponse>>
{
    public async Task<Result<ProjectResponse>> Handle(
        CreateProjectCommand cmd, CancellationToken ct)
    {
        // Verify user exists
        // Ensure identity verified
        // Prevent duplicate projects
        // Create domain entity: Project.Create(...)
        // entity.SetSkills(cmd.Skills)
        // Save to repository
        // Map to DTO via AutoMapper
        // Return Result<ProjectResponse>.Success(dto)
    }
}
```

### Pipeline Behaviors (MediatR Decorators)

Registered in `ApplicationDI.cs`, executed in order:

```
Command/Query
    │
    ▼
┌──────────────────────────┐
│ 1. LoggingBehavior        │ Logs: "[DEPI] Handling CreateProjectCommand"
│    (all requests)          │       "[DEPI] Handled CreateProjectCommand - Success"
└──────────┬───────────────┘
           ▼
┌──────────────────────────┐
│ 2. UnhandledException     │ try/catch wrapper
│    Behavior                │ Converts exceptions to Result<T>.Failure()
│    (Result<T> only)        │ Prevents exceptions propagating to API
└──────────┬───────────────┘
           ▼
┌──────────────────────────┐
│ 3. FluentValidation       │ Validates command properties
│    (auto-discovered)       │ On failure: throws ValidationException
└──────────┬───────────────┘
           ▼
       Handler.Execute()
```

---

## Result Pattern

Instead of throwing exceptions for expected failures, handlers return `Result<T>`:

```csharp
// Success
return Result<ProjectResponse>.Success(response);

// Failure with error code
return Result<ProjectResponse>.Failure(
    "Project not found",
    ErrorCode.ProjectNotFound);
```

### Functional Extensions (`ResultExtensions.cs`)

```csharp
// Compose operations without null checks
var result = await GetUser(userId)
    .BindAsync(user => ValidateUser(user))
    .MapAsync(user => CreateProject(user, cmd))
    .Ensure(project => project.Status == Draft, "Project must be draft");
```

---

## Domain-Driven Design Elements

### Static Factory Methods

Entities use private constructors and public static `Create()` methods:

```csharp
public class Project : AuditableEntity
{
    private Project() { } // Private constructor
    
    public static Project Create(
        Guid ownerId, string title, string description, ...)
    {
        // All business invariants enforced HERE
        if (string.IsNullOrWhiteSpace(title))
            throw new ArgumentException("Title is required");
        
        return new Project
        {
            Id = Guid.NewGuid(),
            OwnerId = ownerId,
            Title = title,
            Status = ProjectStatus.Draft,
            CreatedAt = DateTime.UtcNow
        };
    }
    
    // State transitions with business rules
    public void Open()
    {
        if (Status != ProjectStatus.Draft)
            throw new InvalidOperationException("Only draft projects can be opened");
        Status = ProjectStatus.Open;
        RaiseDomainEvent(new ProjectOpenedEvent(Id));
    }
}
```

### Domain Events

Entities can raise events that are processed after `SaveChangesAsync()`:

```csharp
public class UserRegisteredEvent : DomainEventBase
{
    public Guid UserId { get; }
    public string Email { get; }
    public string FullName { get; }
    
    // Handled post-save to send welcome email, initialize wallet, etc.
}
```

---

## Dependency Injection Flow

```csharp
// Program.cs
builder.Services.AddInfrastructure(connectionString);
builder.Services.AddApplication();

// InfrastructureDI.cs - registers 64+ scoped services
services.AddDbContext<ApplicationDbContext>(...);
services.AddIdentity<User, Role>(...).AddEntityFrameworkStores<ApplicationDbContext>();
services.AddScoped<IUserRepository, UserRepository>();
services.AddScoped<IProjectRepository, ProjectRepository>();
// ... 60+ more repository registrations

// ApplicationDI.cs - registers MediatR + pipeline + validators + AutoMapper
services.AddMediatR(cfg => cfg.RegisterServicesFromAssembly(assembly));
services.AddValidatorsFromAssembly(assembly);
services.AddTransient(typeof(IPipelineBehavior<,>), typeof(LoggingBehavior<,>));
services.AddTransient(typeof(IPipelineBehavior<,>), typeof(UnhandledExceptionBehavior<,>));
```

---

## Exception Handling Strategy

### Layer 1: Handler-Level (UnhandledExceptionBehavior)
Catches exceptions in handlers returning `Result<T>` and wraps them as failures.

### Layer 2: Controller-Level (try/catch)
Catches `InvalidOperationException` and maps to appropriate HTTP status codes.

### Layer 3: Middleware-Level (ExceptionHandlingMiddleware)
Global catch-all. Maps exception types to structured JSON:

```json
// 400 - Validation Error
{ "error": "Title is required", "type": "validation_error", "fields": { "Title": "..." } }

// 404 - Not Found
{ "error": "Project not found", "type": "not_found" }

// 500 - Internal Error
{ "error": "An internal error occurred", "type": "internal_error" }
```

---

## API Middleware Pipeline Order

```
1. ExceptionHandlingMiddleware   — Wraps everything, global error handling
2. Swagger UI (Dev only)         — API documentation
3. HTTPS Redirection             — Enforce HTTPS
4. CORS                          — Allow cross-origin requests
5. Authentication                — Validate JWT Bearer token
6. Authorization                 — Check [Authorize] roles/claims
7. Rate Limiting                 — 100 req/min per client
8. Health Checks                 — At /health
9. MapControllers                — Route to controllers
```

---

## Key Statistics

| Layer | Files | Purpose |
|-------|-------|---------|
| Domain | 19 entity groups, 14 enums | Core business rules |
| Application | 23 use case areas, 12 DTO groups | Business logic orchestration |
| Infrastructure | 23 repository files, 25 config files | Data access & external services |
| API | 24 controllers, 1 middleware | HTTP handling & routing |
