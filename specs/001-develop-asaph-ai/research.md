# Research: Asaph.AI Technical Decisions

**Feature**: Asaph.AI - AI-Powered Worship Service Planning  
**Date**: 2025-10-10  
**Phase**: 0 - Research & Technology Validation

## Overview

This document captures research findings and technical decisions for implementing Asaph.AI using cutting-edge .NET technologies including Microsoft Agent Framework (preview), Azure Cosmos NoSQL, Azure Managed Redis, and Blazor Hybrid.

---

## 1. Microsoft Agent Framework Integration

### Decision
Use Microsoft Agent Framework (preview) for AI orchestration with multi-agent patterns for planning, song suggestion, and validation.

### Rationale
- **Unified Stack**: Combines Semantic Kernel's enterprise readiness with AutoGen's multi-agent orchestration
- **Open Standards**: Built-in support for MCP (Model Context Protocol), A2A (Agent-to-Agent), and OpenAPI
- **Production Ready**: Includes observability (OpenTelemetry), security (Azure AI Content Safety), and durability (long-running workflows)
- **Declarative Agents**: YAML/JSON-based agent definitions enable version control and team collaboration
- **Memory Management**: Pluggable memory modules with native Redis support for conversation state
- **Human-in-Loop**: Built-in approval workflow for sensitive operations (perfect for Grandmaster approvals)

### Implementation Approach
```csharp
// Agent definitions (YAML)
// planning-agent.yml
name: PlanningAgent
description: "Orchestrates worship service planning conversations"
model: azure-openai://gpt-4
tools:
  - get_song_suggestions
  - validate_service_plan
  - check_repetition
memory:
  provider: redis
  retention: 30days

// Multi-agent orchestration
var planningAgent = await AgentBuilder
    .FromYaml("planning-agent.yml")
    .WithMemory(redisMemoryService)
    .Build();

var suggestionAgent = await AgentBuilder
    .FromYaml("song-suggestion-agent.yml")
    .Build();

var validationAgent = await AgentBuilder
    .FromYaml("validation-agent.yml")
    .Build();

// Handoff orchestration pattern
var workflow = new WorkflowBuilder()
    .Start(planningAgent)
    .Handoff(suggestionAgent, when: "needs song suggestions")
    .Handoff(validationAgent, when: "validating plan")
    .Build();
```

### Alternatives Considered
- **Semantic Kernel Only**: Lacks native multi-agent orchestration, would require custom coordination logic
- **AutoGen Only**: Experimental status, lacks enterprise-grade observability and security
- **LangChain (Python)**: Would require Python runtime, no native .NET integration, doesn't align with C# 14/.NET 10 stack

### Best Practices
- Use declarative YAML agent definitions for maintainability
- Implement OpenTelemetry tracing for all agent interactions
- Enable Azure AI Content Safety filters for user-generated content
- Use structured message types (ChatMessage with explicit roles)
- Implement checkpointing for long-running planning sessions
- Leverage A2A protocol for agent collaboration

### Migration Path
Agent Framework is the evolution of Semantic Kernel + AutoGen. When moving from preview to stable:
- Agent definitions remain compatible (YAML/JSON)
- Core abstractions (IAgent, WorkflowBuilder) are stable
- Memory providers (Redis) continue to work
- OpenTelemetry integration is production-ready now

---

## 2. Azure Managed Redis for Conversation Memory

### Decision
Use Azure Managed Redis as the memory module for Agent Framework conversation state, session management, and caching.

### Rationale
- **Native Agent Framework Support**: First-class integration with pluggable memory modules
- **Performance**: Sub-millisecond latency for conversation context retrieval
- **Scalability**: Supports 100+ concurrent planning sessions
- **Managed Service**: Azure handles patching, scaling, and high availability
- **Token Credential Auth**: Secure authentication via Azure Identity (no connection strings)
- **Data Structures**: Rich support for conversation threads, user sessions, and temporal data

### Implementation Approach
```csharp
// Redis configuration with Azure Identity
var configurationOptions = await ConfigurationOptions
    .Parse("cachename.redis.azure.net:10000")
    .ConfigureForAzureWithTokenCredentialAsync(new DefaultAzureCredential());

var redisConnection = await ConnectionMultiplexer.ConnectAsync(configurationOptions);
var redis = redisConnection.GetDatabase();

// Conversation memory service
public class RedisConversationMemoryService : IConversationMemoryService
{
    private readonly IDatabase _redis;
    
    public async Task SaveConversationTurnAsync(string sessionId, ChatMessage message)
    {
        var key = $"session:{sessionId}:messages";
        var value = JsonSerializer.Serialize(message);
        await _redis.ListRightPushAsync(key, value);
        await _redis.KeyExpireAsync(key, TimeSpan.FromDays(30));
    }
    
    public async Task<List<ChatMessage>> GetConversationHistoryAsync(string sessionId)
    {
        var key = $"session:{sessionId}:messages";
        var values = await _redis.ListRangeAsync(key);
        return values.Select(v => JsonSerializer.Deserialize<ChatMessage>(v)).ToList();
    }
}
```

