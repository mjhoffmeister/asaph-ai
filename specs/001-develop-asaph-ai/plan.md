# Implementation Plan: Asaph.AI - AI-Powered Worship Service Planning

**Branch**: `001-develop-asaph-ai` | **Date**: 2025-10-10 | **Spec**: [spec.md](spec.md)
**Input**: Feature specification from `/specs/001-develop-asaph-ai/spec.md`

**Note**: This template is filled in by the `/speckit.plan` command. See `.specify/templates/commands/plan.md` for the execution workflow.

## Summary

Asaph.AI is a chat-first, AI-powered worship service planning application that enables song directors to create well-balanced worship services through natural conversation. The entire user experience is delivered through a conversational AI interface powered by Microsoft Agent Framework for multi-agent orchestration. Users interact exclusively via chat to plan services, request songs, and manage the song index—no traditional forms or admin panels. The architecture follows Clean Architecture principles with .NET 10 preview and C# 14, using Azure Cosmos NoSQL for data persistence, Azure Managed Redis (Balanced B0, 0.5GB) for conversation memory, ASP.NET Core 10 Web API for the backend, and Blazor Hybrid (.NET MAUI) for the chat UI. The API is hosted on Azure App Service (MVP), and the Blazor Hybrid chat interface is deployed as a web application initially, with future iOS and Android deployments using the same codebase and API backend.

## Technical Context

**Language/Version**: C# 14 / .NET 10 preview  
**Primary Dependencies**: 
- ASP.NET Core 10 (preview) - Web API framework
- Microsoft Agent Framework (preview) - AI orchestration and conversational agents
- Azure Cosmos DB SDK - NoSQL database for entities (songs, service plans, users)
- Azure Managed Redis (StackExchange.Redis) - Memory module for conversation state and caching
- Blazor Hybrid (.NET MAUI) - Cross-platform UI framework
- FluentResults - Domain validation pattern
- Serilog - Structured logging
- Polly - Resilience and transient fault handling
- Microsoft.Extensions.AI - AI abstractions for Agent Framework
- Azure Identity - Authentication with Azure services
- Swashbuckle.AspNetCore - OpenAPI/Swagger documentation

**Storage**: 
- Primary: Azure Cosmos NoSQL (service plans, songs, users, song requests, system configuration)
- Memory/Cache: Azure Managed Redis (conversation state, agent memory, session data)

**Testing**: xUnit + Moq + FluentAssertions  
**Target Platform**: 
- MVP: Web (Blazor Hybrid hosted in browser via MAUI)
- Future: iOS 15+ and Android 13+ (same Blazor Hybrid codebase, same API backend)

**Project Type**: Web application with Clean Architecture (separated API and Blazor Hybrid UI)

**Hosting**: 
- API: Azure App Service (Windows, Basic B1 tier, dedicated instance for API backend)
- UI: Azure App Service (Windows, Basic B1 tier, dedicated instance for Blazor Hybrid web)
- Blazor Hybrid: Same codebase deployed as web (MVP) and future mobile via App Store/Google Play
- Future: Azure Container Apps (for containerization, auto-scaling, and multi-region deployment)  
**Performance Goals**: 
- Chat response time: <2 seconds for 95% of interactions
- AI suggestions generation: <5 seconds
- Database queries: <200ms p95
- Concurrent users: 2-3 typical, up to 10 peak without degradation (Basic B1 limit)

**Constraints**: 
- Must support offline conversation history review (read-only)
- Agent Framework preview features may have limited stability
- Azure Cosmos partition strategy must support multi-tenant scenarios (future expansion)
- Redis memory module must handle conversation context for multi-turn planning sessions
- .NET 10 preview may require manual configuration on Azure App Service Basic tier
- CORS configuration required for Blazor Hybrid to communicate with API
- API must expose OpenAPI spec for contract validation and documentation
- Blazor Hybrid WebView requires HTTPS for API calls in production

**Scale/Scope**: 
- Initial: 1 church, 10 total users, 2-3 concurrent users peak
- Song index: 500-1,000 songs
- Planning sessions: 2-3 active sessions concurrently (typical: 1)
- Conversation history: retain last 30 days in hot storage

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

### I. Code Elegance ✅
- [ ] Domain models use DDD principles (aggregates, entities, value objects)
- [ ] SOLID principles applied to architecture
- [ ] Language idioms leveraged (LINQ, pattern matching, records for value objects)
- [ ] Immutability preferred (readonly, init-only properties)

### II. Quality Excellence ✅
- [ ] Static analysis configured (Roslyn analyzers, StyleCop)
- [ ] EditorConfig present for consistent formatting
- [ ] XML documentation required for public APIs
- [ ] FluentResults used for domain validation
- [ ] Target: 80%+ code coverage for new features

### III. Testing Standards ✅ (NON-NEGOTIABLE)
- [ ] TDD workflow planned: Write test → Fail → Implement → Pass → Refactor
- [ ] Unit tests planned for domain entities and use cases
- [ ] Integration tests planned for repositories and external services
- [ ] Contract tests planned for API endpoints
- [ ] Test framework: xUnit + Moq + FluentAssertions

### IV. User Experience ✅
- [ ] User stories are independently testable (vertical slices)
- [ ] User stories prioritized (P1, P2, P3) for MVP delivery
- [ ] Acceptance criteria in Given-When-Then format
- [ ] Performance budgets defined (e.g., <200ms p95)
- [ ] Error messages designed to be user-actionable

### V. Resiliency ✅
- [ ] Retry logic with exponential backoff for external calls
- [ ] Circuit breaker pattern for remote dependencies
- [ ] Health check endpoints planned
- [ ] Structured logging with correlation IDs (Serilog)
- [ ] Timeout policies defined for all operations
- [ ] Observability strategy: logs + metrics + tracing

## Project Structure

### Documentation (this feature)

```
specs/001-develop-asaph-ai/
├── plan.md              # This file (/speckit.plan command output)
├── research.md          # Phase 0 output (/speckit.plan command)
├── data-model.md        # Phase 1 output (/speckit.plan command)
├── quickstart.md        # Phase 1 output (/speckit.plan command)
├── contracts/           # Phase 1 output (/speckit.plan command)
│   ├── planning-api.yml      # OpenAPI spec for planning endpoints
│   ├── admin-api.yml          # OpenAPI spec for admin endpoints
│   └── auth-api.yml           # OpenAPI spec for authentication endpoints
├── checklists/
│   └── requirements.md  # Specification quality checklist
└── tasks.md             # Phase 2 output (/speckit.tasks command - NOT created by /speckit.plan)
```

### Source Code (repository root)

