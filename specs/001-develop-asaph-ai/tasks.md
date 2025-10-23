# Tasks: Asaph.AI - AI-Powered Worship Service Planning

**Input**: Design documents from `/specs/001-develop-asaph-ai/`  
**Prerequisites**: plan.md ✅, spec.md ✅, data-model.md ✅, contracts/ ✅, research.md ✅

**Tests**: Tests are MANDATORY per Constitution Principle III (Testing Standards). All domain logic, use cases, repositories, and API contracts MUST have corresponding tests written FIRST using TDD workflow.

**Organization**: Tasks are grouped by user story to enable independent implementation and testing of each story.

## Format: `[ID] [P?] [Story] Description`
- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g., US1, US2, US3, Setup, Foundation)
- Include exact file paths in descriptions

## Path Conventions

Based on plan.md, the solution structure is:

```
src/Asaph.AI/
├── Asaph.AI.Core/                       # Domain + Use Cases
├── Asaph.AI.Core.UnitTests/             # Core tests
├── Asaph.AI.Infrastructure.CosmosDB/    # Cosmos repositories
├── Asaph.AI.Infrastructure.Redis/       # Redis memory
├── Asaph.AI.Infrastructure.AgentFramework/  # Agent orchestration
├── Asaph.AI.Infrastructure.Email/       # Email service
├── Asaph.AI.Infrastructure.IntegrationTests/  # Infrastructure tests
├── Asaph.AI.Bootstrapper/               # DI configuration
├── Asaph.AI.Api/                        # ASP.NET Core API
└── Asaph.AI.Web.Maui/                   # Blazor Hybrid UI
```

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Initialize solution structure, build configuration, and development environment

- [ ] **T001** [P] [Setup] Create `Asaph.AI.sln` at `src/Asaph.AI/Asaph.AI.sln` using `dotnet new sln -n Asaph.AI`
- [ ] **T002** [P] [Setup] Create `Directory.Build.props` at `src/Asaph.AI/Directory.Build.props` with C# 14, nullable enabled, TreatWarningsAsErrors, centralized package versions
- [ ] **T003** [P] [Setup] Create `Directory.Build.targets` at `src/Asaph.AI/Directory.Build.targets` for test coverage validation (80% minimum)
- [ ] **T004** [P] [Setup] Create `global.json` at `src/Asaph.AI/global.json` pinning .NET 10 SDK (`dotnet new globaljson --sdk-version 10.0.100-preview.1`)
- [ ] **T005** [P] [Setup] Create `.editorconfig` at `src/Asaph.AI/.editorconfig` with C# formatting rules (spaces, braces, newlines)
- [ ] **T006** [P] [Setup] Add Roslyn analyzers to `Directory.Build.props`: StyleCop.Analyzers, Microsoft.CodeAnalysis.NetAnalyzers
- [ ] **T007** [Setup] Create `Asaph.AI.Core` class library using `dotnet new classlib -n Asaph.AI.Core -f net10.0` and add to solution
- [ ] **T008** [Setup] Add FluentResults and Microsoft.Extensions.Logging.Abstractions packages to `Asaph.AI.Core`
- [ ] **T009** [Setup] Create folder structure in `Asaph.AI.Core`: `Domain/`, `ExternalInterfaces/`, `UseCases/`
- [ ] **T010** [Setup] Create `Asaph.AI.Core.UnitTests` using `dotnet new xunit -n Asaph.AI.Core.UnitTests -f net10.0` and add to solution
- [ ] **T011** [Setup] Add test packages to `Asaph.AI.Core.UnitTests`: xUnit, xUnit runner, Moq, FluentAssertions, coverlet.collector, Serilog.Sinks.XUnit
- [ ] **T012** [Setup] Add project reference from `Asaph.AI.Core.UnitTests` to `Asaph.AI.Core`
- [ ] **T013** [P] [Setup] Create `Asaph.AI.Infrastructure.CosmosDB` class library and add Microsoft.Azure.Cosmos, DI abstractions packages
- [ ] **T014** [P] [Setup] Create `Asaph.AI.Infrastructure.Redis` class library and add StackExchange.Redis, caching extensions packages
- [ ] **T015** [P] [Setup] Create `Asaph.AI.Infrastructure.AgentFramework` class library and add Microsoft.Extensions.AI.AgentFramework (preview), Azure.AI.OpenAI packages
- [ ] **T016** [P] [Setup] Create `Asaph.AI.Infrastructure.Email` class library and add Azure.Communication.Email, Polly packages
- [ ] **T017** [Setup] Create `Asaph.AI.Infrastructure.IntegrationTests` xUnit project and add Testcontainers packages (Cosmos, Redis)
- [ ] **T018** [Setup] Add project references from all infrastructure projects to `Asaph.AI.Core`
- [ ] **T019** [Setup] Create `Asaph.AI.Bootstrapper` class library for DI registration
- [ ] **T020** [Setup] Create `Asaph.AI.Api` **minimal API** Web API using `dotnet new webapi -n Asaph.AI.Api -f net10.0` (minimal API, no controllers) and add to solution
- [ ] **T021** [Setup] Add packages to `Asaph.AI.Api`: Swashbuckle, Serilog.AspNetCore, Serilog.Sinks.Console, Serilog.Sinks.ApplicationInsights, JWT Bearer, Microsoft.Identity.Web, Polly.Extensions.Http
- [ ] **T022** [Setup] Create `Asaph.AI.Web.Maui` Blazor Hybrid using `dotnet new maui-blazor -n Asaph.AI.Web.Maui -f net10.0` and add to solution
- [ ] **T023** [Setup] Add packages to `Asaph.AI.Web.Maui`: HttpClient extensions, Components.Authorization, Polly.Extensions.Http
- [ ] **T024** [Setup] Verify solution builds without errors using `dotnet build src/Asaph.AI/Asaph.AI.sln`

### Infrastructure as Code (Terraform)

- [ ] **T025** [P] [Setup] Create Terraform directory structure at `infra/terraform/` with `main.tf`, `variables.tf`, `outputs.tf`, `terraform.tfvars.example`
- [ ] **T026** [P] [Setup] Configure Terraform backend for remote state in `backend.tf` using Azure Storage Account with Service Endpoint, firewall rules (default_action=Deny, bypass=AzureServices), and Azure AD authentication (use_azuread_auth=true)
- [ ] **T027** [P] [Setup] Create `providers.tf` with Azure provider configuration (azurerm ~> 4.0)
- [ ] **T028** [P] [Setup] Create resource group module at `infra/terraform/modules/resource-group/` for Azure resource organization
- [ ] **T029** [P] [Setup] Create Azure Cosmos DB module at `infra/terraform/modules/cosmos-db/` with NoSQL account, database, containers (ServicePlans, Songs, Users, SongRequests, SystemConfiguration), partition key `/churchId`, indexing policies
- [ ] **T030** [P] [Setup] Create Azure Managed Redis module at `infra/terraform/modules/redis/` using `azurerm_redis_enterprise_cache` resource (NOT the retiring Azure Cache for Redis) with Balanced B0 tier (0.5GB), TLS enabled, 30-day data persistence
- [ ] **T031** [P] [Setup] Create Azure App Service Plan module at `infra/terraform/modules/app-service-plan/` for Basic B1 Linux tier
- [ ] **T032** [P] [Setup] Create Azure App Service module at `infra/terraform/modules/app-service/` for API and UI deployments with .NET 10 Linux runtime, system-assigned Managed Identity, health check endpoints, CORS configuration
- [ ] **T033** [P] [Setup] Create Azure Application Insights module at `infra/terraform/modules/application-insights/` for telemetry, logging, and performance monitoring
- [ ] **T034** [P] [Setup] Create Azure OpenAI module at `infra/terraform/modules/openai/` with gpt-4o deployment for Agent Framework
- [ ] **T035** [P] [Setup] Create Azure Communication Services module at `infra/terraform/modules/communication-services/` for email sending with Managed Identity authentication
- [ ] **T036** [P] [Setup] Create Entra ID (Azure AD) module at `infra/terraform/modules/entra-id/` for app registration, service principal, API permissions
- [ ] **T037** [Setup] Create main Terraform configuration at `infra/terraform/environments/dev/main.tf` composing all modules for development environment
- [ ] **T038** [Setup] Create Terraform variables file at `infra/terraform/environments/dev/terraform.tfvars` with environment-specific values (location, SKUs, names)
- [ ] **T039** [Setup] Add Terraform output values in `infra/terraform/outputs.tf` for connection strings, endpoints, resource IDs
- [ ] **T040** [Setup] Create GitHub Actions workflow at `.github/workflows/terraform-plan.yml` for Terraform plan on PR using Workload Identity Federation (OIDC) for authentication (no client secrets, ARM_USE_OIDC=true)
- [ ] **T041** [Setup] Create GitHub Actions workflow at `.github/workflows/terraform-apply.yml` for Terraform apply on merge to main using Workload Identity Federation (OIDC) for authentication (no client secrets, ARM_USE_OIDC=true)
- [ ] **T042** [Setup] Document Terraform usage in `infra/terraform/README.md` with prerequisites, commands, variable descriptions, Workload Identity Federation setup steps