### Alternatives Considered
- **Pinecone/Qdrant**: Vector databases optimized for semantic search, overkill for simple conversation memory
- **Azure AI Search**: Designed for document search, not real-time session management
- **In-Memory (MemoryCache)**: No persistence, doesn't survive restarts, can't scale across instances

### Best Practices
- Use consistent key naming conventions: `session:{sessionId}:messages`
- Set TTL (30 days) on all conversation keys for automatic cleanup
- Use ListRightPush/ListRange for ordered message history
- Implement connection pooling via ConnectionMultiplexer
- Use async/await for all Redis operations
- Monitor Redis metrics (hit rate, evictions) via Azure Monitor

### Performance Considerations
- Conversation retrieval: <10ms p99 with proper indexing
- Session creation: <5ms for key initialization
- Memory footprint: ~1KB per conversation turn, 30KB per 30-message session
- Concurrent sessions: 1000+ with Standard tier (6GB)

---

## 3. Azure Cosmos NoSQL for Data Persistence

### Decision
Use Azure Cosmos NoSQL API for storing service plans, songs, users, song requests, and system configuration.

### Rationale
- **Schema Flexibility**: JSON documents support evolving domain models (songs with multiple keys, dynamic metadata)
- **Global Distribution**: Multi-region writes for high availability
- **Automatic Indexing**: Fast queries without manual index management
- **Partition Strategy**: Natural partitioning by church/organization ID for multi-tenant isolation
- **Strong Consistency**: Guarantees for critical operations (song request approval, service plan finalization)
- **Change Feed**: Event-driven patterns for notifications (song approved → notify director)

### Partition Strategy
```csharp
// Partition by churchId (tenant isolation)
Container servicePlansContainer = database.GetContainer("ServicePlans");
// Partition key: /churchId
// Enables efficient queries: "Get all plans for church X"

Container songsContainer = database.GetContainer("Songs");
// Partition key: /churchId
// Isolates song indexes per church

Container usersContainer = database.GetContainer("Users");
// Partition key: /churchId
// Supports role queries: "Get all Grandmasters for church X"
```

### Implementation Approach
```csharp
public class ServicePlanRepository : IServicePlanRepository
{
    private readonly Container _container;
    
    public ServicePlanRepository(CosmosClient client)
    {
        _container = client.GetContainer("AsaphAI", "ServicePlans");
    }
    
    public async Task<ServicePlan?> GetByIdAsync(ServicePlanId id, string churchId)
    {
        try
        {
            var response = await _container.ReadItemAsync<ServicePlanDocument>(
                id.Value, 
                new PartitionKey(churchId));
            return response.Resource.ToDomain();
        }
        catch (CosmosException ex) when (ex.StatusCode == HttpStatusCode.NotFound)
        {
            return null;
        }
    }
    
    public async Task SaveAsync(ServicePlan plan, string churchId)
    {
        var document = ServicePlanDocument.FromDomain(plan, churchId);
        await _container.UpsertItemAsync(document, new PartitionKey(churchId));
    }
}
```

### Alternatives Considered
- **Azure SQL Database**: Relational schema less flexible for evolving domain models, JSON support exists but not native
- **MongoDB (Cosmos MongoDB API)**: Would work but NoSQL API is preferred for native Azure integration
- **Table Storage**: Too simple, lacks rich querying and indexing capabilities

### Best Practices
- Use partition keys aligned with query patterns (church ID)
- Implement optimistic concurrency with _etag
- Use async/await for all database operations
- Batch operations where possible (TransactionalBatch)
- Set TTL on ephemeral data (draft plans older than 90 days)
- Monitor RU/s consumption and optimize queries
- Use hierarchical partition keys for finer-grained isolation if needed

### Data Model Mapping
- **Domain Entities** → **Cosmos Documents** (with churchId partition key)
- Value objects serialized as nested JSON
- Aggregates stored as single documents (strong consistency within aggregate)
- Cross-aggregate queries use indexed properties

---

## 4. Blazor Hybrid (MAUI) for Cross-Platform UI

### Decision
Use Blazor Hybrid with .NET MAUI for UI, targeting web initially, with architecture for iOS/Android later.

