# Backend Architecture & Folder Structure

**Inventory Hold Service** - Clean Architecture with DDD-light Pattern

---

## Overview

- **Architecture Pattern**: Clean Architecture
- **Design Pattern**: Domain-Driven Design (DDD-light)
- **Project Structure**: Single monolithic project
- **Technology Stack**: .NET 10, ASP.NET Core, MongoDB, Redis, RabbitMQ
- **API Documentation**: Swagger/OpenAPI 3.0

---

## Folder Structure

```
Inventory/
├── src/
│   ├── Domain/
│   │   ├── Entities/
│   │   │   ├── Product.cs
│   │   │   ├── Hold.cs
│   │   │   └── HoldItem.cs
│   │   │
│   │   ├── Aggregates/
│   │   │   └── InventoryAggregate.cs
│   │   │
│   │   ├── ValueObjects/
│   │   │   ├── ProductId.cs
│   │   │   ├── HoldId.cs
│   │   │   └── HoldStatus.cs
│   │   │
│   │   ├── Events/
│   │   │   ├── HoldCreatedDomainEvent.cs
│   │   │   ├── HoldReleasedDomainEvent.cs
│   │   │   └── HoldExpiredDomainEvent.cs
│   │   │
│   │   └── Exceptions/
│   │       ├── InvalidHoldException.cs
│   │       ├── InsufficientInventoryException.cs
│   │       └── HoldExpiredException.cs
│   │
│   ├── Application/
│   │   ├── DTOs/
│   │   │   ├── CreateHoldRequest.cs
│   │   │   ├── HoldResponse.cs
│   │   │   ├── InventoryResponse.cs
│   │   │   └── HoldItemDto.cs
│   │   │
│   │   ├── Services/
│   │   │   ├── IHoldService.cs
│   │   │   ├── HoldService.cs
│   │   │   ├── IInventoryService.cs
│   │   │   └── InventoryService.cs
│   │   │
│   │   ├── UseCases/
│   │   │   ├── CreateHold/
│   │   │   │   ├── CreateHoldCommand.cs
│   │   │   │   ├── CreateHoldCommandHandler.cs
│   │   │   │   └── CreateHoldValidator.cs
│   │   │   │
│   │   │   ├── ReleaseHold/
│   │   │   │   ├── ReleaseHoldCommand.cs
│   │   │   │   └── ReleaseHoldCommandHandler.cs
│   │   │   │
│   │   │   ├── GetHoldById/
│   │   │   │   ├── GetHoldByIdQuery.cs
│   │   │   │   └── GetHoldByIdQueryHandler.cs
│   │   │   │
│   │   │   └── GetInventory/
│   │   │       ├── GetInventoryQuery.cs
│   │   │       └── GetInventoryQueryHandler.cs
│   │   │
│   │   ├── Mappings/
│   │   │   └── MappingProfile.cs
│   │   │
│   │   └── Interfaces/
│   │       ├── IUnitOfWork.cs
│   │       └── INotificationService.cs
│   │
│   ├── Infrastructure/
│   │   ├── Persistence/
│   │   │   ├── MongoDb/
│   │   │   │   ├── MongoDbContext.cs
│   │   │   │   └── Repositories/
│   │   │   │       ├── IRepository.cs
│   │   │   │       ├── BaseRepository.cs
│   │   │   │       ├── HoldRepository.cs
│   │   │   │       └── ProductRepository.cs
│   │   │   │
│   │   │   └── UnitOfWork.cs
│   │   │
│   │   ├── Caching/
│   │   │   ├── ICacheService.cs
│   │   │   └── RedisCacheService.cs
│   │   │
│   │   ├── Messaging/
│   │   │   ├── IEventPublisher.cs
│   │   │   ├── RabbitMqEventPublisher.cs
│   │   │   └── Events/
│   │   │       ├── HoldCreatedEvent.cs
│   │   │       ├── HoldReleasedEvent.cs
│   │   │       └── HoldExpiredEvent.cs
│   │   │
│   │   ├── Initialization/
│   │   │   ├── DatabaseSeeder.cs
│   │   │   └── SeedData.cs
│   │   │
│   │   ├── BackgroundServices/
│   │   │   └── HoldExpirationService.cs
│   │   │
│   │   └── Configuration/
│   │       ├── MongoDbSettings.cs
│   │       ├── RedisSettings.cs
│   │       ├── RabbitMqSettings.cs
│   │       └── AppSettings.cs
│   │
│   ├── Api/
│   │   ├── Controllers/
│   │   │   ├── HoldsController.cs
│   │   │   └── InventoryController.cs
│   │   │
│   │   ├── Middleware/
│   │   │   ├── ExceptionHandlingMiddleware.cs
│   │   │   └── LoggingMiddleware.cs
│   │   │
│   │   ├── Extensions/
│   │   │   ├── ServiceCollectionExtensions.cs
│   │   │   └── ApplicationBuilderExtensions.cs
│   │   │
│   │   └── Program.cs
│   │
│   └── Shared/
│       ├── Abstractions/
│       │   ├── IDomainEvent.cs
│       │   ├── ICommand.cs
│       │   ├── IQuery.cs
│       │   ├── ICommandHandler.cs
│       │   └── IQueryHandler.cs
│       │
│       ├── Utilities/
│       │   ├── IdGenerator.cs
│       │   └── DateTimeProvider.cs
│       │
│       └── Constants/
│           ├── ApiRoutes.cs
│           └── ErrorMessages.cs
│
├── tests/
│   ├── Inventory.Tests.Unit/
│   │   ├── Domain/
│   │   │   ├── HoldTests.cs
│   │   │   └── InventoryTests.cs
│   │   │
│   │   ├── Application/
│   │   │   ├── CreateHoldHandlerTests.cs
│   │   │   └── ReleaseHoldHandlerTests.cs
│   │   │
│   │   └── Inventory.Tests.Unit.csproj
│   │
│   ├── Inventory.Tests.Integration/
│   │   ├── Api/
│   │   │   ├── HoldsControllerTests.cs
│   │   │   └── InventoryControllerTests.cs
│   │   │
│   │   ├── Infrastructure/
│   │   │   ├── MongoDbRepositoryTests.cs
│   │   │   └── RedisCacheServiceTests.cs
│   │   │
│   │   └── Inventory.Tests.Integration.csproj
│   │
│   └── Inventory.Tests.Concurrency/
│       ├── ConcurrentHoldCreationTests.cs
│       └── Inventory.Tests.Concurrency.csproj
│
├── docker-compose.yml
├── Dockerfile
├── .gitignore
├── Inventory.csproj
├── Program.cs
├── appsettings.json
├── appsettings.Development.json
└── README.md
```