**Checkpoint**: Solution structure ready, all projects created and building, Terraform IaC ready for infrastructure provisioning

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Core infrastructure that MUST be complete before ANY user story can be implemented

**⚠️ CRITICAL**: No user story work can begin until this phase is complete

### Core Domain Foundation

- [ ] **T043** [P] [Foundation] Create `IUseCaseInteractor<TRequest, TResponse>` interface at `src/Asaph.AI/Asaph.AI.Core/UseCases/IUseCaseInteractor.cs` with async ExecuteAsync method returning `Task<Result<TResponse>>`
- [ ] **T026** [P] [Foundation] Create `IAggregateRoot` marker interface at `src/Asaph.AI/Asaph.AI.Core/Domain/IAggregateRoot.cs`
- [ ] **T027** [P] [Foundation] Create `Entity` base class at `src/Asaph.AI/Asaph.AI.Core/Domain/Entity.cs` with identity and equality comparison
- [ ] **T028** [P] [Foundation] Create `EmailAddress` value object at `src/Asaph.AI/Asaph.AI.Core/Domain/EmailAddress.cs` with validation using FluentResults
- [ ] **T029** [P] [Foundation] Create `SongTitle` value object at `src/Asaph.AI/Asaph.AI.Core/Domain/SongTitle.cs` with max length validation
- [ ] **T030** [P] [Foundation] Create `MusicalKey` value object at `src/Asaph.AI/Asaph.AI.Core/Domain/MusicalKey.cs` with valid key enumeration
- [ ] **T031** [P] [Foundation] Create `Tempo` enum at `src/Asaph.AI/Asaph.AI.Core/Domain/Tempo.cs` (Slow, Moderate, Fast)
- [ ] **T032** [Foundation] Write unit tests for EmailAddress validation at `src/Asaph.AI/Asaph.AI.Core.UnitTests/Domain/EmailAddressTests.cs`
- [ ] **T033** [Foundation] Write unit tests for SongTitle validation at `src/Asaph.AI/Asaph.AI.Core.UnitTests/Domain/SongTitleTests.cs`
- [ ] **T034** [Foundation] Write unit tests for MusicalKey validation at `src/Asaph.AI/Asaph.AI.Core.UnitTests/Domain/MusicalKeyTests.cs`

### External Interface Contracts

- [ ] **T035** [P] [Foundation] Create `IServicePlanRepository` interface at `src/Asaph.AI/Asaph.AI.Core/ExternalInterfaces/IServicePlanRepository.cs` with CRUD and query methods
- [ ] **T036** [P] [Foundation] Create `ISongRepository` interface at `src/Asaph.AI/Asaph.AI.Core/ExternalInterfaces/ISongRepository.cs` with CRUD and search methods
- [ ] **T037** [P] [Foundation] Create `IUserRepository` interface at `src/Asaph.AI/Asaph.AI.Core/ExternalInterfaces/IUserRepository.cs` with user lookup methods
- [ ] **T038** [P] [Foundation] Create `ISongRequestRepository` interface at `src/Asaph.AI/Asaph.AI.Core/ExternalInterfaces/ISongRequestRepository.cs` with request management methods
- [ ] **T039** [P] [Foundation] Create `ISystemConfigurationRepository` interface at `src/Asaph.AI/Asaph.AI.Core/ExternalInterfaces/ISystemConfigurationRepository.cs` with key-value methods
- [ ] **T040** [P] [Foundation] Create `IAgentOrchestrationService` interface at `src/Asaph.AI/Asaph.AI.Core/ExternalInterfaces/IAgentOrchestrationService.cs` with ProcessMessageAsync
- [ ] **T041** [P] [Foundation] Create `IConversationMemoryService` interface at `src/Asaph.AI/Asaph.AI.Core/ExternalInterfaces/IConversationMemoryService.cs` with save/retrieve message methods
- [ ] **T042** [P] [Foundation] Create `IEmailService` interface at `src/Asaph.AI/Asaph.AI.Core/ExternalInterfaces/IEmailService.cs` with SendAsync method

### API Infrastructure

- [ ] **T043** [Foundation] Configure Serilog in `src/Asaph.AI/Asaph.AI.Api/Program.cs` with structured logging, correlation IDs, Application Insights sink
- [ ] **T044** [Foundation] Add CORS policy "BlazorHybrid" in `Program.cs` allowing localhost:7001 and app-asaphai-*.azurewebsites.net
- [ ] **T045** [Foundation] Add JWT Bearer authentication with Entra ID configuration in `Program.cs`
- [ ] **T046** [Foundation] Add Swagger/OpenAPI with JWT security scheme in `Program.cs`
- [ ] **T047** [P] [Foundation] Create `ExceptionHandlingMiddleware.cs` at `src/Asaph.AI/Asaph.AI.Api/Middleware/ExceptionHandlingMiddleware.cs` returning ProblemDetails
- [ ] **T048** [P] [Foundation] Create `CorrelationIdMiddleware.cs` at `src/Asaph.AI/Asaph.AI.Api/Middleware/CorrelationIdMiddleware.cs` for X-Correlation-ID header
- [ ] **T049** [Foundation] Create `appsettings.json` at `src/Asaph.AI/Asaph.AI.Api/appsettings.json` with configuration sections for Cosmos, Redis, Azure OpenAI, Azure Communication Services, Entra ID
- [ ] **T050** [Foundation] Create folder structure: `Endpoints/`, `Presenters/` in `Asaph.AI.Api` for minimal API organization
- [ ] **T051** [Foundation] Add health check endpoints in `Program.cs` for Cosmos, Redis, Agent Framework

### MAUI UI Infrastructure

- [ ] **T052** [Foundation] Configure `MauiProgram.cs` at `src/Asaph.AI/Asaph.AI.Web.Maui/MauiProgram.cs` with HttpClient base address (dev/prod)
- [ ] **T053** [Foundation] Register services in `MauiProgram.cs`: ApiClient, AuthStateProvider, ChatStateService with Polly retry policies
- [ ] **T054** [Foundation] Create folder structure in MAUI: `Pages/`, `Components/`, `Services/`, `Models/`
- [ ] **T055** [Foundation] Create `_Imports.razor` at `src/Asaph.AI/Asaph.AI.Web.Maui/_Imports.razor` with common namespaces
- [ ] **T056** [Foundation] Create `wwwroot/css/chat.css` with mobile-first responsive design, chat bubble styling, accessibility support

### Data Seeding & Configuration