### Rationale
- **Code Reuse**: 95%+ code sharing between web, iOS, and Android
- **Blazor Components**: Rich component ecosystem, reactive UI updates
- **Native Capabilities**: Access to device features (notifications, offline storage) when needed
- **Single Codebase**: Blazor Razor components work across all platforms
- **Hot Reload**: Fast development iteration
- **WebView2**: Modern rendering on Windows, WKWebView on iOS, WebView on Android

### Implementation Approach
```csharp
// MauiProgram.cs
public static class MauiProgram
{
    public static MauiApp CreateMauiApp()
    {
        var builder = MauiApp.CreateBuilder();
        builder
            .UseMauiApp<App>()
            .ConfigureFonts(fonts =>
            {
                fonts.AddFont("OpenSans-Regular.ttf", "OpenSansRegular");
            });

        // Add Blazor Hybrid
        builder.Services.AddMauiBlazorWebView();
        
        #if DEBUG
        builder.Services.AddBlazorWebViewDeveloperTools();
        #endif

        // Register Core + Infrastructure services
        builder.Services.AddAsaphAIServices();
        
        // Register presenters (presentation-layer specific)
        builder.Services.AddScoped<IStartPlanningSessionBoundary<ComponentBase>, 
            StartPlanningSessionPresenter>();
        
        return builder.Build();
    }
}

// Chat.razor (Blazor component)
@page "/chat"
@inject IUseCaseInteractor<ProcessChatMessageRequest, Task<ComponentBase>> ChatInteractor

<div class="chat-container">
    @foreach (var message in messages)
    {
        <ChatMessage Message="@message" />
    }
    
    <input @bind="userInput" @onkeypress="HandleKeyPress" />
    <button @onclick="SendMessage">Send</button>
</div>

@code {
    private List<ChatMessageViewModel> messages = new();
    private string userInput = "";
    
    private async Task SendMessage()
    {
        var request = new ProcessChatMessageRequest(sessionId, userInput);
        await ChatInteractor.HandleAsync(request);
        userInput = "";
    }
}
```

### Alternatives Considered
- **Separate Web (Blazor) + Mobile (MAUI)**: Duplicate code, harder to maintain consistency
- **React Native**: Different language/ecosystem, no .NET integration
- **Flutter**: Dart language, separate skill set from C#/.NET team
- **Native iOS/Android**: Maximum code duplication, slowest development

### Best Practices
- Use `@inject` for dependency injection in Razor components
- Implement `IDisposable` for components with subscriptions
- Use `StateHasChanged()` for manual UI updates
- Leverage Blazor's two-way binding (`@bind`)
- Use component lifecycle methods (`OnInitializedAsync`, `OnParametersSetAsync`)
- Separate concerns: components for UI, presenters for boundary implementation
- Use platform-specific code in `Platforms/` folders when needed

### Deployment Strategy
- **MVP (Web)**: Deploy MAUI Blazor Hybrid to web via Azure App Service
- **Future (Mobile)**: Publish to App Store and Google Play with same codebase
- **Offline Support**: Use MAUI native storage APIs for offline plan review

---

## 5. Authentication & Authorization

### Decision
Use Azure Entra ID (formerly Azure Active Directory) with role-based access control (RBAC) for Song Director and Grandmaster roles.

### Rationale
- **Enterprise Grade**: Proven authentication platform with MFA support
- **Role Management**: Native RBAC with custom roles
- **Token-Based**: JWT tokens for stateless authentication
- **Integration**: Native support in .NET MAUI and Blazor
- **Compliance**: Meets enterprise security requirements

### Implementation Approach
```csharp
// User entity with role
public class User : Entity
{
    public UserId Id { get; private set; }
    public EmailAddress Email { get; private set; }
    public UserRole Role { get; private set; } // SongDirector or Grandmaster
    
    public static Result<User> TryCreate(EmailAddress email, UserRole role)
    {
        // Validation logic
        return Result.Ok(new User(UserId.NewId(), email, role));
    }
}

// Authorization in use cases
public class ApproveSongRequestInteractor : IUseCaseInteractor<ApproveSongRequestRequest, Task>
{
    public async Task<Task> HandleAsync(ApproveSongRequestRequest request)
    {
        // Check user role
        if (request.User.Role != UserRole.Grandmaster)
            return _boundary.Unauthorized(new ApproveSongRequestResponse("Access denied"), Task.CompletedTask);
        
        // Proceed with approval logic
    }
}
```

### Alternatives Considered
- **Custom Auth**: More control but requires building/maintaining auth infrastructure
- **Auth0**: Third-party, adds external dependency and cost
- **IdentityServer**: .NET solution but more complex than needed for this scope

### Best Practices
- Store user roles in Cosmos (replicated from Entra ID)
- Validate roles in use case interactors (application layer)
- Use `[Authorize]` attributes in Blazor pages
- Implement token refresh logic in MAUI app
- Log all authorization failures for audit trail

