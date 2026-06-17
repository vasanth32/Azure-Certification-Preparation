# AI-200 GitHub Copilot Prompts (Phase-by-Phase, Section-by-Section)

For: .NET developer building the AI Customer Support API POC in VS Code with GitHub Copilot.

Use this file as a working prompt bank. Copy one prompt at a time into Copilot Chat in VS Code.

---

## How To Use This Prompt Pack

1. Open your project in VS Code.
2. Open Copilot Chat.
3. Paste one prompt from the relevant phase/section.
4. Run and test the generated code before moving to next prompt.
5. Commit after each successful milestone.

Prompt style used here:

- Role + goal
- Tech constraints (.NET 8, Azure SDK, clean architecture)
- Expected output (files, code, tests)
- Done criteria

---

## Phase 0 (Day 1-2): Environment + First Azure Deploy

Sections aligned: Setup baseline (before Section 8/9/10 work)

### Copilot Prompt 0.1 - Bootstrap API

```text
You are my senior .NET cloud mentor. Create a production-ready ASP.NET Core Web API (.NET 8) skeleton for an AI Customer Support API.
Requirements:
- Endpoints: GET /health and GET /info
- Use minimal APIs or controller-based API (choose one and explain why)
- Add structured logging
- Add appsettings for dev/prod
- Add README run steps
- Add xUnit basic health endpoint test
Return:
- Folder structure
- Full code for Program.cs and health/info endpoint
- Test file
- Commands to run locally
```

### Copilot Prompt 0.2 - Azure App Service Deploy Script

```text
Generate a PowerShell script to deploy my .NET 8 Web API to Azure App Service from VS Code.
Include:
- az login check
- resource group create
- app service plan create
- webapp create (Linux, dotnet 8)
- publish zip and deploy command
- output the app URL
Make script idempotent where possible and include comments.
```

### Manual Azure Portal Steps (Must Do)

- Create or verify subscription access.
- Portal path: Home > Resource groups > Create.
- Portal path: App Services > Create > Web App.
- Runtime stack: .NET 8.
- Region: pick closest to you.
- App Service Plan: Basic (B1) is fine for POC.
- After deployment, open App Service > Default domain and verify /health.

---

## Phase 1 (Week 1): Sections 8, 9, 10 (Fast Confidence)

## Section 8: Azure Functions (foundation first)

### Copilot Prompt 8.1 - Function Project Setup

```text
Create a .NET 8 isolated Azure Functions project structure for background document processing.
Need:
- One HTTP trigger: POST /functions/submit-document
- One placeholder queue trigger function
- Shared models folder
- Dependency injection setup
- local.settings.json template (no secrets)
Also provide commands to run with Azure Functions Core Tools.
```

### Copilot Prompt 8.2 - Reusable Validation and Correlation

```text
Refactor my ASP.NET API and Azure Function code to include:
- Correlation ID middleware
- Validation for document upload payload
- Unified error response model
- ILogger usage with scope including correlationId
Return exact code changes and file names.
```

### Manual Azure Portal Steps (Section 8)

- Portal path: Function App > Create.
- Publish: Code.
- Runtime: .NET.
- Hosting plan: Consumption (for POC).
- Enable Application Insights during creation.
- After deploy: Function App > Functions > verify functions are listed.

---

## Section 9: Security (Key Vault + App Config)

### Copilot Prompt 9.1 - Key Vault Integration

```text
Add Azure Key Vault secret loading to my .NET 8 Web API using DefaultAzureCredential.
Requirements:
- No hardcoded secrets
- Read PostgreSQL, Redis, and Cosmos connection values from Key Vault
- Fallback to local config only for Development
- Throw clear startup error if required secrets are missing in non-development
Return Program.cs updates and helper classes.
```

### Copilot Prompt 9.2 - Secure Configuration Pattern

```text
Design a secure configuration pattern for my API:
- IOptions classes for database settings
- Validation on startup
- Separate dev/prod config strategy
- Secret naming convention for Key Vault
Also generate a markdown table listing config keys and where they come from.
```

### Manual Azure Portal Steps (Section 9)

- Portal path: Key Vaults > Create.
- Add secrets manually:
  - PgConnectionString
  - RedisConnectionString
  - CosmosConnectionString
  - EmbeddingsApiKey (if applicable)
- Portal path: App Service > Your App > Identity > System assigned = On.
- Portal path: Key Vault > Access control (IAM) > Add role assignment:
  - Role: Key Vault Secrets User
  - Assign to: your App Service managed identity.
- Optional: App Configuration > Create and store non-secret flags.

---

## Section 10: Monitoring (Application Insights + KQL)

### Copilot Prompt 10.1 - App Insights Instrumentation