```
src/Asaph.AI/
├── Asaph.AI.sln
├── Asaph.AI.Api/                                     # ASP.NET Core Web API
│   ├── Asaph.AI.Api.csproj
│   ├── Program.cs                                     # Minimal API or Controller setup
│   ├── appsettings.json / appsettings.Development.json
│   ├── Controllers/                                   # API Controllers (if using MVC)
│   │   ├── PlanningController.cs                      # Planning endpoints
│   │   ├── SongsController.cs                         # Song management
│   │   ├── AdminController.cs                         # Admin operations
│   │   └── AuthController.cs                          # Authentication
│   ├── Presenters/                                    # Boundary implementations (API-specific)
│   │   ├── StartPlanningSession/
│   │   │   └── StartPlanningSessionPresenter.cs
│   │   ├── ProcessChatMessage/
│   │   │   └── ProcessChatMessagePresenter.cs
│   │   └── [other presenters]
│   ├── Middleware/                                    # Custom middleware
│   │   ├── ExceptionHandlingMiddleware.cs
│   │   └── CorrelationIdMiddleware.cs
│   └── Extensions/
│       └── ServiceCollectionExtensions.cs             # API-specific DI registration
├── Asaph.AI.Web.MAUI/                                # Blazor Hybrid MAUI app (Chat Interface)
│   ├── Asaph.AI.Web.MAUI.csproj
│   ├── MauiProgram.cs                                 # App entry point
│   ├── App.xaml / App.xaml.cs
│   ├── MainPage.xaml / MainPage.xaml.cs
│   ├── Pages/                                         # Blazor pages
│   │   ├── Chat.razor                                 # Main chat interface (primary UI)
│   │   └── Login.razor                                # Authentication
│   ├── Components/                                    # Reusable Blazor components
│   │   ├── ChatMessage.razor                          # Individual message bubble
│   │   ├── ChatInput.razor                            # Message input with send button
│   │   ├── ConversationHeader.razor                   # Session info (date, status)
│   │   ├── SuggestionChips.razor                      # Quick action chips (e.g., "Add Amazing Grace in G")
│   │   ├── ServicePlanPreview.razor                   # Inline preview of current plan
│   │   └── TypingIndicator.razor                      # AI "thinking" animation
│   ├── Services/                                      # UI-specific services
│   │   ├── ApiClient.cs                               # HTTP client wrapper for API calls
│   │   ├── ChatStateService.cs                        # Client-side conversation state
│   │   └── AuthStateProvider.cs                       # Authentication state
│   ├── wwwroot/                                       # Static assets
│   │   ├── index.html
│   │   ├── css/
│   │   │   └── chat.css                               # Chat-specific styling
│   │   └── js/
│   ├── Platforms/                                     # Platform-specific code
│   │   ├── Android/                                   # Android manifest, MainActivity
│   │   ├── iOS/                                       # iOS Info.plist, AppDelegate
│   │   ├── Windows/                                   # Windows app manifest
│   │   └── MacCatalyst/                               # Mac configuration
│   └── _Imports.razor
├── Asaph.AI.Core/                                    # Domain + Application layers
│   ├── Asaph.AI.Core.csproj
│   ├── Domain/                                        # DDD entities and value objects
│   │   ├── ServicePlanAggregate/                      # Service plan aggregate root
│   │   │   ├── ServicePlan.cs                         # Entity
│   │   │   ├── ServicePlanId.cs                       # Value object
│   │   │   ├── ServiceDate.cs                         # Value object
│   │   │   ├── PlanStatus.cs                          # Value object/enum
│   │   │   └── SongSelection.cs                       # Value object (song + position)
│   │   ├── SongAggregate/                             # Song aggregate root
│   │   │   ├── Song.cs                                # Entity
│   │   │   ├── SongId.cs                              # Value object
│   │   │   ├── SongKey.cs                             # Value object
│   │   │   ├── CongregationFamiliarity.cs             # Value object/enum
│   │   │   └── SongUsageHistory.cs                    # Value object
│   │   ├── UserAggregate/                             # User aggregate root
│   │   │   ├── User.cs                                # Entity
│   │   │   ├── UserId.cs                              # Value object
│   │   │   ├── EmailAddress.cs                        # Value object
│   │   │   └── UserRole.cs                            # Value object/enum
│   │   └── SongRequestAggregate/                      # Song request aggregate root
│   │       ├── SongRequest.cs                         # Entity
│   │       ├── SongRequestId.cs                       # Value object
│   │       └── RequestStatus.cs                       # Value object/enum
│   ├── ExternalInterfaces/                            # Repository and service contracts
│   │   ├── IServicePlanRepository.cs
│   │   ├── ISongRepository.cs
│   │   ├── IUserRepository.cs
│   │   ├── ISongRequestRepository.cs
│   │   ├── ISystemConfigurationRepository.cs
│   │   ├── IAgentOrchestrationService.cs              # Agent Framework wrapper
│   │   ├── IConversationMemoryService.cs              # Redis memory abstraction
│   │   └── IEmailService.cs
│   └── UseCases/                                      # Application use cases
│       ├── IUseCaseInteractor.cs                      # Base interface
│       ├── StartPlanningSession/                      # User Story 1
│       │   ├── StartPlanningSessionRequest.cs
│       │   ├── StartPlanningSessionResponse.cs
│       │   ├── IStartPlanningSessionBoundary.cs
│       │   └── StartPlanningSessionInteractor.cs
│       ├── ProcessChatMessage/                        # Conversation processing
│       │   ├── ProcessChatMessageRequest.cs
│       │   ├── ProcessChatMessageResponse.cs
│       │   ├── IProcessChatMessageBoundary.cs
│       │   └── ProcessChatMessageInteractor.cs
│       ├── FinalizePlan/                              # User Story 2
│       │   ├── FinalizePlanRequest.cs
│       │   ├── FinalizePlanResponse.cs
│       │   ├── IFinalizePlanBoundary.cs
│       │   └── FinalizePlanInteractor.cs
│       ├── SendPlanEmail/
│       │   ├── SendPlanEmailRequest.cs
│       │   ├── SendPlanEmailResponse.cs
│       │   ├── ISendPlanEmailBoundary.cs
│       │   └── SendPlanEmailInteractor.cs
│       ├── RequestSongAddition/                       # User Story 3
│       │   ├── RequestSongAdditionRequest.cs
│       │   ├── RequestSongAdditionResponse.cs
│       │   ├── IRequestSongAdditionBoundary.cs
│       │   └── RequestSongAdditionInteractor.cs
│       ├── ApproveSongRequest/                        # User Story 5
│       │   ├── ApproveSongRequestRequest.cs
│       │   ├── ApproveSongRequestResponse.cs
│       │   ├── IApproveSongRequestBoundary.cs
│       │   └── ApproveSongRequestInteractor.cs
│       └── AuthenticateUser/                          # User Story 6
│           ├── AuthenticateUserRequest.cs
│           ├── AuthenticateUserResponse.cs
│           ├── IAuthenticateUserBoundary.cs
│           └── AuthenticateUserInteractor.cs
├── Asaph.AI.Core.UnitTests/                          # Domain and Application tests
│   ├── Asaph.AI.Core.UnitTests.csproj
│   ├── Domain/
│   │   ├── ServicePlanAggregate/
│   │   ├── SongAggregate/
│   │   ├── UserAggregate/
│   │   └── SongRequestAggregate/
│   └── UseCases/
│       ├── StartPlanningSessionInteractorTests.cs
│       ├── ProcessChatMessageInteractorTests.cs
│       └── [other use case tests]
├── Asaph.AI.Infrastructure.CosmosDB/                 # Cosmos DB implementation
│   ├── Asaph.AI.Infrastructure.CosmosDB.csproj
│   ├── Repositories/
│   │   ├── ServicePlanRepository.cs
│   │   ├── SongRepository.cs
│   │   ├── UserRepository.cs
│   │   └── [other repositories]
│   └── Configuration/
│       └── CosmosDbSettings.cs
├── Asaph.AI.Infrastructure.AgentFramework/           # AI Agent orchestration
│   ├── Asaph.AI.Infrastructure.AgentFramework.csproj
│   ├── Agents/
│   │   ├── PlanningAgent.cs                           # Main planning agent
│   │   ├── SongSuggestionAgent.cs                     # Song recommendation
│   │   └── ValidationAgent.cs                         # Best practices validation
│   ├── Services/
│   │   └── AgentOrchestrationService.cs
│   └── Configuration/
│       ├── AgentDefinitions/                          # YAML/JSON agent configs
│       │   ├── planning-agent.yml
│       │   ├── song-suggestion-agent.yml
│       │   └── validation-agent.yml
│       └── AgentSettings.cs
├── Asaph.AI.Infrastructure.Redis/                    # Redis memory module
│   ├── Asaph.AI.Infrastructure.Redis.csproj
│   ├── Services/
│   │   └── RedisConversationMemoryService.cs
│   └── Configuration/
│       └── RedisSettings.cs
├── Asaph.AI.Infrastructure.Email/                    # Email sending
│   ├── Asaph.AI.Infrastructure.Email.csproj
│   └── Services/
│       └── SmtpEmailService.cs
├── Asaph.AI.Infrastructure.IntegrationTests/
│   ├── Asaph.AI.Infrastructure.IntegrationTests.csproj
│   ├── CosmosDB/
│   ├── Redis/
│   └── AgentFramework/
├── Asaph.AI.Bootstrapper/                            # Dependency injection
│   ├── Asaph.AI.Bootstrapper.csproj
│   └── ServiceCollectionExtensions.cs                 # DI registration for Core + Infrastructure
└── README.md

```