---

## Layer Descriptions

### 1. Domain Layer (`src/Domain/`)

**Purpose**: Core business logic and rules. No external dependencies.

#### Entities
- **Product.cs**: Represents a product with Id, Name, AvailableQuantity
- **Hold.cs**: Root entity representing a hold with status, timestamps, and items
- **HoldItem.cs**: Item within a hold (ProductId, Quantity)

#### Value Objects
Immutable objects that represent concepts without identity:
- **ProductId.cs**: Strongly-typed product identifier
- **HoldId.cs**: Strongly-typed hold identifier
- **HoldStatus.cs**: Enum/value object for hold state (Active, Released, Expired)

#### Domain Events
Events raised when important business actions occur:
- **HoldCreatedDomainEvent.cs**: Raised when hold is created
- **HoldReleasedDomainEvent.cs**: Raised when hold is released
- **HoldExpiredDomainEvent.cs**: Raised when hold expires

#### Exceptions
Domain-specific exceptions:
- **InvalidHoldException.cs**: Invalid hold state or operation
- **InsufficientInventoryException.cs**: Not enough inventory
- **HoldExpiredException.cs**: Hold has expired

#### Aggregates
- **InventoryAggregate.cs**: Optional root aggregate orchestrating holds and inventory

---

### 2. Application Layer (`src/Application/`)

**Purpose**: Use cases, application services, and orchestration. Depends only on Domain.

#### DTOs (Data Transfer Objects)
Contracts for API requests and responses:
- **CreateHoldRequest.cs**: API request to create hold
- **HoldResponse.cs**: API response with hold details
- **InventoryResponse.cs**: API response with product inventory
- **HoldItemDto.cs**: DTO for hold item

#### Services
Application-level services:
- **IHoldService.cs** & **HoldService.cs**: Orchestrates hold operations
- **IInventoryService.cs** & **InventoryService.cs**: Manages inventory operations

#### Use Cases (CQRS Pattern)
Organized by use case in separate folders:

