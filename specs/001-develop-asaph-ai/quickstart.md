# Quickstart: Asaph.AI Development Setup

**Feature**: Asaph.AI - AI-Powered Worship Service Planning  
**Last Updated**: 2025-10-10

## Prerequisites

### Required Software
- **.NET 10 SDK (Preview)**: [Download](https://dotnet.microsoft.com/download/dotnet/10.0)
- **Visual Studio 2025 Preview** or **VS Code** with C# Dev Kit
- **Git**: For source control
- **Azure CLI**: For local Azure service emulation
- **Docker Desktop**: For Redis and Cosmos emulator

### Azure Services (for production)
- Azure Cosmos DB account (NoSQL API)
- Azure Managed Redis instance
- Azure Communication Services (for email)
- Azure Entra ID (for authentication)
- Azure OpenAI Service (for AI agents)

### Local Development Tools
- **Azure Cosmos DB Emulator**: [Download](https://learn.microsoft.com/azure/cosmos-db/local-emulator)
- **Redis Stack (Docker)**: For local Redis testing

---

## Step 1: Clone the Repository

```powershell
git clone https://github.com/your-org/asaph-ai.git
cd asaph-ai
```

---

## Step 2: Install .NET 10 Preview

```powershell
# Verify .NET 10 installation
dotnet --version
# Expected output: 10.0.x

# If not installed, download from:
# https://dotnet.microsoft.com/download/dotnet/10.0
```

---

## Step 3: Set Up Local Services

### Option A: Docker Compose (Recommended)

Create `docker-compose.yml` in the root:

```yaml
version: '3.8'
services:
  redis:
    image: redis/redis-stack:latest
    ports:
      - "6379:6379"
      - "8001:8001"  # RedisInsight UI
    environment:
      - REDIS_ARGS=--requirepass localpassword

  cosmos:
    image: mcr.microsoft.com/cosmosdb/linux/azure-cosmos-emulator:latest
    ports:
      - "8081:8081"
      - "10250-10255:10250-10255"
    environment:
      - AZURE_COSMOS_EMULATOR_PARTITION_COUNT=10
      - AZURE_COSMOS_EMULATOR_ENABLE_DATA_PERSISTENCE=true
    volumes:
      - cosmos-data:/data

volumes:
  cosmos-data:
```

Start services:
```powershell
docker-compose up -d
```

### Option B: Manual Setup

**Redis**:
```powershell
docker run -d --name redis-local -p 6379:6379 redis/redis-stack:latest
```

**Cosmos DB Emulator**:
- Download and install from [Microsoft Learn](https://learn.microsoft.com/azure/cosmos-db/local-emulator)
- Start emulator (defaults to https://localhost:8081)

---

## Step 4: Configure User Secrets

Store connection strings securely using .NET User Secrets:

```powershell
cd src/Asaph.AI.Bootstrapper

# Initialize user secrets
dotnet user-secrets init

# Cosmos DB (local emulator)
dotnet user-secrets set "CosmosDb:AccountEndpoint" "https://localhost:8081"
dotnet user-secrets set "CosmosDb:AccountKey" "C2y6yDjf5/R+ob0N8A7Cgv30VRDJIWEHLM+4QDU5DE2nQ9nDuVTqobD4b8mGGyPMbIZnqyMsEcaGQy67XIw/Jw=="

# Redis (local)
dotnet user-secrets set "Redis:ConnectionString" "localhost:6379,password=localpassword"

# Azure OpenAI (requires Azure account)
dotnet user-secrets set "AzureOpenAI:Endpoint" "https://your-resource.openai.azure.com/"
dotnet user-secrets set "AzureOpenAI:ApiKey" "your-api-key"
dotnet user-secrets set "AzureOpenAI:DeploymentName" "gpt-4"

# Email (Azure Communication Services - requires Azure account)
dotnet user-secrets set "Email:ConnectionString" "endpoint=https://your-resource.communication.azure.com/;accesskey=..."
dotnet user-secrets set "Email:SenderAddress" "asaphai@yourdomain.com"
```

---

## Step 5: Build the Solution

```powershell
# Restore dependencies
dotnet restore

# Build solution
dotnet build

# Verify build
dotnet build --configuration Release
```

Expected output:
```
Build succeeded.
    0 Warning(s)
    0 Error(s)
```

---

## Step 6: Initialize Database

Run the database seeding script to create Cosmos containers and seed data:

```powershell
cd src/Asaph.AI.Infrastructure.Persistence

# Run migrations
dotnet run --project ../Asaph.AI.Bootstrapper -- db migrate

# Seed sample data (50 songs, 2 users, 1 church)
dotnet run --project ../Asaph.AI.Bootstrapper -- db seed
```

This creates:
- **Database**: `AsaphAI`
- **Containers**: `ServicePlans`, `Songs`, `Users`, `SongRequests`, `Configuration`
- **Sample Data**:
  - 50 songs (hymns, choruses, bridge songs)
  - 2 users: Song Director (`director@test.com`) and Grandmaster (`grandmaster@test.com`)
  - 1 church configuration

---

## Step 7: Run Tests

```powershell
# Run all unit tests
dotnet test tests/Asaph.AI.Core.Tests

# Run all integration tests (requires local services)
dotnet test tests/Asaph.AI.Integration.Tests

# Run tests with coverage
dotnet test /p:CollectCoverage=true /p:CoverletOutputFormat=lcov
```

Expected coverage: **80%+** per Constitution requirements.

---

## Step 8: Run the Application

### Option A: Blazor Hybrid (MAUI) - Web

```powershell
cd src/Asaph.AI.MAUI.Web

# Run in development mode
dotnet run

# Or use Visual Studio:
# F5 to start debugging
```

Navigate to: `https://localhost:7001`

### Option B: Command-Line Testing

```powershell
cd src/Asaph.AI.Bootstrapper

# Start planning session (interactive)
dotnet run -- plan start --service-date 2025-11-03

# List songs
dotnet run -- songs list --type Hymn

# Request a new song
dotnet run -- songs request --title "Amazing Grace" --type Hymn
```

---

## Step 9: Verify Setup

### Check Cosmos DB
1. Open Cosmos DB Emulator Data Explorer: https://localhost:8081/_explorer/index.html
2. Navigate to `AsaphAI` database
3. Verify containers: `ServicePlans`, `Songs`, `Users`, `SongRequests`, `Configuration`
4. Query songs: `SELECT * FROM Songs s WHERE s.status = 'Active'`

### Check Redis
1. Open RedisInsight UI: http://localhost:8001
2. Connect to `localhost:6379` (password: `localpassword`)
3. Verify connection: Run `PING` command (should return `PONG`)

### Check Application
1. Open browser to: https://localhost:7001
2. Log in with test credentials:
   - **Song Director**: `director@test.com`
   - **Grandmaster**: `grandmaster@test.com`
3. Start a planning session for a future date
4. Verify chat interface responds

---

## Step 10: Development Workflow

### TDD Workflow (per Constitution)
1. **Write failing test** in `tests/Asaph.AI.Core.Tests`
2. **Run test** (should fail): `dotnet test`
3. **Implement code** in `src/Asaph.AI.Core`
4. **Run test** (should pass): `dotnet test`
5. **Refactor** and repeat

Example:
```csharp
// tests/Asaph.AI.Core.Tests/Domain/ServicePlanTests.cs
[Fact]
public void ServicePlan_ShouldRequireAtLeastThreeSongs_WhenApproving()
{
    // Arrange
    var plan = ServicePlan.Create(DateTime.Now.AddDays(7));
    plan.AddSong(song1);
    plan.AddSong(song2);
    
    // Act
    var result = plan.Approve(grandmasterId);
    
    // Assert
    result.IsFailed.Should().BeTrue();
    result.Errors.First().Message.Should().Contain("at least 3 songs");
}
```

### Running the Agent Framework
```powershell
# Test agent definitions
cd src/Asaph.AI.Infrastructure.AI

# Validate agent YAML
dotnet run --project ../Asaph.AI.Bootstrapper -- agent validate planning-agent.yml

# Test agent conversation
dotnet run --project ../Asaph.AI.Bootstrapper -- agent test planning-agent.yml --message "Plan for November 3rd"
```

---

## Troubleshooting

### Issue: Cosmos DB Emulator Certificate Error
**Solution**: Trust the emulator certificate
```powershell
# PowerShell (Run as Administrator)
$cert = Get-ChildItem -Path cert:\LocalMachine\My | Where-Object {$_.FriendlyName -eq "DocumentDbEmulatorCertificate"}
Export-Certificate -Cert $cert -FilePath "$env:TEMP\cosmos-cert.cer"
Import-Certificate -FilePath "$env:TEMP\cosmos-cert.cer" -CertStoreLocation cert:\CurrentUser\Root
```

### Issue: Redis Connection Timeout
**Solution**: Verify Docker container is running
```powershell
docker ps | findstr redis
# If not running:
docker start redis-local
```

### Issue: .NET 10 SDK Not Found
**Solution**: Verify global.json targets correct SDK version
```json
// global.json
{
  "sdk": {
    "version": "10.0.0",
    "rollForward": "latestFeature"
  }
}
```

### Issue: Agent Framework Package Not Found
**Solution**: Add preview NuGet feed
```powershell
dotnet nuget add source https://pkgs.dev.azure.com/dnceng/public/_packaging/dotnet-tools/nuget/v3/index.json -n dotnet-tools
```

---

## Next Steps

1. **Read the Architecture**: Review `specs/001-develop-asaph-ai/plan.md`
2. **Review Data Model**: Read `specs/001-develop-asaph-ai/data-model.md`
3. **Explore API Contracts**: Check `specs/001-develop-asaph-ai/contracts/`
4. **Run Example Scenarios**: Follow `docs/examples.md`
5. **Contribute**: Review `CONTRIBUTING.md` for coding standards

---

## Useful Commands

### Development
```powershell
# Watch mode (auto-rebuild on changes)
dotnet watch run --project src/Asaph.AI.MAUI.Web

# Format code
dotnet format

# Analyze code
dotnet build /p:EnforceCodeStyleInBuild=true /p:TreatWarningsAsErrors=true
```

### Testing
```powershell
# Run tests in watch mode
dotnet watch test tests/Asaph.AI.Core.Tests

# Run specific test
dotnet test --filter "FullyQualifiedName~ServicePlanTests.ShouldRequireAtLeastThreeSongs"

# Generate coverage report
dotnet test /p:CollectCoverage=true /p:CoverletOutput=./coverage/ /p:CoverletOutputFormat=html
```

### Database
```powershell
# Reset database
dotnet run --project src/Asaph.AI.Bootstrapper -- db reset

# Export seed data
dotnet run --project src/Asaph.AI.Bootstrapper -- db export --output seed-data.json

# Import seed data
dotnet run --project src/Asaph.AI.Bootstrapper -- db import --input seed-data.json
```

---

## Resources

- **Microsoft Agent Framework**: https://devblogs.microsoft.com/dotnet/demystifying-retrieval-augmented-generation-with-dotnet/
- **Azure Cosmos NoSQL**: https://learn.microsoft.com/azure/cosmos-db/nosql/
- **Azure Managed Redis**: https://learn.microsoft.com/azure/azure-cache-for-redis/
- **Blazor Hybrid**: https://learn.microsoft.com/aspnet/core/blazor/hybrid/
- **Clean Architecture**: https://github.com/jasontaylordev/CleanArchitecture
- **FluentResults**: https://github.com/altmann/FluentResults
- **Polly**: https://www.pollydocs.org/

---

## Support

For issues or questions:
- **GitHub Issues**: https://github.com/your-org/asaph-ai/issues
- **Team Chat**: #asaph-ai-dev channel
- **Documentation**: See `docs/` folder