- [ ] **T057** [Foundation] Create Cosmos container initialization script at `src/Asaph.AI/Asaph.AI.Infrastructure.CosmosDB/Scripts/InitializeContainers.cs` with partition key `/churchId`
- [ ] **T058** [Foundation] Create database seeding script at `src/Asaph.AI/Asaph.AI.Infrastructure.CosmosDB/Scripts/SeedDatabase.cs` with 1 church, 2 users, 50 songs

**Checkpoint**: Foundation ready - all base infrastructure in place, user story implementation can now begin in parallel

---

## Phase 3: User Story 6 - Secure Authentication (Priority: P1) 🔐 FOUNDATIONAL

**Goal**: Implement authentication system to enable all other user stories

**Why First**: Authentication is required for all user interactions. Must be functional before planning, song management, or admin features can work.

**Independent Test**: A user can register/log in with valid credentials, receive a JWT token, access features based on their role (Song Director vs Grandmaster), and be denied access to unauthorized features.

### Tests for User Story 6 (TDD - Write First) ⚠️

- [ ] **T059** [P] [US6] Unit test for User aggregate at `src/Asaph.AI/Asaph.AI.Core.UnitTests/Domain/UserAggregate/UserTests.cs`
- [ ] **T060** [P] [US6] Unit test for UserRole validation at `src/Asaph.AI/Asaph.AI.Core.UnitTests/Domain/UserAggregate/UserRoleTests.cs`
- [ ] **T061** [P] [US6] Unit test for AuthenticateUserInteractor at `src/Asaph.AI/Asaph.AI.Core.UnitTests/UseCases/AuthenticateUser/AuthenticateUserInteractorTests.cs`
- [ ] **T062** [P] [US6] Contract test for POST /auth/login at `src/Asaph.AI/Asaph.AI.Infrastructure.IntegrationTests/Api/AuthEndpointTests.cs`
- [ ] **T063** [P] [US6] Integration test for UserRepository at `src/Asaph.AI/Asaph.AI.Infrastructure.IntegrationTests/CosmosDB/UserRepositoryTests.cs`

### Domain Implementation for User Story 6

- [ ] **T064** [P] [US6] Create UserRole enum at `src/Asaph.AI/Asaph.AI.Core/Domain/UserAggregate/UserRole.cs` (SongDirector, Grandmaster)
- [ ] **T065** [P] [US6] Create UserStatus enum at `src/Asaph.AI/Asaph.AI.Core/Domain/UserAggregate/UserStatus.cs` (Active, Inactive)
- [ ] **T066** [P] [US6] Create UserId value object at `src/Asaph.AI/Asaph.AI.Core/Domain/UserAggregate/UserId.cs`
- [ ] **T067** [US6] Create User aggregate at `src/Asaph.AI/Asaph.AI.Core/Domain/UserAggregate/User.cs` with email, role, display name, invariants

### Use Cases for User Story 6

- [ ] **T068** [US6] Create AuthenticateUserRequest at `src/Asaph.AI/Asaph.AI.Core/UseCases/AuthenticateUser/AuthenticateUserRequest.cs`
- [ ] **T069** [US6] Create AuthenticateUserResponse at `src/Asaph.AI/Asaph.AI.Core/UseCases/AuthenticateUser/AuthenticateUserResponse.cs`
- [ ] **T070** [US6] Create IAuthenticateUserBoundary at `src/Asaph.AI/Asaph.AI.Core/UseCases/AuthenticateUser/IAuthenticateUserBoundary.cs`
- [ ] **T071** [US6] Implement AuthenticateUserInteractor at `src/Asaph.AI/Asaph.AI.Core/UseCases/AuthenticateUser/AuthenticateUserInteractor.cs` validating Entra ID token, returning user claims

### Infrastructure for User Story 6

- [ ] **T072** [US6] Implement UserRepository at `src/Asaph.AI/Asaph.AI.Infrastructure.CosmosDB/Repositories/UserRepository.cs` with GetByEmailAsync, GetByRoleAsync
- [ ] **T073** [US6] Configure Cosmos User container with partition key, indexes (email, role, status)

### API for User Story 6

- [ ] **T074** [US6] Create auth endpoints in `src/Asaph.AI/Asaph.AI.Api/Endpoints/AuthEndpoints.cs` with POST /auth/login, POST /auth/refresh, POST /auth/logout, GET /auth/me using minimal API MapPost/MapGet
- [ ] **T075** [US6] Implement AuthenticateUserPresenter at `src/Asaph.AI/Asaph.AI.Api/Presenters/AuthenticateUser/AuthenticateUserPresenter.cs` returning JWT token DTO
- [ ] **T076** [US6] Add role-based authorization to endpoints using .RequireAuthorization("SongDirector", "Grandmaster") policies

### UI for User Story 6

- [ ] **T077** [US6] Create Login.razor at `src/Asaph.AI/Asaph.AI.Web.MAUI/Pages/Login.razor` with email/password form calling POST /auth/login
- [ ] **T078** [US6] Implement AuthStateProvider at `src/Asaph.AI/Asaph.AI.Web.MAUI/Services/AuthStateProvider.cs` storing JWT token, user role
- [ ] **T079** [US6] Add authentication state to App.xaml.cs wrapping routes with AuthorizeRouteView

**Checkpoint**: Users can authenticate, receive tokens, and access features based on role

---

## Phase 4: User Story 1 - Interactive Service Planning Session (Priority: P1) 🎯 MVP CORE

**Goal**: Song directors engage in conversational AI planning sessions to create worship service plans with song suggestions based on index, history, and best practices.

**Independent Test**: A song director can log in, start a new planning session for a future service date, receive AI song suggestions with rationale, refine suggestions through conversation, and save a complete service plan.

### Tests for User Story 1 (TDD - Write First) ⚠️

- [ ] **T080** [P] [US1] Unit test for ServicePlan aggregate at `src/Asaph.AI/Asaph.AI.Core.UnitTests/Domain/ServicePlanAggregate/ServicePlanTests.cs`
- [ ] **T081** [P] [US1] Unit test for Song aggregate at `src/Asaph.AI/Asaph.AI.Core.UnitTests/Domain/SongAggregate/SongTests.cs`
- [ ] **T082** [P] [US1] Unit test for SongSlot entity at `src/Asaph.AI/Asaph.AI.Core.UnitTests/Domain/ServicePlanAggregate/SongSlotTests.cs`
- [ ] **T083** [P] [US1] Unit test for StartPlanningSessionInteractor at `src/Asaph.AI/Asaph.AI.Core.UnitTests/UseCases/StartPlanningSession/StartPlanningSessionInteractorTests.cs`
- [ ] **T084** [P] [US1] Unit test for ProcessChatMessageInteractor at `src/Asaph.AI/Asaph.AI.Core.UnitTests/UseCases/ProcessChatMessage/ProcessChatMessageInteractorTests.cs`
- [ ] **T085** [P] [US1] Contract test for POST /planning/sessions at `src/Asaph.AI/Asaph.AI.Infrastructure.IntegrationTests/Api/PlanningEndpointTests.cs`
- [ ] **T086** [P] [US1] Contract test for POST /planning/sessions/{id}/messages at `src/Asaph.AI/Asaph.AI.Infrastructure.IntegrationTests/Api/PlanningEndpointTests.cs`
- [ ] **T087** [P] [US1] Integration test for ServicePlanRepository at `src/Asaph.AI/Asaph.AI.Infrastructure.IntegrationTests/CosmosDB/ServicePlanRepositoryTests.cs`
- [ ] **T088** [P] [US1] Integration test for SongRepository at `src/Asaph.AI/Asaph.AI.Infrastructure.IntegrationTests/CosmosDB/SongRepositoryTests.cs`
- [ ] **T089** [P] [US1] Integration test for RedisConversationMemoryService at `src/Asaph.AI/Asaph.AI.Infrastructure.IntegrationTests/Redis/ConversationMemoryServiceTests.cs`
- [ ] **T090** [P] [US1] Integration test for AgentOrchestrationService at `src/Asaph.AI/Asaph.AI.Infrastructure.IntegrationTests/AgentFramework/OrchestrationServiceTests.cs` (mocked Azure OpenAI)