**Structure Decision**: Chat-first web application with Clean Architecture and separated API/UI. ASP.NET Core 10 Web API hosts all business logic and infrastructure concerns (Agent Framework, Cosmos, Redis). Blazor Hybrid (.NET MAUI) provides a conversational UI where all interactions happen through chat—no traditional forms, buttons, or admin panels. Users accomplish all tasks (planning services, requesting songs, approving requests, managing configuration) through natural language conversation with AI agents. Core (Domain + Application) contains business logic and is platform-agnostic. Infrastructure layer is split by external concern (Cosmos, Redis, Agent Framework, Email). API project contains controllers and presenters that implement use case boundaries, returning chat-optimized responses (messages, suggestions, previews). Blazor Hybrid MAUI project contains only the chat interface components and an HTTP client service to call the API. The Bootstrapper wires Core + Infrastructure dependencies for the API. For MVP, Blazor Hybrid runs as a web app (hosted in browser via MAUI BlazorWebView). The same MAUI project will later be deployed to iOS/Android app stores with zero code changes—the chat interface works identically across all platforms, calling the same API backend. This chat-first architecture eliminates UI complexity, reduces development time, and provides a modern, AI-native user experience.

## Complexity Tracking

*No constitutional violations - all principles satisfied by design*

## Dependencies Analysis

### External Dependencies
1. **Microsoft Agent Framework (preview)** - `Microsoft.Extensions.AI.AgentFramework` (v10.0.0-preview)
   - Risk: Preview package, may have breaking changes
   - Mitigation: Pin to specific version, monitor release notes, implement abstraction layer (`IAgentOrchestrationService`)
   - Critical for: AI orchestration, conversational planning
   
2. **Azure Cosmos DB SDK** - `Microsoft.Azure.Cosmos` (v3.x)
   - Risk: Network latency, throttling (429 errors)
   - Mitigation: Polly retry policies, partition key optimization, monitor RU consumption
   - Critical for: Data persistence
   
3. **Azure Managed Redis (StackExchange.Redis)** - `StackExchange.Redis` (v2.x)
   - Risk: Connection failures, memory limits
   - Mitigation: Connection pooling, TTL on keys (30 days), circuit breaker pattern, Balanced B0 tier (0.5GB) sufficient for single-session conversation state
   - Critical for: Conversation memory, session state
   
4. **Azure Identity** - `Azure.Identity` (v1.x)
   - Risk: Token expiration, permissions issues
   - Mitigation: Automatic token refresh, fallback credentials, structured logging
   - Critical for: Azure service authentication
   
5. **ASP.NET Core** - `Microsoft.AspNetCore.App` (v10.0.0-preview)
   - Risk: Preview features may have bugs, breaking changes
   - Mitigation: Pin to specific version, test thoroughly, use stable APIs where possible
   - Critical for: API hosting, request handling, middleware pipeline
   
6. **Blazor Hybrid (.NET MAUI)** - `Microsoft.Maui.Controls` (v10.0.0-preview)
   - Risk: Platform-specific bugs, WebView compatibility, web deployment complexity
   - Mitigation: Test on all platforms early, use graceful degradation, leverage MAUI Blazor web templates
   - Critical for: UI rendering across web and mobile

### Internal Dependencies
- **Asaph.AI.Core** → No external dependencies (pure domain logic)
- **Asaph.AI.Infrastructure.*** → Depends on Core (repository contracts)
- **Asaph.AI.Bootstrapper** → Depends on Core + All Infrastructure projects
- **Asaph.AI.Api** → Depends on Core + Bootstrapper (hosts business logic)
- **Asaph.AI.Web.MAUI** → No dependency on Core/Infrastructure (pure UI, calls API via HTTP)

### Dependency Resolution Strategy
- Use `Directory.Build.props` for centralized package versions
- Pin preview packages to specific versions to avoid breaking changes
- Use `Microsoft.Extensions.DependencyInjection` for IoC
- Implement health checks for all external services (Cosmos, Redis, Azure OpenAI)

---

## Phase Breakdown

### Phase 0: Research & Validation ✅ COMPLETE

**Goal**: Validate technology choices and integration patterns