**CreateHold/**
- **CreateHoldCommand.cs**: Command object with request data
- **CreateHoldCommandHandler.cs**: Handles the command, creates hold, publishes event
- **CreateHoldValidator.cs**: Validates input before processing

**ReleaseHold/**
- **ReleaseHoldCommand.cs**: Command to release hold
- **ReleaseHoldCommandHandler.cs**: Processes release, restores inventory

**GetHoldById/**
- **GetHoldByIdQuery.cs**: Query to fetch hold details
- **GetHoldByIdQueryHandler.cs**: Retrieves hold, detects expiration

**GetInventory/**
- **GetInventoryQuery.cs**: Query to fetch all inventory
- **GetInventoryQueryHandler.cs**: Retrieves from cache or DB

#### Mappings
- **MappingProfile.cs**: AutoMapper configuration for Entity ↔ DTO conversion

#### Interfaces
- **IUnitOfWork.cs**: Repository coordination interface
- **INotificationService.cs**: Abstraction for notifications

---

### 3. Infrastructure Layer (`src/Infrastructure/`)

**Purpose**: External integrations and technical implementations.

#### Persistence (`Persistence/`)
MongoDB integration:
- **MongoDbContext.cs**: Database context, collections setup
- **IRepository.cs**: Generic repository interface
- **BaseRepository.cs**: Base repository with common CRUD operations
- **HoldRepository.cs**: Hold-specific repository with custom queries
- **ProductRepository.cs**: Product-specific repository
- **UnitOfWork.cs**: Coordinates multiple repositories

#### Caching (`Caching/`)
Redis integration:
- **ICacheService.cs**: Caching abstraction
- **RedisCacheService.cs**: Redis implementation (get, set, delete with TTL)

#### Messaging (`Messaging/`)
RabbitMQ integration:
- **IEventPublisher.cs**: Event publishing abstraction
- **RabbitMqEventPublisher.cs**: RabbitMQ implementation
- **Events/** folder: Integration event classes (HoldCreatedEvent, etc.)

#### Initialization (`Initialization/`)
Startup data seeding:
- **DatabaseSeeder.cs**: Orchestrates seeding process
- **SeedData.cs**: Contains seed data for 5+ products

#### Background Services (`BackgroundServices/`)
Long-running background tasks:
- **HoldExpirationService.cs**: Periodically detects and expires old holds

#### Configuration (`Configuration/`)
Settings and options:
- **MongoDbSettings.cs**: MongoDB connection configuration
- **RedisSettings.cs**: Redis configuration
- **RabbitMqSettings.cs**: RabbitMQ broker settings
- **AppSettings.cs**: General application settings

---

### 4. Api Layer (`src/Api/`)

**Purpose**: HTTP endpoints and request/response handling.

#### Controllers
REST API endpoints:
- **HoldsController.cs**:
  - `POST /api/holds` - Create hold
  - `GET /api/holds/{id}` - Get hold details
  - `DELETE /api/holds/{id}` - Release hold

- **InventoryController.cs**:
  - `GET /api/inventory` - Get current inventory

#### Middleware
Cross-cutting concerns:
- **ExceptionHandlingMiddleware.cs**: Catches exceptions, returns proper HTTP status codes
- **LoggingMiddleware.cs**: Logs incoming requests and outgoing responses

#### Extensions
Dependency injection configuration:
- **ServiceCollectionExtensions.cs**: Registers all services
- **ApplicationBuilderExtensions.cs**: Configures pipeline middleware

#### Swagger/OpenAPI Documentation
- **Swagger UI**: Interactive API documentation at `/swagger`
- **OpenAPI Specification**: Machine-readable API schema at `/swagger/v1/swagger.json`
- **XML Comments**: Auto-generated from C# doc comments on controllers
- **Benefits**:
  - Auto-discoverable endpoints
  - Request/response examples
  - Try-it-out functionality
  - Client code generation

#### Program.cs
Application startup entry point

---

### 4.1 Swagger/OpenAPI Documentation

**Integration**: Swagger/OpenAPI 3.0 specification for automatic API documentation

#### Configuration
```
In Program.cs:
- AddSwaggerGen() - Generates OpenAPI specification
- UseSwagger() - Serves swagger.json at /swagger/v1/swagger.json
- UseSwaggerUI() - Serves interactive UI at /swagger
```

#### Features
- **Automatic Endpoint Discovery**: Swagger scans controllers and actions
- **Request/Response Schemas**: DTOs are automatically documented with examples
- **Try-It-Out**: Users can test endpoints directly from the UI
- **Authentication Schemes**: Can document API key or JWT requirements (future)
- **XML Documentation**: Comments on controllers and methods are included
- **OpenAPI Export**: Full specification available for code generation

#### XML Comments Example
```csharp
/// <summary>
/// Creates a new hold for inventory items
/// </summary>
/// <param name="request">Hold creation request with items and quantities</param>
/// <returns>Created hold with details</returns>
/// <response code="201">Hold created successfully</response>
/// <response code="400">Invalid request data</response>
/// <response code="409">Insufficient inventory</response>
[HttpPost]
public async Task<ActionResult<HoldResponse>> CreateHold(
    [FromBody] CreateHoldRequest request)
{
    // Implementation
}
```

#### Access Points
| Endpoint | Purpose |
|----------|---------|
| `GET http://localhost:5000/swagger` | Interactive Swagger UI |
| `GET http://localhost:5000/swagger/v1/swagger.json` | OpenAPI JSON specification |
| `GET http://localhost:5000/swagger/v1/swagger.yaml` | OpenAPI YAML specification (if configured) |

#### Integration Event Documentation
```
Events are documented as:
- Event name: HoldCreated, HoldReleased, HoldExpired
- Payload schema in message types section
- Routing keys and exchange information
```

---

### 5. Shared Layer (`src/Shared/`)

**Purpose**: Cross-cutting abstractions and utilities.

#### Abstractions (`Abstractions/`)
Base interfaces for patterns:
- **IDomainEvent.cs**: Base interface for domain events
- **ICommand.cs**: Base interface for commands
- **IQuery.cs**: Base interface for queries
- **ICommandHandler.cs**: Base handler for commands
- **IQueryHandler.cs**: Base handler for queries

#### Utilities (`Utilities/`)
Helper functions:
- **IdGenerator.cs**: Generates unique IDs (GUID, UUID)
- **DateTimeProvider.cs**: Provides current time (testable)

#### Constants (`Constants/`)
Shared constants:
- **ApiRoutes.cs**: API route constants
- **ErrorMessages.cs**: Error message templates

---

## Test Structure (`tests/`)

### Unit Tests (`Inventory.Tests.Unit/`)
Fast tests without external dependencies:
- **Domain/**: Entity logic, business rules
- **Application/**: Command/Query handlers, services

### Integration Tests (`Inventory.Tests.Integration/`)
Tests with external dependencies:
- **Api/**: Controller integration tests
- **Infrastructure/**: Repository, cache, messaging tests

### Concurrency Tests (`Inventory.Tests.Concurrency/`)
Tests for concurrent scenarios:
- Multiple simultaneous hold creations
- Race conditions between release and expiration

---

## Root Files

| File | Purpose |
|------|---------|
| `docker-compose.yml` | Local development: MongoDB, Redis, RabbitMQ |
| `Dockerfile` | Application containerization |
| `.gitignore` | Git exclusions |
| `Inventory.csproj` | Project file and dependencies |
| `Program.cs` | Application entry point |
| `appsettings.json` | Default configuration |
| `appsettings.Development.json` | Development-specific configuration |
| `README.md` | Project documentation |
| `swagger.json` | OpenAPI schema (auto-generated at `/swagger/v1/swagger.json`) |
---

## Data Flow Example: Create Hold

```
1. Client sends HTTP POST /api/holds
   ↓
2. HoldsController receives request
   ↓
3. Validates input (FluentValidation)
   ↓
4. Creates CreateHoldCommand
   ↓
5. CreateHoldCommandHandler processes command
   ├─ Queries ProductRepository for availability
   ├─ Creates Hold entity with HoldItems
   ├─ Calls HoldRepository.Create()
   ├─ MongoDB atomic operation reserves inventory
   └─ Publishes HoldCreatedDomainEvent
   ↓
6. RabbitMqEventPublisher converts to integration event
   ↓
7. Publishes HoldCreatedEvent to RabbitMQ (async)
   ↓
8. RedisCacheService invalidates inventory cache
   ↓
9. Returns HTTP 201 with HoldResponse DTO
   ↓
10. Client receives response
```

---

## Dependency Direction

Clean Architecture enforces unidirectional dependency:

```
API Layer
   ↓
Application Layer
   ↓
Domain Layer

Infrastructure Layer ← Depends on (for repositories, cache, messaging)
                      ↑
                   Application & Domain
```

**Domain Layer** has NO external dependencies ✓  
**Application Layer** depends only on Domain ✓  
**Infrastructure & API** depend on Application and Domain ✓

---

## Key Principles

### ✅ SOLID Principles
- **S**ingle Responsibility: Each class has one reason to change
- **O**pen/Closed: Open for extension, closed for modification
- **L**iskov Substitution: Implementations are substitutable
- **I**nterface Segregation: Clients depend on specific interfaces
- **D**ependency Inversion: Depend on abstractions, not implementations

### ✅ DDD-light Implementation
- **Entities**: Product, Hold, HoldItem with business logic
- **Value Objects**: ProductId, HoldId, HoldStatus for type safety
- **Domain Events**: Published on important state changes
- **Domain Exceptions**: Business rule violations

### ✅ CQRS Pattern
- **Commands**: Modify state (CreateHold, ReleaseHold)
- **Queries**: Read state (GetInventory, GetHoldById)
- **Separation**: Different paths for reads vs. writes

### ✅ Clean Architecture
- **Independence**: Layers are independent and testable
- **Testability**: Mock dependencies easily
- **Maintainability**: Clear structure and responsibilities
- **Scalability**: Easy to add features

---

## Next Steps

1. Create folder structure in IDE
2. Generate template files for each class
3. Set up dependency injection in Program.cs
4. Implement domain entities and value objects
5. Create repositories and data access layer
6. Build application services and use cases
7. Implement API controllers
8. Add unit and integration tests