### Domain Implementation for User Story 1

- [ ] **T091** [P] [US1] Create ServicePlanId value object at `src/Asaph.AI/Asaph.AI.Core/Domain/ServicePlanAggregate/ServicePlanId.cs`
- [ ] **T092** [P] [US1] Create ServiceDate value object at `src/Asaph.AI/Asaph.AI.Core/Domain/ServicePlanAggregate/ServiceDate.cs` with future date validation
- [ ] **T093** [P] [US1] Create ServicePlanStatus enum at `src/Asaph.AI/Asaph.AI.Core/Domain/ServicePlanAggregate/ServicePlanStatus.cs` (Draft, PendingApproval, Approved, Finalized)
- [ ] **T094** [P] [US1] Create SongId value object at `src/Asaph.AI/Asaph.AI.Core/Domain/SongAggregate/SongId.cs`
- [ ] **T095** [P] [US1] Create SongType enum at `src/Asaph.AI/Asaph.AI.Core/Domain/SongAggregate/SongType.cs` (Hymn, Chorus, BridgeSong)
- [ ] **T096** [P] [US1] Create SongStatus enum at `src/Asaph.AI/Asaph.AI.Core/Domain/SongAggregate/SongStatus.cs` (Active, Inactive)
- [ ] **T097** [US1] Create SongSlot entity at `src/Asaph.AI/Asaph.AI.Core/Domain/ServicePlanAggregate/SongSlot.cs` with position (1-10), songId, key, tempo, notes
- [ ] **T098** [US1] Create ServicePlan aggregate at `src/Asaph.AI/Asaph.AI.Core/Domain/ServicePlanAggregate/ServicePlan.cs` with invariants (3+ songs for finalization, future date)
- [ ] **T099** [US1] Create Song aggregate at `src/Asaph.AI/Asaph.AI.Core/Domain/SongAggregate/Song.cs` with title, type, available keys, tempo, tags, usage history

### Use Cases for User Story 1

- [ ] **T100** [US1] Create StartPlanningSessionRequest at `src/Asaph.AI/Asaph.AI.Core/UseCases/StartPlanningSession/StartPlanningSessionRequest.cs` with serviceDate
- [ ] **T101** [US1] Create StartPlanningSessionResponse at `src/Asaph.AI/Asaph.AI.Core/UseCases/StartPlanningSession/StartPlanningSessionResponse.cs` with sessionId, servicePlanId
- [ ] **T102** [US1] Create IStartPlanningSessionBoundary at `src/Asaph.AI/Asaph.AI.Core/UseCases/StartPlanningSession/IStartPlanningSessionBoundary.cs`
- [ ] **T103** [US1] Implement StartPlanningSessionInteractor at `src/Asaph.AI/Asaph.AI.Core/UseCases/StartPlanningSession/StartPlanningSessionInteractor.cs` validating date, creating ServicePlan, returning sessionId
- [ ] **T104** [US1] Create ProcessChatMessageRequest at `src/Asaph.AI/Asaph.AI.Core/UseCases/ProcessChatMessage/ProcessChatMessageRequest.cs` with sessionId, message
- [ ] **T105** [US1] Create ProcessChatMessageResponse at `src/Asaph.AI/Asaph.AI.Core/UseCases/ProcessChatMessage/ProcessChatMessageResponse.cs` with AI response, suggestions
- [ ] **T106** [US1] Create IProcessChatMessageBoundary at `src/Asaph.AI/Asaph.AI.Core/UseCases/ProcessChatMessage/IProcessChatMessageBoundary.cs`
- [ ] **T107** [US1] Implement ProcessChatMessageInteractor at `src/Asaph.AI/Asaph.AI.Core/UseCases/ProcessChatMessage/ProcessChatMessageInteractor.cs` calling Agent Framework, updating Redis conversation state

### Infrastructure for User Story 1

- [ ] **T108** [US1] Implement ServicePlanRepository at `src/Asaph.AI/Asaph.AI.Infrastructure.CosmosDB/Repositories/ServicePlanRepository.cs` with CRUD and GetByDateRangeAsync
- [ ] **T109** [US1] Implement SongRepository at `src/Asaph.AI/Asaph.AI.Infrastructure.CosmosDB/Repositories/SongRepository.cs` with CRUD, GetByTypeAsync, SearchByTagsAsync, GetRecentlyUsedAsync
- [ ] **T110** [US1] Implement RedisConversationMemoryService at `src/Asaph.AI/Asaph.AI.Infrastructure.Redis/Services/RedisConversationMemoryService.cs` with SaveMessageAsync, GetHistoryAsync, DeleteSessionAsync
- [ ] **T111** [US1] Configure Redis connection pooling with singleton ConnectionMultiplexer, TTL (30 days), key patterns (session:{id}:messages, session:{id}:meta)
- [ ] **T112** [US1] Create PlanningAgent at `src/Asaph.AI/Asaph.AI.Infrastructure.AgentFramework/Agents/PlanningAgent.cs` for intent detection and conversation orchestration
- [ ] **T113** [US1] Create SongSuggestionAgent at `src/Asaph.AI/Asaph.AI.Infrastructure.AgentFramework/Agents/SongSuggestionAgent.cs` for song recommendations with type/tempo/familiarity filtering
- [ ] **T114** [US1] Create ValidationAgent at `src/Asaph.AI/Asaph.AI.Infrastructure.AgentFramework/Agents/ValidationAgent.cs` for best practices enforcement (4-week window, tempo flow)
- [ ] **T115** [US1] Implement AgentOrchestrationService at `src/Asaph.AI/Asaph.AI.Infrastructure.AgentFramework/Services/AgentOrchestrationService.cs` coordinating multiple agents
- [ ] **T116** [US1] Create YAML agent definitions at `src/Asaph.AI/Asaph.AI.Infrastructure.AgentFramework/Configuration/AgentDefinitions/` (planning-agent.yml, song-suggestion-agent.yml, validation-agent.yml)
- [ ] **T117** [US1] Add OpenTelemetry tracing to agent calls with export to Application Insights

### API for User Story 1

- [ ] **T118** [US1] Create planning endpoints in `src/Asaph.AI/Asaph.AI.Api/Endpoints/PlanningEndpoints.cs` with POST /planning/sessions using minimal API MapPost
- [ ] **T119** [US1] Add POST /planning/sessions/{sessionId}/messages endpoint to PlanningEndpoints using MapPost
- [ ] **T120** [US1] Add GET /planning/sessions/{sessionId}/messages endpoint to PlanningEndpoints using MapGet for conversation history
- [ ] **T121** [US1] Implement StartPlanningSessionPresenter at `src/Asaph.AI/Asaph.AI.Api/Presenters/StartPlanningSession/StartPlanningSessionPresenter.cs` returning chat message DTO
- [ ] **T122** [US1] Implement ProcessChatMessagePresenter at `src/Asaph.AI/Asaph.AI.Api/Presenters/ProcessChatMessage/ProcessChatMessagePresenter.cs` returning AI response with suggestions, inline previews

### UI for User Story 1