**Deliverables**:
- ✅ `research.md` documenting Agent Framework integration, Cosmos partitioning, Redis memory patterns, MAUI deployment

**Key Questions Resolved**:
- ✅ How to integrate Microsoft Agent Framework (preview) for multi-agent orchestration?
- ✅ What partition key strategy for Cosmos DB multi-tenant scenarios?
- ✅ How to use Redis as Agent Framework memory module?
- ✅ What deployment path for Blazor Hybrid targeting web + future mobile?

**Validation Criteria**:
- ✅ Agent Framework declarative YAML agent definitions documented
- ✅ Redis memory service pattern validated (conversation state, TTL strategy)
- ✅ Cosmos partition strategy (`churchId`) documented for tenant isolation
- ✅ MAUI Blazor Hybrid web-first deployment confirmed

---

### Phase 1: Design Artifacts ✅ COMPLETE

**Goal**: Create detailed design documents and API contracts

**Deliverables**:
- ✅ `data-model.md` - Complete entity schemas, value objects, aggregates, Redis schema
- ✅ `contracts/planning-api.yml` - OpenAPI spec for planning endpoints (start session, chat, finalize)
- ✅ `contracts/admin-api.yml` - OpenAPI spec for admin operations (song management, configuration, users)
- ✅ `contracts/auth-api.yml` - OpenAPI spec for authentication (login, refresh, user profile)
- ✅ `quickstart.md` - Developer setup guide with prerequisites, local services, database seeding
- ✅ Agent context updated (`CLAUDE.md` created with C# 14/.NET 10 context)

**Design Decisions Documented**:
- ✅ Domain entities: ServicePlan, Song, User, SongRequest, SystemConfiguration
- ✅ Value objects: EmailAddress, SongTitle, MusicalKey, Tempo, SongSlot
- ✅ Cosmos document schemas with `churchId` partition key
- ✅ Redis memory schema: conversation sessions, metadata, agent context
- ✅ API contracts with authentication (JWT Bearer), error responses, role-based authorization

**Validation Criteria**:
- ✅ All aggregates have clear boundaries and invariants
- ✅ OpenAPI specs include request/response schemas, error codes, authentication
- ✅ Quickstart guide covers local development setup (Docker, user secrets, database seeding)
- ✅ Data model supports all 6 user stories and 27 functional requirements

---

### Phase 2: Scaffolding & Foundation (NEXT)

**Goal**: Create solution structure, configure build, establish testing framework

**Tasks** (see `tasks.md` for detailed breakdown - created by `/speckit.tasks`):

1. **Solution Setup**
   - Create solution file
   - Configure `Directory.Build.props` with:
     - C# 14 language version
     - Nullable reference types enabled
     - Treat warnings as errors
     - Centralized package version management
   - Configure `Directory.Build.targets` for test coverage enforcement (80% minimum)
   - Pin .NET 10 SDK version in `global.json`
   - Create `.editorconfig` for consistent C# formatting (spaces, braces, newlines)
   - Add Roslyn static analyzers (StyleCop, Code Analysis)

2. **Core Project Setup**
   - Create `Asaph.AI.Core` class library (.NET 10)
   - Add packages: FluentResults, Microsoft.Extensions.Logging.Abstractions
   - Create folder structure: `Domain/`, `ExternalInterfaces/`, `UseCases/`
   - Create base interfaces:
     - `IUseCaseInteractor<TRequest, TResponse>` with async execution pattern
     - `IAggregateRoot` marker interface
   - Create base classes:
     - `Entity` with identity and equality comparison
     - Support for DDD aggregate patterns

3. **Test Project Setup**
   - Create `Asaph.AI.Core.UnitTests` (xUnit, .NET 10)
   - Add testing packages:
     - xUnit framework and runner
     - Moq for mocking
     - FluentAssertions for readable assertions
     - Coverlet for code coverage
     - Serilog.Sinks.XUnit for test logging
   - Add project reference to Core
   - Create test folder structure mirroring Core (Domain/, UseCases/)
   - Configure parallel test execution

4. **Infrastructure Projects Setup**
   - Create `Asaph.AI.Infrastructure.CosmosDB` (.NET 10)
     - Add packages: Microsoft.Azure.Cosmos, DI abstractions
     - Reference Core project
   - Create `Asaph.AI.Infrastructure.Redis` (.NET 10)
     - Add packages: StackExchange.Redis, caching extensions
     - Reference Core project
   - Create `Asaph.AI.Infrastructure.AgentFramework` (.NET 10)
     - Add packages: Microsoft Agent Framework (preview), Azure.AI.OpenAI
     - Reference Core project
   - Create `Asaph.AI.Infrastructure.Email` (.NET 10)
     - Add packages: MailKit, MimeKit, Polly
     - Reference Core project
   - Create `Asaph.AI.Infrastructure.IntegrationTests` (xUnit, .NET 10)
     - Add packages: Testcontainers (Cosmos, Redis)
     - Reference all infrastructure projects

5. **Bootstrapper Project**
   - Create `Asaph.AI.Bootstrapper` class library
   - Add `ServiceCollectionExtensions.cs` with registration methods
   - Configure DI for: repositories, services, use case interactors

6. **API Project**
   - Create `Asaph.AI.Api` ASP.NET Core Web API (.NET 10, with controllers)
   - Add packages:
     - Swashbuckle (OpenAPI/Swagger)
     - Serilog with Application Insights sink
     - JWT Bearer authentication
     - Microsoft.Identity.Web (Entra ID)
     - Polly HTTP extensions
   - Add project references: Core, Bootstrapper
   - Configure `Program.cs`:
     - Serilog with structured logging and correlation IDs
     - CORS policy for Blazor Hybrid (localhost + production domains)
     - JWT Bearer authentication with Entra ID
     - Health checks (Cosmos, Redis, Agent Framework)
     - Swagger/OpenAPI with JWT security scheme
   - Create controller structure (empty shells): Planning, Songs, Admin, Auth
   - Create presenter folder structure (boundary implementations)
   - Create middleware:
     - Exception handling (global, returns ProblemDetails)
     - Correlation ID tracking (X-Correlation-ID header)
   - Create `appsettings.json` with configuration sections:
     - Cosmos (connection, database, containers)
     - Redis (connection string)
     - Azure OpenAI (endpoint, key, deployment)
     - SMTP (host, port, credentials)
     - Entra ID (tenant, client, audience)

7. **Blazor Hybrid MAUI Project**
   - Create `Asaph.AI.Web.MAUI` Blazor Hybrid MAUI project (.NET 10)
   - Add packages:
     - HttpClient extensions
     - Components.Authorization
     - Polly HTTP extensions
   - Configure `MauiProgram.cs`:
     - Register HttpClient with API base address (configurable: dev vs prod)
     - Register services: ApiClient, AuthStateProvider, ChatStateService
     - Add Polly retry policies for transient errors
   - Create folder structure:
     - `Pages/`: Chat.razor (primary), Login.razor
     - `Components/`: ChatMessage, ChatInput, ConversationHeader, SuggestionChips, ServicePlanPreview, TypingIndicator
     - `Services/`: ApiClient, ChatStateService, AuthStateProvider
     - `Models/`: API response DTOs
   - Create `_Imports.razor` with common namespaces (Authorization, Routing, Components, Services, Models)
   - Configure platform targets (.csproj):
     - Multi-platform: Android, iOS, Mac Catalyst, Windows
     - MVP: Build web-only initially (BlazorWebView)
   - Create `wwwroot/css/chat.css`:
     - Mobile-first responsive design
     - Chat bubble styling (user vs AI differentiation)
     - Suggestion chips (pill-shaped, hover states)
     - Typing indicator animation
     - Accessibility (high contrast, focus indicators)

**Exit Criteria**:
- Solution builds without errors
- Static analysis passes (no warnings)
- Unit test project runs (even if empty)
- EditorConfig enforces formatting rules
- API project serves Swagger UI at `/swagger`
- Blazor Hybrid MAUI project runs locally in web mode and calls API health endpoint

**Estimated Duration**: 4-6 days

---

### Phase 3: Domain & Application Layer (Core)

**Goal**: Implement domain entities, value objects, and use case interactors (TDD)

**Key Deliverables**:
- **Domain aggregates** (see data-model.md for complete schemas):
  - `ServicePlan`: Service planning session aggregate root
  - `Song`: Song catalog aggregate root
  - `User`: User identity and role aggregate root
  - `SongRequest`: Song addition request workflow
- **Value objects** (immutable with validation):
  - `EmailAddress`: Email format validation
  - `SongTitle`: Title constraints and validation
  - `MusicalKey`: Musical key enumeration and validation
  - `Tempo`: Tempo categorization
  - `ServiceDate`: Date validation for service planning
  - `SongSlot`: Song positioning within service plan
- **Use case interactors** (implementing all user stories):
  - Planning session management (start, process messages)
  - Service plan finalization and delivery
  - Song request workflow (request, approve)
  - Authentication and authorization
  - Song suggestion queries
- **Comprehensive unit tests** covering:
  - Value object validation rules
  - Aggregate business invariants
  - Use case logic with mocked dependencies

**TDD Workflow**:
1. Write failing test for domain invariant (e.g., `ServicePlan_ShouldRequireThreeSongs_WhenApproving`)
2. Implement domain logic in entity to make test pass
3. Refactor for elegance (DRY, SOLID, immutability)
4. Repeat for all domain behaviors

**Example Use Cases to Implement**:
- `StartPlanningSessionInteractor` - User Story 1
- `ProcessChatMessageInteractor` - Conversation processing
- `FinalizePlanInteractor` - User Story 2
- `SendPlanEmailInteractor` - Email finalization
- `RequestSongAdditionInteractor` - User Story 3
- `ApproveSongRequestInteractor` - User Story 5
- `AuthenticateUserInteractor` - User Story 6

**Exit Criteria**:
- All domain aggregates implemented with invariants
- All value objects have validation (FluentResults)
- All use case interactors implemented with TDD
- 80%+ code coverage for Core project
- Zero static analysis warnings

**Estimated Duration**: 10-15 days

---

### Phase 4: Infrastructure Layer

**Goal**: Implement repository adapters, Agent Framework integration, Redis memory service

**Key Deliverables**:

1. **Cosmos DB Repositories** (`Asaph.AI.Infrastructure.CosmosDB`)
   - Implement repositories for all aggregates:
     - `ServicePlanRepository`: CRUD + query by date range
     - `SongRepository`: CRUD + query by type/tags + recently used filtering
     - `UserRepository`: CRUD + query by email/role
     - `SongRequestRepository`: CRUD + query by status
     - `SystemConfigurationRepository`: Key-value configuration storage
   - All methods async with CancellationToken support
   - Partition by `churchId` for tenant isolation
   - Create container initialization scripts
   - Create database seeding scripts:
     - 1 church entity
     - 2 users (Song Director, Grandmaster roles)
     - 50 songs (mix of hymns, choruses, bridge songs with various keys/tempos)

2. **Redis Memory Service** (`Asaph.AI.Infrastructure.Redis`)
   - Implement `RedisConversationMemoryService`:
     - Save/retrieve conversation messages
     - Manage session lifecycle (create, delete)
     - Retrieve conversation history with pagination
   - Connection pooling with singleton `ConnectionMultiplexer`
   - TTL management (30-day retention for all keys)
   - Key naming patterns:
     - Conversation messages (Redis List)
     - Session metadata (Redis Hash)
     - User sessions index (Redis Set)
     - Active session tracking (Redis Set with expiration)

3. **Agent Framework Integration** (`Asaph.AI.Infrastructure.AgentFramework`)
   - Implement `AgentOrchestrationService`:
     - Coordinate multiple agents for conversational planning
     - Process user messages and return AI responses with suggestions
     - Return structured responses (message, suggestions, inline content)
   - Implement specialized agents:
     - `PlanningAgent`: Main orchestrator (intent detection, conversation flow)
     - `SongSuggestionAgent`: Song recommendations (type, tempo, familiarity filtering)
     - `ValidationAgent`: Best practices enforcement (repetition window, tempo flow, balance)
   - Create YAML agent definitions:
     - Model configuration (GPT-4o, temperature, token limits)
     - Tool assignments per agent
     - Agent roles and descriptions
   - Add OpenTelemetry tracing:
     - Instrument agent calls with activities
     - Export traces to Application Insights

4. **Email Service** (`Asaph.AI.Infrastructure.Email`)
   - `SmtpEmailService` - Send service plan emails
   - HTML template rendering for service plans
   - Retry logic with Polly

5. **Integration Tests** (`Asaph.AI.Infrastructure.IntegrationTests`)
   - Cosmos DB repository tests (use emulator or test container)
   - Redis memory service tests (use test container)
   - Agent Framework orchestration tests (mock Azure OpenAI)

**Testing Strategy**:
- Use Azure Cosmos DB Emulator for local integration tests
- Use Testcontainers for Redis integration tests
- Mock Azure OpenAI service for Agent Framework tests

**Exit Criteria**:
- All repositories implemented with async operations
- Redis memory service handles conversation state correctly
- Agent Framework orchestrates multi-agent workflows
- Integration tests pass locally (90%+ pass rate)
- Polly policies applied to all external service calls
- Serilog structured logging with correlation IDs

**Estimated Duration**: 15-20 days

---

### Phase 5: Presentation Layer (API + Blazor Hybrid)

**Goal**: Implement ASP.NET Core API controllers and Blazor Hybrid MAUI UI

**Key Deliverables**:

1. **API Controllers** (`Asaph.AI.Api`)
   - `PlanningController` - Start session, send chat message, finalize plan (8 endpoints from planning-api.yml)
   - `SongsController` - List songs, get song details, request song (3 endpoints)
   - `AdminController` - Add/update/delete songs, manage users, configuration (6 endpoints from admin-api.yml)
   - `AuthController` - Login, refresh token, logout, get current user (4 endpoints from auth-api.yml)
   - All controllers return DTOs (not domain entities)
   - All endpoints validated against OpenAPI contracts

2. **API Presenters** (Boundary Implementations)
   - `StartPlanningSessionPresenter` - Map interactor output to chat message DTO
   - `ProcessChatMessagePresenter` - Return chat response DTO with AI message, suggestion chips, inline previews
   - `FinalizePlanPresenter` - Return finalized plan as chat message with confirmation
   - `ApproveSongRequestPresenter` - Return approval result as chat message
   - All presenters implement `IUseCaseBoundary<TResponse>` returning chat-optimized DTOs with:
     - `message` (string) - AI response text
     - `suggestions` (array) - Quick action chips (e.g., "Preview Plan", "Add Song")
     - `inlineContent` (object) - Rich preview data (service plan, song details, request status)

3. **Blazor Hybrid MAUI Pages** (`Asaph.AI.Web.MAUI`)
   - `Chat.razor` - Primary and only interface for all user interactions
     - Planning sessions: "Plan a service for November 3rd"
     - Song selection: "Add Amazing Grace in the key of G" (key is required for all songs)
     - Finalization: "Finalize this plan and send it to the office"
     - Song requests: "I want to request a new song called 'New Mercies'" (AI will ask for required key)
     - Approvals (Grandmaster): "Approve the request for New Mercies"
     - Configuration: "Change the church office email to office@newchurch.org"
     - Song management: "Remove 'Old Song' from the index"
   - `Login.razor` - Authentication (calls POST /auth/login)

4. **Blazor Components** (Chat-Focused)
   - `ChatMessage.razor` - Individual message bubble (user/assistant with timestamp)
   - `ChatInput.razor` - Text input with send button, voice input (future), emoji picker
   - `ConversationHeader.razor` - Session info (service date, plan status, user role)
   - `SuggestionChips.razor` - Quick action buttons suggested by AI (e.g., "Add this song", "Preview plan", "Finalize")
   - `ServicePlanPreview.razor` - Inline markdown/card view of current service plan in chat
   - `TypingIndicator.razor` - AI "thinking" animation (3 dots, pulsing)
   - `SongPreviewCard.razor` - Inline song details when AI mentions a song (title, required key(s), tempo, tags)
   - `ViolationAlert.razor` - Inline warning when best practices are violated (e.g., "This song was used 2 weeks ago")

5. **API Client Service** (`Asaph.AI.Web.MAUI/Services`)
   - `ApiClient.cs` - Typed HTTP client wrapper with retry policies
   - Primary method: `SendMessageAsync(sessionId, userMessage)` - returns AI response with suggestions
   - Methods: `StartSessionAsync()`, `GetConversationHistoryAsync()`, `LoginAsync()`, `GetCurrentUserAsync()`
   - Handles JWT token attachment to requests
   - Implements Polly retry for transient errors
   - Supports streaming responses (future: real-time AI text streaming)

6. **State Management**
   - `ChatStateService` - Client-side conversation state (message history, current session, typing indicator)
   - `AuthStateProvider` - User authentication state (stores JWT token, user role)

7. **MAUI Configuration**
   - `MauiProgram.cs` - DI registration, BlazorWebView setup
   - Platform-specific configurations (Android, iOS, Windows)
   - Configure BlazorWebView to point to API base URL
   - Deep linking for chat sessions (future: asaphai://session/{id})

**UI/UX Requirements** (Chat-First Design):
- **Single-Page Chat Interface**: All interactions happen in one continuous conversation
- **Message History**: Scrollable chat history with infinite scroll (load older messages)
- **Real-Time Updates**: AI responses appear immediately, no page reload
- **Typing Indicator**: Show when AI is "thinking" or generating a response
- **Suggestion Chips**: AI suggests quick actions as clickable buttons (e.g., "Preview Plan", "Add This Song")
- **Inline Previews**: Service plans, songs, and requests appear as rich cards within chat
- **Voice Input** (future): Microphone button for voice-to-text input
- **Error Handling**: Errors displayed as chat messages (e.g., "I couldn't add that song because it's not in the index. Would you like to request it?")
- **Loading States**: Show loading indicator for <2s, apologize if >2s ("This is taking longer than expected...")
- **Accessibility**: Screen reader support, keyboard navigation, high-contrast mode
- **Responsive Design**: Mobile-first (chat works on small screens), adapts to desktop

**Example Conversation Flows**:

**Planning a Service**:
```
User: Plan a service for November 3rd
AI: Great! I'll help you plan for November 3rd. Let's start with the opening hymn. What theme or feeling are you going for?
User: Something about grace
AI: Perfect! Here are some hymns about grace:
    - Amazing Grace (available in: G, A, F)
    - Grace Greater Than Our Sin (available in: D, E♭)
    - Marvelous Grace (available in: F, G)
    Which would you like to use? [Suggestion chips appear]
User: [Clicks "Amazing Grace in G"]
AI: Added "Amazing Grace" in key of G as the opening hymn. Now let's choose a chorus...
```

**Requesting a Song**:
```
User: I want to add a new song to the index
AI: I can help with that! What's the song title?
User: New Mercies
AI: Great! What key is "New Mercies" in? (You can specify multiple keys if available)
User: D and E
AI: Perfect! Is there anything else you'd like to add about this song?
User: It's a modern worship song
AI: Thanks! I've submitted a request for "New Mercies" (keys: D, E) and will notify the Grandmaster for approval. [Shows request card with status: Pending]
```

**Grandmaster Approval**:
```
AI: You have a new song request from Jane: "New Mercies" (keys: D, E). Would you like to approve it?
User: Yes, approve it
AI: What type of song is this? (Hymn, Chorus, or Bridge Song)
User: Chorus
AI: Perfect! I've approved "New Mercies" (Chorus, keys: D, E) and added it to the song index. [Shows song card]
```

**Exit Criteria**:
- All 6 user stories have working chat-based flows
- Chat interface supports multi-turn conversations via API calls
- All admin/management tasks accessible via chat (song requests, approvals, configuration)
- Authentication works with Entra ID (JWT tokens from API)
- API returns chat-optimized responses (messages + suggestion chips + inline previews)
- Blazor Hybrid successfully calls chat API endpoints (web mode)
- Chat interface works in web deployment (BlazorWebView in browser)
- Typing indicator shows during AI response generation
- Suggestion chips render and are clickable
- Inline previews (service plans, songs) render correctly in chat
- Platform folders (Android, iOS, Windows) are scaffolded for future deployment
- Chat UI passes accessibility checks (WCAG 2.1 Level AA)

**Estimated Duration**: 10-14 days (reduced from 12-18 due to simpler UI)

---

### Phase 6: End-to-End Testing & Deployment

**Goal**: Validate complete workflows, deploy to staging environment

**Key Deliverables**:

1. **End-to-End Tests**
   - User Story 1: Start planning session → select songs → finalize
   - User Story 2: Finalize plan → email sent → verify delivery
   - User Story 3: Request song → notify Grandmaster → approve → added to index
   - User Story 5: Multiple agent suggestions → verify AI recommendations
   - User Story 6: Login → verify role-based access

2. **Performance Testing**
   - Load test: 10 concurrent planning sessions (realistic peak)
   - Verify chat response <2s p95
   - Verify AI suggestions <5s p95
   - Verify database queries <200ms p95
   - Verify Basic B1 App Services handle load without degradation

3. **Deployment Artifacts**
   - Docker Compose for local full-stack testing (API + UI + Cosmos + Redis)
   - Terraform configuration for Azure infrastructure (2 App Services + Cosmos + Redis + Entra ID)
     - `main.tf` - Main Terraform configuration with Azure provider and resources
       - App Service Plan (Basic B1, Windows, .NET 10 support)
       - App Service #1: API backend (asaphai-api-{env})
       - App Service #2: Blazor Hybrid web UI (asaphai-web-{env})
       - Cosmos DB account with NoSQL API (serverless mode for cost optimization)
       - Azure Managed Redis (Balanced B0, 0.5GB - sufficient for single-session state)
       - Application Insights for monitoring
     - `variables.tf` - Input variables for environment-specific configuration
     - `outputs.tf` - Output values (API URL, Web UI URL, Cosmos endpoint, Redis connection string)
     - `terraform.tfvars` - Environment-specific values (dev, staging, production)
     - State stored in Azure Storage backend for team collaboration
   - CI/CD pipeline (GitHub Actions: terraform validate → terraform plan → build API + MAUI web → terraform apply → deploy API to App Service #1 → deploy UI to App Service #2)
   - Database migration scripts
   - CORS configuration on API App Service (allow Blazor Hybrid web App Service origin)
   - App Service configuration: .NET 10 runtime, environment variables, connection strings, managed identity
   - Future: Mobile deployment scripts (publish to App Store, Google Play)

4. **Documentation**
   - User manual (for Song Directors and Grandmasters)
   - Admin guide (for church IT administrators)
   - API documentation (Swagger/OpenAPI hosted)

**Testing Tools**:
- Playwright for E2E web UI tests
- K6 or JMeter for load testing
- Azure Monitor for production observability

**Exit Criteria**:
- All E2E tests pass (100% pass rate)
- Performance targets met (<2s chat, <5s AI, <200ms DB)
- Staging deployment successful to Azure:
  - API App Service accessible at https://asaphai-api-staging.azurewebsites.net
  - Web UI App Service accessible at https://asaphai-web-staging.azurewebsites.net
  - Both App Services using HTTPS with valid SSL certificates
- Blazor Hybrid web UI loads in <3s on 4G connection
- CORS configured correctly between App Services (no browser errors)
- API Swagger UI accessible at https://asaphai-api-staging.azurewebsites.net/swagger
- Zero critical bugs
- Documentation complete
- Platform-specific code (Android/iOS) scaffolded for future deployment

**Estimated Duration**: 12-15 days

---

## Milestones

| Milestone | Phase | Deliverable | Target Date | Dependencies |
|-----------|-------|-------------|-------------|--------------|
| **M0: Research Complete** | Phase 0 | research.md | ✅ 2025-10-10 | None |
| **M1: Design Complete** | Phase 1 | data-model.md, contracts/, quickstart.md | ✅ 2025-10-10 | M0 |
| **M2: Foundation Ready** | Phase 2 | Solution builds, API serves Swagger | 2025-10-18 | M1 |
| **M3: Core Complete** | Phase 3 | Domain + Use Cases + Tests | 2025-11-05 | M2 |
| **M4: Infrastructure Complete** | Phase 4 | Repositories + Agents + Redis | 2025-11-28 | M3 |
| **M5: API + UI Complete** | Phase 5 | Controllers + Blazor Hybrid Chat | 2025-12-15 | M4 |
| **M6: MVP Ready** | Phase 6 | E2E tests pass, App Service deployed | 2025-12-30 | M5 |

**Critical Path**: Phase 3 (Core) → Phase 4 (Infrastructure) → Phase 5 (UI)  
**Risk Buffer**: 5-7 days built into M6 for bug fixes and polish

---

## Risk Assessment

| Risk | Impact | Probability | Mitigation |
|------|--------|-------------|------------|
| Agent Framework preview breaking changes | High | Medium | Pin package version, monitor release notes, implement abstraction layer |
| Cosmos DB partition key design inefficiency | Medium | Low | Validate with sample queries in Phase 1, adjust before Phase 4 |
| Redis memory eviction under load | Medium | Medium | Set TTL on all keys, monitor memory usage, increase cache size if needed |
| CORS misconfiguration blocking API calls | High | Medium | Configure CORS in API startup, test from Blazor Hybrid origin, allow credentials |
| Azure OpenAI rate limiting (429 errors) | High | High | Implement retry with exponential backoff, use circuit breaker, monitor quota |
| Blazor Hybrid platform-specific bugs | Medium | Medium | Test on all platforms early (web, Android, iOS), use graceful degradation |
| App Service Basic tier limitations | Medium | Low | Basic B1 sufficient for 2-3 concurrent users, monitor CPU/memory, scale up to Standard S1 if usage increases beyond 5-10 concurrent users |
| Slow AI response times (>5s) | Medium | Medium | Optimize prompts, use streaming responses, cache common suggestions |
| Authentication complexity (Entra ID) | Low | Low | Use Microsoft.Identity libraries, follow quickstart tutorials |

**Top Risk**: Azure OpenAI rate limiting - must monitor token usage and implement robust retry policies with Polly.

---

## Success Criteria

### Technical Quality Gates
- ✅ All constitution principles validated (Elegance, Quality, Testing, UX, Resiliency)
- [ ] 80%+ code coverage (Core project)
- [ ] 90%+ integration test pass rate (Infrastructure projects)
- [ ] 100% E2E test pass rate (6 user stories)
- [ ] Zero static analysis warnings
- [ ] Zero critical security vulnerabilities (Snyk/Dependabot)

### Functional Requirements (from spec.md)
- [ ] FR-1.1: Service plan creation with date validation ✅
- [ ] FR-1.2: Song selection via conversational chat ✅
- [ ] FR-1.3: AI suggestions based on worship best practices ✅
- [ ] FR-2.1: Service plan finalization (3+ songs required) ✅
- [ ] FR-2.2: Email delivery to church office ✅
- [ ] FR-3.1: Song request submission by Song Director ✅
- [ ] FR-5.1: AI suggestions for song types (hymn, chorus, bridge) ✅
- [ ] FR-5.2: AI avoids repetition (4-week window) ✅
- [ ] FR-6.1: Entra ID authentication ✅
- [ ] FR-6.2: Role-based authorization (Song Director, Grandmaster) ✅

### Performance Targets
- [ ] Chat response time <2s p95
- [ ] AI suggestions <5s p95
- [ ] Database queries <200ms p95
- [ ] Support 2-3 concurrent users (typical), up to 10 peak without degradation

### User Acceptance
- [ ] Song Director can create 10-song plan in <15 minutes
- [ ] Grandmaster can approve song request in <2 minutes
- [ ] Email delivery within 30 seconds of finalization
- [ ] No chat interface confusion (usability testing)

---

## Notes & Decisions

### Architecture Decision Records

**ADR-001: Use Microsoft Agent Framework for AI Orchestration**
- **Date**: 2025-10-10
- **Decision**: Use Microsoft Agent Framework (preview) instead of Semantic Kernel alone or LangChain
- **Rationale**: Unified multi-agent orchestration, native .NET integration, enterprise-grade observability
- **Consequences**: Preview package risk, but abstraction layer (`IAgentOrchestrationService`) enables swapping if needed

**ADR-002: Partition Cosmos by Church ID**
- **Date**: 2025-10-10
- **Decision**: Use `churchId` as Cosmos partition key for all entities
- **Rationale**: Natural tenant isolation, efficient queries within church scope
- **Consequences**: Cross-church queries expensive (but not required in v1)

**ADR-003: Redis for Conversation Memory**
- **Date**: 2025-10-22 (updated)
- **Decision**: Use Azure Managed Redis (Balanced tier, B0 with 0.5GB) as Agent Framework memory module
- **Rationale**: Sub-millisecond latency, native Agent Framework support, fully managed service with automated updates, 0.5GB sufficient for conversation state in a single session with 2-3 concurrent users, modern Redis 7.x features, cost-effective for low-volume usage
- **Consequences**: ~$18/month cost for Balanced B0 tier (0.5GB), must monitor memory usage and eviction policies, can scale up to higher tiers if concurrent sessions increase, uses StackExchange.Redis client library

**ADR-004: Chat-First Interface for AI-Native Experience**
- **Date**: 2025-10-16
- **Decision**: Use a single chat interface for all user interactions (no traditional forms, admin panels, or complex navigation)
- **Rationale**: Modern AI applications are conversational; chat reduces UI complexity, shortens development time, provides intuitive UX, leverages Agent Framework's conversational capabilities, works naturally on mobile, eliminates need for separate admin UI
- **Consequences**: All tasks must be achievable via natural language, requires robust AI prompt engineering, chat history becomes the audit trail, need inline previews/cards for rich content (service plans, songs), suggestion chips guide users to next actions

**ADR-005: Blazor Hybrid for Cross-Platform UI with API Backend**
- **Date**: 2025-10-10
- **Decision**: Use Blazor Hybrid (.NET MAUI) for UI with ASP.NET Core Web API backend (not Blazor WebAssembly)
- **Rationale**: 95%+ code reuse across web/iOS/Android, same Blazor chat UI works everywhere, API backend allows clean separation of concerns, future mobile deployment with zero UI code changes, single skill set (C#/.NET)
- **Consequences**: Requires CORS configuration, BlazorWebView adds minimal overhead, web deployment via MAUI initially (not traditional static hosting), platform-specific code in Platforms/ folders

**ADR-006: Azure App Service for MVP Hosting**
- **Date**: 2025-10-22 (updated)
- **Decision**: Use two separate Azure App Services (both Basic B1 tier): one for API backend, one for Blazor Hybrid web UI
- **Rationale**: Cost-effective for low-volume usage (2-3 concurrent users), managed platform with built-in SSL, sufficient resources for single church, clean separation of API and UI concerns, independent deployment, easy to scale up if needed
- **Consequences**: ~$30/month cost for two B1 instances (~$15 each), requires CORS configuration between App Services, Basic tier has limited scaling (scale up to 3 instances max), no auto-scale capability (must manually scale), .NET 10 preview may require manual runtime configuration, future migration to Standard/Premium or Container Apps if usage grows, mobile apps (iOS/Android) will use same API backend when deployed to app stores, Blazor Hybrid web serves as reference implementation for mobile
- **Scale-Up Path**: If concurrent users exceed 5-10, upgrade to Standard S1 (~$70/month per instance) for auto-scaling

**ADR-007: Terraform for Infrastructure as Code**
- **Date**: 2028-10-22
- **Decision**: Use Terraform for Azure infrastructure provisioning and management
- **Rationale**: Industry-standard IaC tool with strong Azure provider support, declarative configuration, state management for team collaboration, plan/preview before apply, multi-cloud capability (future-proof), extensive community and tooling ecosystem, native support in CI/CD pipelines
- **Consequences**: Requires Terraform CLI installation (winget install Hashicorp.Terraform), state file management (Azure Storage backend), learning curve for team members unfamiliar with HCL syntax, must run terraform validate before terraform plan, and terraform apply for deployment

**ADR-008: FluentResults for Domain Validation**
- **Date**: 2025-10-10
- **Decision**: Use FluentResults instead of exceptions for business rule violations
- **Rationale**: Explicit error handling, better testability, aligns with functional programming principles
- **Consequences**: Requires discipline to check `Result.IsSuccess` in callers

**Terraform Best Practices**:
- Follow HashiCorp style guide for Terraform code formatting
- Always run `terraform validate` before `terraform plan`
- Use `terraform plan` to preview changes before applying
- Run `terraform apply` (with approval) for deployment
- Store state in Azure Storage backend for team collaboration and state locking
- Use variables for environment-specific configuration (dev, staging, production)
- Output important values (URLs, connection strings) for consumption by CI/CD

---

## Open Questions

None remaining - all research and design artifacts completed.

---

## Next Steps

1. **Generate Tasks**: Run `/speckit.tasks` command to create `tasks.md` with detailed task breakdown
2. **Create Branch**: `git checkout -b 001-develop-asaph-ai` from `main`
3. **Start Phase 2**: Execute tasks from Phase 2 (Scaffolding & Foundation)
4. **Daily Standup**: Review progress against milestones, adjust estimates if needed

---

**Plan Complete**: ✅ All phases defined, dependencies mapped, risks assessed, success criteria established.  
**Ready for**: Task decomposition via `/speckit.tasks` command.