---

## 6. Logging & Observability

### Decision
Use Serilog for structured logging with Azure Application Insights integration, and OpenTelemetry for Agent Framework tracing.

### Rationale
- **Structured Logs**: JSON-formatted logs with rich context (correlation IDs, user IDs, session IDs)
- **Sinks**: Multiple outputs (Console, Application Insights, File)
- **Performance**: Async logging, minimal overhead
- **OpenTelemetry**: Native Agent Framework integration for end-to-end tracing

### Implementation Approach
```csharp
// Configure Serilog
Log.Logger = new LoggerConfiguration()
    .MinimumLevel.Information()
    .Enrich.WithCorrelationId()
    .Enrich.WithProperty("Application", "Asaph.AI")
    .WriteTo.Console(new CompactJsonFormatter())
    .WriteTo.ApplicationInsights(telemetryConfig, TelemetryConverter.Traces)
    .CreateLogger();

// Usage in use case
_logger.Information("Planning session started for {@User} on {ServiceDate}", 
    request.UserId, request.ServiceDate);
```

### Best Practices
- Include correlation IDs in all log entries
- Log at appropriate levels (Debug, Information, Warning, Error)
- Avoid logging sensitive data (passwords, tokens)
- Use structured logging with named properties
- Enable OpenTelemetry for distributed tracing

---

## 7. Resilience & Error Handling

### Decision
Use Polly for resilience patterns (retry, circuit breaker, timeout) on all external service calls (Cosmos, Redis, Agent Framework, Email).

### Rationale
- **Transient Fault Handling**: Automatic retry with exponential backoff
- **Circuit Breaker**: Prevents cascading failures
- **Timeout**: Ensures operations don't hang indefinitely
- **Constitution Compliance**: Meets Resiliency principle requirements

### Implementation Approach
```csharp
// Retry policy for Cosmos
var retryPolicy = Policy
    .Handle<CosmosException>(ex => IsTransient(ex))
    .WaitAndRetryAsync(3, retryAttempt => TimeSpan.FromSeconds(Math.Pow(2, retryAttempt)));

// Circuit breaker for external AI calls
var circuitBreakerPolicy = Policy
    .Handle<HttpRequestException>()
    .CircuitBreakerAsync(5, TimeSpan.FromMinutes(1));

// Combined policy
var combinedPolicy = Policy.WrapAsync(retryPolicy, circuitBreakerPolicy);

await combinedPolicy.ExecuteAsync(async () => 
{
    return await _cosmosClient.ReadItemAsync(...);
});
```

### Best Practices
- Retry only transient errors (network timeouts, throttling)
- Don't retry non-transient errors (404, validation failures)
- Log all retry attempts
- Use different policies for different services
- Configure timeouts for all operations (no indefinite waits)

---

## 8. Email Delivery

### Decision
Use Azure Communication Services Email for sending service plans to church office.

### Rationale
- **Managed Service**: No SMTP server management
- **Deliverability**: High inbox placement rates
- **Tracking**: Delivery and open tracking
- **Templates**: HTML email templates
- **Cost**: Pay-per-email pricing

### Implementation Approach
```csharp
public class AzureCommunicationEmailService : IEmailService
{
    private readonly EmailClient _emailClient;
    
    public async Task SendServicePlanAsync(ServicePlan plan, EmailAddress officeEmail)
    {
        var emailMessage = new EmailMessage(
            senderAddress: "asaphai@contoso.com",
            recipientAddress: officeEmail.Value,
            content: new EmailContent("Service Plan for {plan.ServiceDate}")
            {
                Html = RenderServicePlanHtml(plan)
            });
        
        await _emailClient.SendAsync(emailMessage);
    }
}
```

### Alternatives Considered
- **SendGrid**: Third-party, requires separate account
- **SMTP (System.Net.Mail)**: Manual SMTP configuration, less reliable

### Best Practices
- Use HTML templates with embedded CSS
- Include plain-text alternative
- Log all email send attempts
- Implement retry logic for failed sends
- Don't block user on email delivery (async operation)

---

## Summary

All technical decisions align with the Constitution principles:
- **Elegance**: Clean Architecture with DDD, SOLID principles
- **Quality**: Static analysis, EditorConfig, XML docs, 80%+ coverage
- **Testing**: xUnit + Moq + FluentAssertions, TDD workflow
- **UX**: Chat interface, <2s response times, actionable errors
- **Resiliency**: Polly for retries/circuit breakers, Redis for reliability, OpenTelemetry for observability

The stack (C# 14/.NET 10, Agent Framework, Cosmos, Redis, Blazor Hybrid) provides a modern, scalable, and maintainable foundation for Asaph.AI.