- [ ] **T123** [US1] Create Chat.razor at `src/Asaph.AI/Asaph.AI.Web.MAUI/Pages/Chat.razor` as primary planning interface
- [ ] **T124** [P] [US1] Create ChatMessage.razor component at `src/Asaph.AI/Asaph.AI.Web.MAUI/Components/ChatMessage.razor` for message bubbles (user/assistant with timestamp)
- [ ] **T125** [P] [US1] Create ChatInput.razor component at `src/Asaph.AI/Asaph.AI.Web.MAUI/Components/ChatInput.razor` with text input and send button
- [ ] **T126** [P] [US1] Create ConversationHeader.razor component at `src/Asaph.AI/Asaph.AI.Web.MAUI/Components/ConversationHeader.razor` showing session info (date, status, role)
- [ ] **T127** [P] [US1] Create SuggestionChips.razor component at `src/Asaph.AI/Asaph.AI.Web.MAUI/Components/SuggestionChips.razor` for quick action buttons
- [ ] **T128** [P] [US1] Create ServicePlanPreview.razor component at `src/Asaph.AI/Asaph.AI.Web.MAUI/Components/ServicePlanPreview.razor` for inline plan preview cards
- [ ] **T129** [P] [US1] Create TypingIndicator.razor component at `src/Asaph.AI/Asaph.AI.Web.MAUI/Components/TypingIndicator.razor` with pulsing animation
- [ ] **T130** [P] [US1] Create SongPreviewCard.razor component at `src/Asaph.AI/Asaph.AI.Web.MAUI/Components/SongPreviewCard.razor` for inline song details
- [ ] **T131** [P] [US1] Create ViolationAlert.razor component at `src/Asaph.AI/Asaph.AI.Web.MAUI/Components/ViolationAlert.razor` for best practice warnings
- [ ] **T132** [US1] Create ApiClient service at `src/Asaph.AI/Asaph.AI.Web.MAUI/Services/ApiClient.cs` with typed HTTP methods, retry policies, JWT token attachment
- [ ] **T133** [US1] Create ChatStateService at `src/Asaph.AI/Asaph.AI.Web.MAUI/Services/ChatStateService.cs` for client-side conversation state
- [ ] **T134** [US1] Create DTO models at `src/Asaph.AI/Asaph.AI.Web.MAUI/Models/` for API responses (ChatMessageDto, ChatResponseDto, SessionDto)

### DI Registration for User Story 1

- [ ] **T135** [US1] Register US1 services in `src/Asaph.AI/Asaph.AI.Bootstrapper/ServiceCollectionExtensions.cs`: repositories, interactors, agents, memory service

**Checkpoint**: Song directors can start planning sessions, chat with AI, receive song suggestions, and build service plans conversationally

---

## Phase 5: User Story 2 - Review and Finalize Service Plans (Priority: P1) 🎯 MVP COMPLETION

**Goal**: Song directors can review saved plans, make final adjustments, finalize them, and send to church office via email.

**Independent Test**: A song director can retrieve a saved service plan, review its contents, make edits via chat, finalize the plan (must have 3+ songs), and successfully email it to the church office with violations shown as advisory notes.

### Tests for User Story 2 (TDD - Write First) ⚠️

- [ ] **T136** [P] [US2] Unit test for FinalizePlanInteractor at `src/Asaph.AI/Asaph.AI.Core.UnitTests/UseCases/FinalizePlan/FinalizePlanInteractorTests.cs` (validates 3+ songs)
- [ ] **T137** [P] [US2] Unit test for SendPlanEmailInteractor at `src/Asaph.AI/Asaph.AI.Core.UnitTests/UseCases/SendPlanEmail/SendPlanEmailInteractorTests.cs`
- [ ] **T138** [P] [US2] Contract test for POST /planning/sessions/{id}/finalize at `src/Asaph.AI/Asaph.AI.Infrastructure.IntegrationTests/Api/PlanningEndpointTests.cs`
- [ ] **T139** [P] [US2] Contract test for GET /planning/plans/{id} at `src/Asaph.AI/Asaph.AI.Infrastructure.IntegrationTests/Api/PlanningEndpointTests.cs`
- [ ] **T140** [P] [US2] Integration test for AzureCommunicationEmailService at `src/Asaph.AI/Asaph.AI.Infrastructure.IntegrationTests/Email/EmailServiceTests.cs`

### Use Cases for User Story 2

- [ ] **T141** [US2] Create FinalizePlanRequest at `src/Asaph.AI/Asaph.AI.Core/UseCases/FinalizePlan/FinalizePlanRequest.cs` with servicePlanId, confirmed flag
- [ ] **T142** [US2] Create FinalizePlanResponse at `src/Asaph.AI/Asaph.AI.Core/UseCases/FinalizePlan/FinalizePlanResponse.cs` with status, emailSent
- [ ] **T143** [US2] Create IFinalizePlanBoundary at `src/Asaph.AI/Asaph.AI.Core/UseCases/FinalizePlan/IFinalizePlanBoundary.cs`
- [ ] **T144** [US2] Implement FinalizePlanInteractor at `src/Asaph.AI/Asaph.AI.Core/UseCases/FinalizePlan/FinalizePlanInteractor.cs` validating 3+ songs, updating status to Finalized
- [ ] **T145** [US2] Create SendPlanEmailRequest at `src/Asaph.AI/Asaph.AI.Core/UseCases/SendPlanEmail/SendPlanEmailRequest.cs` with servicePlanId
- [ ] **T146** [US2] Create SendPlanEmailResponse at `src/Asaph.AI/Asaph.AI.Core/UseCases/SendPlanEmail/SendPlanEmailResponse.cs` with emailSent status
- [ ] **T147** [US2] Create ISendPlanEmailBoundary at `src/Asaph.AI/Asaph.AI.Core/UseCases/SendPlanEmail/ISendPlanEmailBoundary.cs`
- [ ] **T148** [US2] Implement SendPlanEmailInteractor at `src/Asaph.AI/Asaph.AI.Core/UseCases/SendPlanEmail/SendPlanEmailInteractor.cs` rendering HTML template, calling email service

### Infrastructure for User Story 2

- [ ] **T149** [US2] Implement AzureCommunicationEmailService at `src/Asaph.AI/Asaph.AI.Infrastructure.Email/Services/AzureCommunicationEmailService.cs` using Azure.Communication.Email with Managed Identity and Polly retry
- [ ] **T150** [US2] Create HTML email template for service plans at `src/Asaph.AI/Asaph.AI.Infrastructure.Email/Templates/ServicePlanEmail.html` with formatted song list, violations section
- [ ] **T151** [US2] Implement SystemConfigurationRepository at `src/Asaph.AI/Asaph.AI.Infrastructure.CosmosDB/Repositories/SystemConfigurationRepository.cs` for retrieving church office email

### API for User Story 2

- [ ] **T152** [US2] Add POST /planning/sessions/{sessionId}/finalize endpoint to PlanningEndpoints using MapPost
- [ ] **T153** [US2] Add GET /planning/plans/{planId} endpoint to PlanningEndpoints using MapGet
- [ ] **T154** [US2] Add GET /planning/plans endpoint to PlanningEndpoints using MapGet with filters (startDate, endDate, status)
- [ ] **T155** [US2] Implement FinalizePlanPresenter at `src/Asaph.AI/Asaph.AI.Api/Presenters/FinalizePlan/FinalizePlanPresenter.cs` returning chat message with finalization confirmation
- [ ] **T156** [US2] Implement SendPlanEmailPresenter at `src/Asaph.AI/Asaph.AI.Api/Presenters/SendPlanEmail/SendPlanEmailPresenter.cs`

### UI for User Story 2

- [ ] **T157** [US2] Add finalization flow to Chat.razor: "Finalize this plan" trigger, confirmation dialog, success message
- [ ] **T158** [US2] Add plan review capability to Chat.razor: retrieve saved plan, display in ServicePlanPreview, allow edits via chat

### DI Registration for User Story 2

- [ ] **T159** [US2] Register US2 services in Bootstrapper: FinalizePlanInteractor, SendPlanEmailInteractor, AzureCommunicationEmailService, SystemConfigurationRepository

**Checkpoint**: Song directors can finalize and email service plans. MVP is now complete (US6 + US1 + US2)!