```text
Instrument my ASP.NET Core API with Application Insights and OpenTelemetry-lite best practices.
Need:
- Request telemetry
- Dependency telemetry
- Custom event for 'DocumentUploaded'
- Custom metric for embedding generation duration
- Correlation between API request and background processing
Return code changes and where to place telemetry calls.
```

### Copilot Prompt 10.2 - KQL Starter Queries

```text
Generate a KQL query pack for my AI support API with these use cases:
1) slow endpoints
2) failed requests
3) top exceptions
4) queue processing latency
5) request volume by hour
Return queries with short explanations.
```

### Manual Azure Portal Steps (Section 10)

- Portal path: Application Insights > Logs.
- Run KQL queries from this roadmap.
- Portal path: Application Insights > Workbooks > create dashboard.
- Add charts for:
  - request failures
  - p95 response time
  - exceptions trend.

---

## Phase 2 (Week 2): Sections 7 + 8 (Async Backend)

## Section 7: Service Bus / Event patterns

### Copilot Prompt 7.1 - Queue Producer in API

```text
Implement Service Bus queue producer in my ASP.NET Core API for document processing.
Requirements:
- Queue name: documents-to-process
- POST /documents/upload should enqueue message and return 202
- Message fields: documentId, blobUrl, userId, correlationId, createdUtc
- Retry and transient fault handling
- Unit test with mocked ServiceBusClient
Return full service class + endpoint changes.
```

### Copilot Prompt 7.2 - Queue Trigger Consumer

```text
Implement Azure Function queue consumer for documents-to-process.
Need:
- Deserialize message safely
- Log correlationId and documentId
- Call a placeholder embedding pipeline service
- Dead-letter strategy for non-retryable failures
- Retryable exception handling
Return function code + helper classes + error policy comments.
```

### Manual Azure Portal Steps (Section 7)

- Portal path: Service Bus namespaces > Create.
- Create queue: documents-to-process.
- Set lock duration and max delivery count (POC defaults are okay).
- Copy Service Bus connection string to Key Vault (not appsettings).

---

## Section 8 (continued): Function Deployment and Binding Validation

### Copilot Prompt 8.3 - Function App Settings Sync

```text
Generate a deployment checklist and PowerShell script for Azure Function App app-settings sync.
Include keys:
- AzureWebJobsStorage
- ServiceBusConnection
- ApplicationInsightsConnectionString
- KeyVaultUri
Validate each setting after deployment.
```

### Manual Azure Portal Steps (Section 8 continued)

- Portal path: Function App > Configuration > Application settings.
- Add required settings if CI/CD is not automated.
- Restart Function App after config changes.

---

## Phase 3 (Week 3): Sections 5, 6, 4 (AI Core Data Flow)

## Section 5: Azure Database for PostgreSQL (Vector First)

### Copilot Prompt 5.1 - Data Model + Repository

```text
Create PostgreSQL schema and .NET repository layer for RAG data.
Tables:
- documents
- chunks
- embeddings
Requirements:
- migration scripts
- repository methods: save document, save chunks, save embeddings, top-k similarity search
- use Npgsql
- async all the way
Return SQL scripts + C# repository interfaces + implementations.
```

### Copilot Prompt 5.2 - pgvector Similarity Query

```text
Write a robust pgvector similarity search implementation in C# using Npgsql.
Need:
- parameterized query
- top-k configurable
- cosine distance
- timeout and cancellation token support
- benchmark helper method for timing query
Return full method code and usage example.
```

### Manual Azure Portal Steps (Section 5)

- Portal path: Azure Database for PostgreSQL flexible server > Create.
- Enable extension `vector` (pgvector) on the database.
- Configure firewall/network access for your local dev IP.
- Save connection string in Key Vault.

---

## Section 6: Azure Managed Redis

### Copilot Prompt 6.1 - Cache-Aside for Embeddings and Answers

```text
Implement Redis cache-aside pattern in my API.
Cache targets:
- embedding vector by chunk hash
- semantic search result by normalized question
Requirements:
- TTL configuration via options
- key naming strategy
- JSON serialization helper
- fallback gracefully when Redis unavailable
Return service implementation and integration points.
```

### Manual Azure Portal Steps (Section 6)

- Portal path: Azure Cache for Redis > Create.
- Tier: Basic or Standard for POC.
- Get primary connection string and store in Key Vault.
- If needed, allow non-SSL only for local debugging (re-disable later).

---

## Section 4: Cosmos DB (Chat History)

### Copilot Prompt 4.1 - Conversation Store in Cosmos

```text
Design and implement Cosmos DB conversation storage for chat history.
Need:
- container: conversations
- partition key: /userId
- upsert conversation turn
- get conversation by userId and conversationId
- paging for history
Return model classes, repository, and sample endpoint integration.
```

### Copilot Prompt 4.2 - Data Access Diagnostics