---

## Phase 6: User Story 3 - Song Index Management for Song Directors (Priority: P2)

**Goal**: Song directors can request new songs be added to the index when they need a song not currently available.

**Independent Test**: A song director can request a new song addition during a planning session or separately, provide song details through chat, and receive confirmation that the request was submitted for Grandmaster approval.

### Tests for User Story 3 (TDD - Write First) ⚠️

- [ ] **T160** [P] [US3] Unit test for SongRequest aggregate at `src/Asaph.AI/Asaph.AI.Core.UnitTests/Domain/SongRequestAggregate/SongRequestTests.cs`
- [ ] **T161** [P] [US3] Unit test for RequestSongAdditionInteractor at `src/Asaph.AI/Asaph.AI.Core.UnitTests/UseCases/RequestSongAddition/RequestSongAdditionInteractorTests.cs`
- [ ] **T162** [P] [US3] Contract test for POST /songs/requests at `src/Asaph.AI/Asaph.AI.Infrastructure.IntegrationTests/Api/SongsEndpointTests.cs`
- [ ] **T163** [P] [US3] Integration test for SongRequestRepository at `src/Asaph.AI/Asaph.AI.Infrastructure.IntegrationTests/CosmosDB/SongRequestRepositoryTests.cs`

### Domain Implementation for User Story 3

- [ ] **T164** [P] [US3] Create SongRequestId value object at `src/Asaph.AI/Asaph.AI.Core/Domain/SongRequestAggregate/SongRequestId.cs`
- [ ] **T165** [P] [US3] Create SongRequestStatus enum at `src/Asaph.AI/Asaph.AI.Core/Domain/SongRequestAggregate/SongRequestStatus.cs` (Pending, Approved, Rejected)
- [ ] **T166** [US3] Create SongRequest aggregate at `src/Asaph.AI/Asaph.AI.Core/Domain/SongRequestAggregate/SongRequest.cs` with title, notes, status, requester, invariants

### Use Cases for User Story 3

- [ ] **T167** [US3] Create RequestSongAdditionRequest at `src/Asaph.AI/Asaph.AI.Core/UseCases/RequestSongAddition/RequestSongAdditionRequest.cs` with title, additionalNotes
- [ ] **T168** [US3] Create RequestSongAdditionResponse at `src/Asaph.AI/Asaph.AI.Core/UseCases/RequestSongAddition/RequestSongAdditionResponse.cs` with requestId, status
- [ ] **T169** [US3] Create IRequestSongAdditionBoundary at `src/Asaph.AI/Asaph.AI.Core/UseCases/RequestSongAddition/IRequestSongAdditionBoundary.cs`
- [ ] **T170** [US3] Implement RequestSongAdditionInteractor at `src/Asaph.AI/Asaph.AI.Core/UseCases/RequestSongAddition/RequestSongAdditionInteractor.cs` creating SongRequest with Pending status

### Infrastructure for User Story 3

- [ ] **T171** [US3] Implement SongRequestRepository at `src/Asaph.AI/Asaph.AI.Infrastructure.CosmosDB/Repositories/SongRequestRepository.cs` with CRUD and GetByStatusAsync

### API for User Story 3

- [ ] **T172** [US3] Create songs endpoints in `src/Asaph.AI/Asaph.AI.Api/Endpoints/SongsEndpoints.cs` with POST /songs/requests using MapPost
- [ ] **T173** [US3] Add GET /songs/requests endpoint to SongsEndpoints using MapGet with status filter
- [ ] **T174** [US3] Implement RequestSongAdditionPresenter at `src/Asaph.AI/Asaph.AI.Api/Presenters/RequestSongAddition/RequestSongAdditionPresenter.cs` returning chat message with request confirmation

### UI for User Story 3

- [ ] **T175** [US3] Add song request flow to Chat.razor: "Request a new song" trigger, AI prompts for details (title, key, notes), submission confirmation

### DI Registration for User Story 3

- [ ] **T176** [US3] Register US3 services in Bootstrapper: RequestSongAdditionInteractor, SongRequestRepository

**Checkpoint**: Song directors can request new songs for index addition

---

## Phase 7: User Story 5 - Grandmaster Administration (Priority: P2)

**Goal**: Grandmasters can manage song directors, approve song additions, add songs directly, and update system configuration.

**Independent Test**: A Grandmaster can log in, view pending song requests, approve or reject them with feedback, add new song directors, update church office email, and add songs directly to the index.

### Tests for User Story 5 (TDD - Write First) ⚠️

- [ ] **T177** [P] [US5] Unit test for ApproveSongRequestInteractor at `src/Asaph.AI/Asaph.AI.Core.UnitTests/UseCases/ApproveSongRequest/ApproveSongRequestInteractorTests.cs`
- [ ] **T178** [P] [US5] Contract test for POST /songs/requests/{id}/approve at `src/Asaph.AI/Asaph.AI.Infrastructure.IntegrationTests/Api/SongsEndpointTests.cs`
- [ ] **T179** [P] [US5] Contract test for POST /admin/songs at `src/Asaph.AI/Asaph.AI.Infrastructure.IntegrationTests/Api/AdminEndpointTests.cs`
- [ ] **T180** [P] [US5] Contract test for POST /admin/users at `src/Asaph.AI/Asaph.AI.Infrastructure.IntegrationTests/Api/AdminEndpointTests.cs`

### Use Cases for User Story 5

- [ ] **T181** [US5] Create ApproveSongRequestRequest at `src/Asaph.AI/Asaph.AI.Core/UseCases/ApproveSongRequest/ApproveSongRequestRequest.cs` with requestId, songDetails (type, keys, tempo, tags)
- [ ] **T182** [US5] Create ApproveSongRequestResponse at `src/Asaph.AI/Asaph.AI.Core/UseCases/ApproveSongRequest/ApproveSongRequestResponse.cs` with songId, status
- [ ] **T183** [US5] Create IApproveSongRequestBoundary at `src/Asaph.AI/Asaph.AI.Core/UseCases/ApproveSongRequest/IApproveSongRequestBoundary.cs`
- [ ] **T184** [US5] Implement ApproveSongRequestInteractor at `src/Asaph.AI/Asaph.AI.Core/UseCases/ApproveSongRequest/ApproveSongRequestInteractor.cs` updating status to Approved, creating Song entity

### API for User Story 5

- [ ] **T185** [US5] Add POST /songs/requests/{requestId}/approve endpoint to SongsEndpoints using MapPost with .RequireAuthorization("Grandmaster")
- [ ] **T186** [US5] Create admin endpoints in `src/Asaph.AI/Asaph.AI.Api/Endpoints/AdminEndpoints.cs` with Grandmaster authorization policy
- [ ] **T187** [US5] Add POST /admin/songs endpoint to AdminEndpoints using MapPost for direct song addition
- [ ] **T188** [US5] Add POST /admin/users endpoint to AdminEndpoints using MapPost for creating song directors
- [ ] **T189** [US5] Add PUT /admin/configuration endpoint to AdminEndpoints using MapPut for updating system settings
- [ ] **T190** [US5] Implement ApproveSongRequestPresenter at `src/Asaph.AI/Asaph.AI.Api/Presenters/ApproveSongRequest/ApproveSongRequestPresenter.cs` returning chat message with approval result

### UI for User Story 5

- [ ] **T191** [US5] Add Grandmaster admin flows to Chat.razor: "Approve request for [song]", "Add new song director", "Update office email to [email]"
- [ ] **T192** [US5] Create admin notification system in Chat.razor showing pending requests to Grandmasters

### DI Registration for User Story 5

- [ ] **T193** [US5] Register US5 services in Bootstrapper: ApproveSongRequestInteractor

**Checkpoint**: Grandmasters can approve song requests, manage users, and configure system settings via chat

---

## Phase 8: User Story 4 - Song Index and Best Practices Intelligence (Priority: P2)

**Goal**: System maintains comprehensive song index with metadata and applies worship planning best practices for intelligent suggestions.

**Independent Test**: System can retrieve song information accurately, track last usage dates, flag violations (repetition within 4 weeks, key mismatches), and explain reasoning to users.

### Tests for User Story 4 (TDD - Write First) ⚠️

- [ ] **T194** [P] [US4] Unit test for GetSongSuggestionsInteractor at `src/Asaph.AI/Asaph.AI.Core.UnitTests/UseCases/GetSongSuggestions/GetSongSuggestionsInteractorTests.cs`
- [ ] **T195** [P] [US4] Integration test for best practices validation logic at `src/Asaph.AI/Asaph.AI.Infrastructure.IntegrationTests/AgentFramework/BestPracticesTests.cs`
- [ ] **T196** [P] [US4] Contract test for GET /songs at `src/Asaph.AI/Asaph.AI.Infrastructure.IntegrationTests/Api/SongsEndpointTests.cs`

### Use Cases for User Story 4

- [ ] **T197** [US4] Create GetSongSuggestionsRequest at `src/Asaph.AI/Asaph.AI.Core/UseCases/GetSongSuggestions/GetSongSuggestionsRequest.cs` with filters (type, tags, excludeRecent)
- [ ] **T198** [US4] Create GetSongSuggestionsResponse at `src/Asaph.AI/Asaph.AI.Core/UseCases/GetSongSuggestions/GetSongSuggestionsResponse.cs` with song list, rationale
- [ ] **T199** [US4] Create IGetSongSuggestionsBoundary at `src/Asaph.AI/Asaph.AI.Core/UseCases/GetSongSuggestions/IGetSongSuggestionsBoundary.cs`
- [ ] **T200** [US4] Implement GetSongSuggestionsInteractor at `src/Asaph.AI/Asaph.AI.Core/UseCases/GetSongSuggestions/GetSongSuggestionsInteractor.cs` querying by type/tags, filtering 4-week window

### Infrastructure for User Story 4

- [ ] **T201** [US4] Enhance ValidationAgent at `src/Asaph.AI/Asaph.AI.Infrastructure.AgentFramework/Agents/ValidationAgent.cs` with best practices rules (4-week repetition, key transitions, tempo flow, familiarity balance)
- [ ] **T202** [US4] Add explanation logic to SongSuggestionAgent returning rationale for each suggestion

### API for User Story 4

- [ ] **T203** [US4] Add GET /songs endpoint to SongsEndpoints using MapGet with filters (type, tag, status)
- [ ] **T204** [US4] Add GET /songs/{songId} endpoint to SongsEndpoints using MapGet for song details
- [ ] **T205** [US4] Add violation detection to FinalizePlanInteractor with severity levels (warning vs. info)

### DI Registration for User Story 4

- [ ] **T206** [US4] Register US4 services in Bootstrapper: GetSongSuggestionsInteractor

**Checkpoint**: Song suggestions are intelligent with best practices enforcement and explanations

---

## Phase 9: Polish & Cross-Cutting Concerns

**Purpose**: Refinements affecting multiple user stories

- [ ] **T207** [P] [Polish] Add XML documentation comments to all public APIs in Core project
- [ ] **T208** [P] [Polish] Update README.md at repository root with project overview, setup instructions
- [ ] **T209** [P] [Polish] Verify quickstart.md accuracy and add troubleshooting section
- [ ] **T210** [P] [Polish] Add OpenAPI descriptions to all minimal API endpoints using .WithOpenApi() and .WithDescription()
- [ ] **T211** [Polish] Code review and refactoring for SOLID principles and elegance
- [ ] **T212** [Polish] Performance optimization: verify chat response <2s p95, AI suggestions <5s p95, DB queries <200ms p95
- [ ] **T213** [Polish] Security hardening: verify role-based authorization, input validation, CORS configuration
- [ ] **T214** [Polish] Run Snyk/Dependabot vulnerability scanning and address critical issues
- [ ] **T215** [Polish] Run static analysis (StyleCop, Roslyn) and address all warnings
- [ ] **T216** [Polish] Verify code coverage ≥80% for Core project using coverlet
- [ ] **T217** [Polish] Add error handling edge cases: empty song index, AI unavailable, session expiration
- [ ] **T218** [Polish] Add accessibility testing (WCAG 2.1 Level AA) for Blazor Hybrid UI
- [ ] **T219** [Polish] Optimize mobile-first responsive design and chat interface UX
- [ ] **T220** [Polish] Create user manual for Song Directors and Grandmasters
- [ ] **T221** [Polish] Create admin guide for church IT administrators

**Checkpoint**: Application is polished, documented, and production-ready

---

## Phase 10: Infrastructure Provisioning & Deployment

**Purpose**: Provision Azure infrastructure and deploy application to cloud

- [ ] **T222** [Deploy] Initialize Terraform backend: create Azure Storage Account for state management using Azure CLI (one-time manual setup: create resource group, storage account with Service Endpoint, blob container, configure firewall with default_action=Deny and bypass=AzureServices, enable blob versioning, assign Storage Blob Data Contributor role to Workload Identity Federation service principal)
- [ ] **T223** [Deploy] Run `terraform init` in `infra/terraform/environments/dev/` to initialize providers and modules
- [ ] **T224** [Deploy] Run `terraform plan` to preview infrastructure changes and verify configuration
- [ ] **T225** [Deploy] Run `terraform apply` to provision Azure resources (Cosmos DB, Redis, App Services, Application Insights, OpenAI, Key Vault)
- [ ] **T226** [Deploy] Verify all Azure resources are created successfully using Azure Portal or Azure CLI
- [ ] **T227** [Deploy] Configure App Service system-assigned Managed Identity and assign RBAC roles (Cosmos DB Data Contributor, Redis Contributor, Cognitive Services User, Communication Services Contributor)
- [ ] **T228** [Deploy] Configure App Service application settings with Azure resource endpoints (no secrets needed with Managed Identity)
- [ ] **T229** [Deploy] Build API project for release: `dotnet publish src/Asaph.AI/Asaph.AI.Api -c Release -o publish/api`
- [ ] **T230** [Deploy] Build UI project for release: `dotnet publish src/Asaph.AI/Asaph.AI.Web.Maui -c Release -o publish/ui -f net10.0`
- [ ] **T231** [Deploy] Deploy API to Azure App Service using `az webapp deploy` or GitHub Actions
- [ ] **T232** [Deploy] Deploy UI to Azure App Service using `az webapp deploy` or GitHub Actions
- [ ] **T233** [Deploy] Run Cosmos DB container initialization script against provisioned database
- [ ] **T234** [Deploy] Run database seeding script to populate initial data (1 church, 2 users, 50 songs)
- [ ] **T235** [Deploy] Verify health check endpoints for API (Cosmos, Redis, Agent Framework)
- [ ] **T236** [Deploy] Test end-to-end workflow: login → start planning session → chat with AI → finalize plan → send email
- [ ] **T237** [Deploy] Configure custom domain and SSL certificate for production
- [ ] **T238** [Deploy] Set up Application Insights alerts for errors, performance degradation, availability
- [ ] **T239** [Deploy] Document deployment process in `infra/DEPLOYMENT.md` with runbook for troubleshooting

**Checkpoint**: Application deployed to Azure, infrastructure provisioned, end-to-end workflow validated

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies - can start immediately
- **Foundational (Phase 2)**: Depends on Setup completion - **BLOCKS all user stories**
- **User Story 6 - Authentication (Phase 3)**: Depends on Foundational - **BLOCKS all other user stories** (authentication required)
- **User Stories 1, 2, 3, 4, 5 (Phases 4-8)**: All depend on US6 authentication
  - **US1 (Phase 4)**: Can start after US6 - Core planning capability
  - **US2 (Phase 5)**: Can start after US1 (references service plans) - Completes MVP
  - **US3 (Phase 6)**: Can start after US6 - Independent (song requests)
  - **US4 (Phase 7)**: Can start after US1 (enhances suggestions) - Intelligence layer
  - **US5 (Phase 8)**: Can start after US3 (approves requests) - Admin features