```text
Add Cosmos DB diagnostics logging for slow operations.
If latency > threshold or non-success status:
- log diagnostics string
- log request charge RU
- log correlationId
Return reusable helper code and where to call it.
```

### Manual Azure Portal Steps (Section 4)

- Portal path: Azure Cosmos DB for NoSQL > Create account.
- Create database and container:
  - database: supportdb
  - container: conversations
  - partition key: /userId
- Enable diagnostic logs to Log Analytics if available.

---

## Phase 4 (Week 4): Sections 2 + 3 (Containers, Later)

## Section 2: Container Image + Registry

### Copilot Prompt 2.1 - Production Dockerfile for .NET API

```text
Generate a production-ready multi-stage Dockerfile for my .NET 8 API.
Requirements:
- minimal runtime image
- non-root user
- healthcheck endpoint
- environment variable support
- image size optimization tips
Return Dockerfile and explanation of each stage.
```

### Copilot Prompt 2.2 - ACR Push Script

```text
Create a PowerShell script to build, tag, and push Docker images to Azure Container Registry.
Include:
- version tagging (git commit short sha)
- latest tag
- login validation
- error handling
```

### Manual Azure Portal Steps (Section 2)

- Install Docker Desktop locally in Week 4.
- Portal path: Container Registries > Create.
- Enable admin user only if needed for quick POC (prefer managed identity later).

---

## Section 3: Container Apps / AKS awareness

### Copilot Prompt 3.1 - Deploy to Azure Container Apps

```text
Generate Azure CLI deployment commands and Bicep template starter to deploy my API container to Azure Container Apps.
Need:
- environment creation
- container app creation
- ingress enabled
- environment variables from Key Vault references where possible
- revision and rollback notes
```

### Copilot Prompt 3.2 - KEDA Basics (Optional)

```text
Explain and generate a basic KEDA scaling rule for queue length from Service Bus for Azure Container Apps.
Keep it beginner-friendly and include when NOT to use it.
```

### Manual Azure Portal Steps (Section 3)

- Portal path: Container Apps > Create environment and app.
- Set ingress public for POC.
- Verify revisions and traffic split.
- AKS deep dive is optional for now.

---

## Phase 5 (Week 5): Sections 9 + 10 Hardening

### Copilot Prompt 9/10.1 - Production Readiness Review

```text
Act as principal cloud architect. Review my solution for production readiness.
Check:
- secret management
- RBAC and managed identity
- retry and timeout policies
- logging quality
- observability gaps
- cost hotspots
Return findings in priority order: critical/high/medium/low and exact code/config fixes.
```

### Copilot Prompt 9/10.2 - Incident Drill Script

```text
Generate a runbook markdown for incident response for this POC.
Include:
- API outage triage
- queue backlog triage
- embedding service failure fallback
- Redis outage behavior
- KQL queries for each scenario
```

### Manual Azure Portal Steps (Week 5)

- Review IAM role assignments for all managed identities.
- Check Key Vault access policies/RBAC.
- Validate alerts:
  - High failed requests
  - Function failures
  - Queue depth spike
- Portal path: Monitor > Alerts > Create.

---

## Final Week 6: Demo + Portfolio + Exam Sync

### Copilot Prompt F.1 - README and Architecture Diagram Content

```text
Generate a professional README for my AI Customer Support API project.
Sections:
- architecture
- setup
- local run
- Azure deploy
- API endpoints
- troubleshooting
- observability
- future improvements
Also generate Mermaid diagram source for architecture.
```

### Copilot Prompt F.2 - Mock Interview + Exam Questions

```text
Based on my architecture, ask me 25 mixed questions:
- 10 practical architecture questions
- 10 AI-200 style scenario questions
- 5 troubleshooting questions
After each question, provide model answer and what interviewers/examiner expects.
```

### Manual Azure Portal Steps (Final)

- Validate all resources exist and are tagged.
- Export cost estimate screenshot.
- Capture dashboard screenshot (App Insights workbook).
- Verify public demo endpoint is reachable.

---

## One-Time Prompt: "Keep Me On Track"

```text
You are my weekly Azure AI coach.
Every week, ask me:
1) what I built
2) what failed
3) what I learned
4) what I will ship next week
Then generate a focused 7-day plan with daily tasks (max 90 minutes weekday, 3 hours Saturday).
Use my current phase from AI-200 roadmap.
```

---

## Suggested File Naming For Your Repo

- docs/phase-0-setup.md
- docs/phase-1-api-monitoring.md
- docs/phase-2-async-processing.md
- docs/phase-3-ai-data-flow.md
- docs/phase-4-containers.md
- docs/phase-5-security-observability.md
- docs/kql-query-pack.md
- docs/runbook.md

---

## Notes

- Build first, optimize later.
- Keep all secrets out of code.
- Use managed identity whenever possible.
- Commit small, test often, deploy frequently.