- **Polish (Phase 9)**: Depends on desired user stories being complete

### User Story Priority Order (Recommended)

**MVP (Must Have)**:
1. US6 - Authentication (P1) - Enables everything else
2. US1 - Interactive Planning (P1) - Core value proposition
3. US2 - Finalize & Email (P1) - Completes workflow

**Post-MVP (Nice to Have)**:
4. US3 - Song Requests (P2) - Extends catalog
5. US5 - Admin (P2) - Approves requests, manages system
6. US4 - Intelligence (P2) - Enhances suggestions

### Within Each User Story

1. **Tests FIRST** (TDD): Write failing tests before implementation
2. **Domain Models**: Create entities and value objects
3. **Use Case Interactors**: Implement business logic
4. **Infrastructure**: Implement repositories, external services
5. **API**: Implement minimal API endpoints and presenters
6. **UI**: Implement Blazor components and pages
7. **DI Registration**: Wire up services
8. **Verify Tests Pass**: Ensure green tests before moving on

### Parallel Opportunities

**Within Setup (Phase 1)**:
- T001-T006 (build configuration files) can run in parallel
- T013-T016 (infrastructure projects) can run in parallel

**Within Foundational (Phase 2)**:
- T043-T049 (core domain foundation) can run in parallel
- T053-T060 (external interfaces) can run in parallel
- T065-T066 (middleware) can run in parallel

**Within Each User Story**:
- All tests for a story can run in parallel (marked [P])
- All domain models for a story can run in parallel (marked [P])
- All infrastructure components for a story can run in parallel (marked [P])
- All Blazor components can run in parallel (marked [P])

**Across User Stories** (after US6 completes):
- With multiple developers:
  - Developer A: US1 (Phase 4)
  - Developer B: US3 (Phase 6) - Independent from US1
  - After US1 completes → Developer C: US2 (Phase 5)
  - After US3 completes → US5 (Phase 8)
  - After US1 completes → US4 (Phase 7)

---

## Parallel Example: User Story 1

```bash
# Launch all tests for User Story 1 together:
Task T080: Unit test for ServicePlan aggregate
Task T081: Unit test for Song aggregate
Task T082: Unit test for SongSlot entity
Task T083: Unit test for StartPlanningSessionInteractor
Task T084: Unit test for ProcessChatMessageInteractor

# Launch all domain models together:
Task T091: Create ServicePlanId value object
Task T092: Create ServiceDate value object
Task T093: Create ServicePlanStatus enum
Task T094: Create SongId value object
Task T095: Create SongType enum
Task T096: Create SongStatus enum

# Launch all Blazor components together:
Task T124: Create ChatMessage.razor
Task T125: Create ChatInput.razor
Task T126: Create ConversationHeader.razor
Task T127: Create SuggestionChips.razor
Task T128: Create ServicePlanPreview.razor
Task T129: Create TypingIndicator.razor
Task T130: Create SongPreviewCard.razor
Task T131: Create ViolationAlert.razor
```

---

## Implementation Strategy

### MVP First (Minimum Viable Product)

**Goal**: Deliver core value with US6 + US1 + US2

1. Complete **Phase 1: Setup** (T001-T024)
2. Complete **Phase 2: Foundational** (T025-T058) - CRITICAL, blocks everything
3. Complete **Phase 3: US6 Authentication** (T059-T079)
4. Complete **Phase 4: US1 Interactive Planning** (T080-T135)
5. Complete **Phase 5: US2 Finalize & Email** (T136-T159)
6. **STOP and VALIDATE**: Test complete planning workflow end-to-end
7. Deploy to staging, demo to stakeholders, gather feedback

**MVP Scope**: Song directors can authenticate, plan services with AI, and email finalized plans. Total tasks: ~159

### Incremental Delivery

After MVP, add features incrementally:

1. **MVP Deployed** → US6 + US1 + US2 working
2. Add **US3: Song Requests** (T160-T176) → Deploy
3. Add **US5: Admin** (T177-T193) → Deploy (enables request approvals)
4. Add **US4: Intelligence** (T194-T206) → Deploy (enhances suggestions)
5. Add **Phase 9: Polish** (T207-T221) → Production ready

Each increment is independently testable and deployable.

### Parallel Team Strategy

With **3 developers** after Foundation completes:

1. **All together**: Phase 1 (Setup) + Phase 2 (Foundational)
2. **All together**: Phase 3 (US6 Authentication) - blocks other work
3. **Split after US6**:
   - **Dev A**: Phase 4 (US1 Interactive Planning)
   - **Dev B**: Phase 6 (US3 Song Requests) - independent
   - **Dev C**: Documentation, test data, infrastructure refinement
4. **After US1 completes**:
   - **Dev A**: Phase 5 (US2 Finalize & Email) - depends on US1
   - **Dev B**: Continues US3
   - **Dev C**: Phase 7 (US4 Intelligence) - enhances US1
5. **After US3 completes**:
   - **Dev B**: Phase 8 (US5 Admin) - approves US3 requests
6. **All together**: Phase 9 (Polish)

---

## Summary

**Total Tasks**: 256  
**Setup Phase**: 41 tasks (includes 17 Terraform IaC tasks, uses Managed Identity instead of Key Vault)  
**Foundational Phase**: 34 tasks (CRITICAL - blocks all stories)  
**User Story 6 (Auth)**: 21 tasks (P1, MVP - blocks all stories)  
**User Story 1 (Planning)**: 56 tasks (P1, MVP - core value)  
**User Story 2 (Finalize)**: 24 tasks (P1, MVP - completes workflow)  
**User Story 3 (Requests)**: 17 tasks (P2, post-MVP)  
**User Story 5 (Admin)**: 17 tasks (P2, post-MVP)  
**User Story 4 (Intelligence)**: 13 tasks (P2, post-MVP)  
**Polish Phase**: 15 tasks  
**Deployment Phase**: 17 tasks (infrastructure provisioning + deployment with Managed Identity)

**MVP Scope**: Phases 1-5 (176 tasks) → Setup (with IaC) + Foundational + US6 + US1 + US2  
**Full Feature Set**: All 256 tasks  
**User Story 6 (Auth)**: 21 tasks (P1, MVP - blocks all stories)  
**User Story 1 (Planning)**: 56 tasks (P1, MVP - core value)  
**User Story 2 (Finalize)**: 24 tasks (P1, MVP - completes workflow)  
**User Story 3 (Requests)**: 17 tasks (P2, post-MVP)  
**User Story 5 (Admin)**: 17 tasks (P2, post-MVP)  
**User Story 4 (Intelligence)**: 13 tasks (P2, post-MVP)  
**Polish Phase**: 15 tasks  
**Deployment Phase**: 17 tasks (infrastructure provisioning + deployment with Managed Identity)

**MVP Scope**: Phases 1-5 (176 tasks) → Setup (with IaC) + Foundational + US6 + US1 + US2  
**Full Feature Set**: All 256 tasks  

**Parallel Opportunities**: 80+ tasks marked [P] for concurrent execution  

**Independent Test Criteria**:
- **US6**: Users can authenticate and access role-appropriate features
- **US1**: Song directors can complete full planning session with AI
- **US2**: Song directors can finalize and email service plans
- **US3**: Song directors can request new songs for approval
- **US5**: Grandmasters can approve requests and manage system
- **US4**: AI provides intelligent suggestions with best practices

**Suggested MVP**: US6 + US1 + US2 (authentication, planning, finalization) for immediate value delivery.
