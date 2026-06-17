# AI-200 Certification + Portfolio POC
## Build "AI Customer Support API" While Preparing for Exam

**Prepared for:** .NET Developer transitioning to Azure AI  
**Date:** June 17, 2026  
**Learning Model:** POC-First (Build Real Product + Certification Together)  
**Timeline:** 6 weeks (30-40 hours/week)  
**No Docker initially** (introduced Week 4)

---

## 🎯 Target POC: AI Customer Support API

**Real-world scenario you'll build:**

```
┌──────────────────┐
│   ASP.NET Core   │
│   Web API        │
└────────┬─────────┘
         │
    ┌────▼────┐     ┌──────────────┐
    │ Document │────▶│  Azure AI    │
    │ Upload   │     │  Embeddings  │
    └────┬────┘     └──────────────┘
         │
    ┌────▼──────────┐
    │ Service Bus   │ ← Async processing
    │ Queue         │
    └────┬──────────┘
         │
    ┌────▼──────────┐
    │ Azure Function│
    │ (background)  │
    └────┬──────────┘
         │
    ┌────▼──────────────────────────┐
    │ PostgreSQL (Vectors)           │
    │ + Redis (Cache)                │
    │ + Cosmos DB (Chat History)     │
    └───────────────────────────────┘
         │
    ┌────▼──────────┐
    │ App Insights  │
    │ (Monitor)     │
    └───────────────┘
```

### Features You'll Build:
✅ Upload customer documents (PDF/text)  
✅ Generate embeddings via Azure AI  
✅ Store vectors in PostgreSQL  
✅ Semantic search (RAG)  
✅ Async processing via Service Bus  
✅ Chat history in Cosmos DB  
✅ Caching in Redis  
✅ Monitoring via Application Insights  
✅ Secrets in Key Vault  
✅ Cloud deployment (App Service → Container Apps)

---

## 📋 Course Sections → POC Mapping

| Phase | Sections | Purpose | POC Feature |
|-------|----------|---------|------------|
| **Phase 0** | Setup | Environment | Local → Cloud |
| **Phase 1** | 8, 9, 10 | API + Monitoring | Web API + logs |
| **Phase 2** | 7, 8 | Async backend | Service Bus + Functions |
| **Phase 3A** | 5 | Vector storage | PostgreSQL vectors |
| **Phase 3B** | 6 | Performance | Redis caching |
| **Phase 3C** | 4 | Chat history | Cosmos DB |
| **Phase 4** | 2, 3 | Containerization | Docker + ACR + Container Apps |
| **Phase 5** | 9, 10 | Security + observability | Key Vault + KQL |

---

## ⚡ Phase 0: Environment Setup (Day 1-2)
**Goal:** Deploy a simple .NET API to Azure and verify you can push code to cloud**

### Install (Don't Skip)
```bash
✓ Visual Studio 2022 or VS Code
✓ .NET 8 SDK
✓ Azure CLI (az command)
✓ Git
✓ Postman (for testing APIs)
✗ Docker Desktop (skip for now—Week 4)
✗ Kubernetes (skip for now)
✗ Container Registry (skip for now)
```

### Mini Task: Deploy "Hello Azure"
```bash
# Create API
dotnet new webapi -n AzureAiSupport

# Create endpoints
GET /health → returns "OK"
GET /info → returns API version

# Deploy to Azure App Service
az webapp create -n my-ai-support-api -g my-group --runtime dotnet:8
```

### Success Criteria:
✅ API reachable via URL (https://my-ai-support-api.azurewebsites.net)  
✅ `/health` returns 200  
✅ Deployed from CLI, not portal  
✅ Code in GitHub

**Time:** 2 hours  
**Learn:** Resource groups, App Service, deployment basics

---

## 📅 Phase 1: Azure Fundamentals (Week 1)
**Goal:** API endpoints + monitoring + logging**

### Course Videos
- Section 8: Azure Functions (understand triggers/bindings)
- Section 9: Security (Key Vault basics)
- Section 10: Monitoring (Application Insights setup)

### POC: Build Core API Endpoints
```csharp
POST /documents/upload → Queue document for processing
POST /ask → Submit question (semantic search)
GET /health → Liveness check
```

### Learn:
- Application Insights (enable + view logs)
- Resource groups (organize resources)
- App Service deployment
- Logging (ILogger, structured logs)
- Azure portal basics

### Deliverables:
✅ 3 working endpoints in App Service  
✅ Application Insights attached  
✅ Logs visible in portal  
✅ Health endpoint monitored  

**Time:** 5-6 hours of build time (+ 2-3 hours video)  
**Outcome:** You can deploy code + see logs in cloud

---

## 🔄 Phase 2: Serverless + Event Architecture (Week 2)
**Goal:** Decouple API from background processing**

### Course Videos
- Section 7.21: Service Bus (queues, not topics yet)
- Section 8: Azure Functions (triggers + bindings)

### Architecture You'll Build:
```
API: "Upload document"
  ↓
Service Bus Queue: "documents-to-process"
  ↓
Azure Function (triggered on queue message)
  ↓
Store metadata
```

### POC Step 2:
```
POST /documents/upload
  → Save file to blob
  → Send message to Service Bus queue
  → Return 202 Accepted

Function trigger:
  ServiceBusQueueTrigger("documents-to-process")
  → Log: "Processing document X"
  → Store metadata in DB
```

### Learn:
- Service Bus queues (not Event Grid yet)
- Function triggers + bindings
- Async messaging patterns
- Retry logic (built-in)
- Correlation IDs (trace requests)

### Deliverables:
✅ Service Bus namespace + queue  
✅ Azure Function (local + deployed)  
✅ Function processes messages  
✅ Correlation across API → Function  

**Time:** 4-5 hours  
**Outcome:** Understand async cloud patterns

---

## 🤖 Phase 3: AI + Vector Storage (Week 3)
**This is your core AI phase—do in order: 3A → 3B → 3C**

### Phase 3A: PostgreSQL + Vector Search (DAYS 1-3)

#### Course Videos
- Section 5.13: Connect PostgreSQL
- Section 5.14: Schema design
- Section 5.17: Vector similarity search (most important)

#### POC: Embed & Store Documents
```sql
CREATE TABLE documents (
    id SERIAL PRIMARY KEY,
    filename TEXT,
    content TEXT,
    uploaded_at TIMESTAMP
);

CREATE TABLE chunks (
    id SERIAL PRIMARY KEY,
    document_id INT REFERENCES documents,
    chunk_text TEXT,
    chunk_index INT
);

CREATE TABLE embeddings (
    id SERIAL PRIMARY KEY,
    chunk_id INT REFERENCES chunks,
    vector vector(1536),  -- pgvector
    created_at TIMESTAMP
);

CREATE INDEX ON embeddings USING ivfflat (vector vector_cosine_ops);
```

#### .NET Code:
```csharp
// Generate embedding
var embedding = await azureAiClient.GenerateEmbeddingAsync(chunkText);

// Store vector
var cmd = new NpgsqlCommand(
    "INSERT INTO embeddings (chunk_id, vector) VALUES (@chunk_id, @vector)", 
    connection);
cmd.Parameters.AddWithValue("@vector", embedding);
await cmd.ExecuteNonQueryAsync();

// Search by similarity
var searchCmd = new NpgsqlCommand(
    "SELECT chunk_id FROM embeddings ORDER BY vector <-> @query_vector LIMIT 5",
    connection);
await searchCmd.ExecuteReaderAsync();
```

#### Deliverables:
✅ PostgreSQL database created  
✅ Tables for documents, chunks, vectors  
✅ pgvector extension enabled  
✅ Embeddings generated + stored  
✅ Similarity search working  

**Time:** 3-4 hours

---

### Phase 3B: Redis Caching (DAYS 4-5)

#### Course Videos
- Section 6.19: Redis operations
- Section 6.20: Vector indexing in Redis (optional deep dive)

#### Why Redis Here:
- Cache embeddings (avoid regenerating)
- Cache popular search results
- Session storage for users

#### .NET Code:
```csharp
// Cache embedding
var cacheKey = $"embedding:{chunkId}";
await redisDb.StringSetAsync(
    cacheKey, 
    JsonSerializer.Serialize(embedding),
    TimeSpan.FromHours(24));

// Cache search results
var searchKey = $"search:{query}";
await redisDb.StringSetAsync(
    searchKey,
    JsonSerializer.Serialize(results),
    TimeSpan.FromMinutes(30));
```

#### Deliverables:
✅ Redis instance connected  
✅ Cache layer in data service  
✅ Cache hit tracking  
✅ TTL configured  

**Time:** 2-3 hours

---

### Phase 3C: Cosmos DB for Chat History (DAY 6)

#### Course Videos
- Section 4.9: Connect Cosmos DB
- Section 4.11: Vector search (bonus)
- Skip 4.10, 4.12 for now (optimization later)

#### Why Cosmos DB:
- Store conversation history
- Scale globally
- JSON natural fit for messages

#### Schema:
```csharp
public class ChatConversation
{
    public string id { get; set; }
    public string userId { get; set; }
    public List<Message> messages { get; set; }
    public DateTime createdAt { get; set; }
}

public class Message
{
    public string role { get; set; } // "user" or "assistant"
    public string content { get; set; }
    public DateTime timestamp { get; set; }
}
```

#### Deliverables:
✅ Cosmos DB database created  
✅ Conversations container  
✅ Save/retrieve chat history  
✅ Partition key: `/userId`  

**Time:** 2-3 hours  
**Outcome:** Understand 3-database architecture (PostgreSQL vectors, Redis cache, Cosmos DB chat)

---

## 🐳 Phase 4: Containerization (Week 4)
**NOW you install Docker**

### Install Docker Desktop
```bash
# Windows: https://docs.docker.com/desktop/install/windows-install/
docker --version  # Verify
docker run hello-world  # Test
```

### Course Videos
- Section 2.2: Azure Container Registry (ACR)
- Section 3.5: Container Apps deployment

### Dockerfile:
```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY . .
RUN dotnet publish -c Release -o /app/publish

FROM mcr.microsoft.com/dotnet/aspnet:8.0
WORKDIR /app
COPY --from=build /app/publish .
ENV ASPNETCORE_URLS=http://+:8080
EXPOSE 8080
ENTRYPOINT ["dotnet", "AzureAiSupport.dll"]
```

### Deploy:
```bash
# Build locally
docker build -t my-ai-support-api:1.0 .

# Push to ACR
az acr build --registry myregistry --image my-ai-support-api:1.0 .

# Deploy to Container Apps
az containerapp create -n my-ai-api -g my-group \
  --image myregistry.azurecr.io/my-ai-support-api:1.0
```

### Deliverables:
✅ Docker image built locally  
✅ Image pushed to ACR  
✅ Container App deployed  
✅ Traffic flows through container  

**Time:** 3-4 hours

---

## 🔒 Phase 5: Security + Monitoring (Week 5)
**Finalize with production patterns**

### Key Vault (Section 9)
Move secrets out of appsettings:

```csharp
// Instead of:
var connString = builder.Configuration["ConnectionString"];

// Do:
var credential = new DefaultAzureCredential();
var kvUri = new Uri(builder.Configuration["KeyVaultUri"]);
var client = new SecretClient(kvUri, credential);
var secret = await client.GetSecretAsync("PG-ConnectionString");
var connString = secret.Value.Value;
```

### KQL Queries (Section 10)
Master these:

```kusto
// Find slow endpoints
requests
| where duration > 3000
| summarize AvgDuration=avg(duration) by name
| sort by AvgDuration desc

// Document processing errors
exceptions
| where message contains "embedding"
| summarize Count=count() by bin(timestamp, 1h)

// Function performance
traces
| where severityLevel == 0
| summarize Count=count() by operation_Name
```

### Deliverables:
✅ Secrets in Key Vault  
✅ DefaultAzureCredential in code  
✅ Application Insights queries  
✅ Monitoring dashboard  

**Time:** 2-3 hours

---

## 🎬 Final POC Demo (Week 6)

### End-to-End Workflow:
1. **Upload document** → API accepts PDF
2. **Process asynchronously** → Service Bus → Function
3. **Generate embeddings** → Azure AI (or OpenAI)
4. **Store vectors** → PostgreSQL
5. **Cache results** → Redis
6. **Ask questions** → Semantic search returns relevant chunks
7. **Chat history** → Saved in Cosmos DB
8. **Monitor everything** → Application Insights dashboard
9. **Secure all secrets** → Key Vault

### Live Demo Commands:
```bash
# Upload
curl -X POST https://my-ai-api.azurewebsites.net/documents/upload \
  -F "file=@document.pdf"

# Ask
curl -X POST https://my-ai-api.azurewebsites.net/ask \
  -H "Content-Type: application/json" \
  -d '{"question": "What is customer retention?"}'

# Check logs
az monitor app-insights events show --app my-app \
  --query "[0:5]"
```

### Portfolio Deliverable:
✅ GitHub repo with complete code  
✅ Architecture diagram  
✅ README with deployment instructions  
✅ Performance metrics (embedding times, search latency)  
✅ KQL query examples  
✅ **Video demo** (30 sec showing upload → search)

---

## 📅 Weekly Schedule (8-12 hrs/week)

```
MON-THU:
  45-60 min: Watch section videos
  45 min: Hands-on lab from course
  
FRI:
  90 min: POC coding (add one feature)
  
SAT:
  3 hours: Build + test
  
SUN:
  90 min: Review notes + document learnings

Week 1 target:
  ✓ Videos: 3-4 hours
  ✓ Labs: 2-3 hours
  ✓ POC: 3-4 hours
  = 8-11 hours (achievable)
```

### Milestones:
```
Day 3:   API deployed to Azure ✓
Day 7:   Application Insights configured ✓
Day 14:  Service Bus + Function working ✓
Day 21:  Vectors stored in PostgreSQL ✓
Day 28:  Semantic search live ✓
Day 35:  Containerized + in ACR ✓
Day 42:  Secrets in Key Vault + KQL queries ✓
```

---

## ⏭️ What to SKIP (for now)

**Defer these:**
- ❌ AKS deep dive (know it exists, don't build with it)
- ❌ KEDA advanced rules (understand basics)
- ❌ Cosmos DB RU optimization (focus on data model first)
- ❌ Event Grid (Service Bus sufficient for async)
- ❌ Change Feed (not essential for this POC)
- ❌ OpenTelemetry internals (Application Insights is enough)
- ❌ Advanced indexing strategies (standard indexes work)

**Why skip?**
- Narrows focus on essentials
- You'll understand these naturally after building
- Certification covers them, but POC doesn't need them

---

## 💡 Key Insights for .NET Developers

### Your Superpower:
- You already know: async/await, dependency injection, NuGet
- Azure SDKs are C#-first (you're target audience)
- Connection pooling, transaction handling → transferable

### This Approach Works Because:
1. **Concrete artifact** → You can show this POC
2. **Motivation** → You see your code working immediately
3. **Learning by doing** → Videos inform the code you're writing
4. **Portfolio** → GitHub repo is proof of skill
5. **Exam prep** → Real implementation ≠ memorization

### Common Mistakes (Avoid):
- ❌ Docker first (too early, confusing)
- ❌ AKS before Container Apps (overkill)
- ❌ Cosmos DB without PostgreSQL (wrong choice for vectors)
- ❌ Event Grid before Service Bus (skip ordering)
- ❌ Spending 20 hours on indexes (diminishing returns)

---

## 🎓 Study Sessions: Sample Week 1

### Monday (1.5 hrs)
- Watch Section 8: Azure Functions basics (10 min)
- Create API in VS Code (30 min)
- Deploy to App Service via CLI (30 min)

### Tuesday (1 hr)
- Watch Section 9: Key Vault (7 min)
- Watch Section 10: Application Insights (5 min)
- Read Key Vault documentation (10 min)

### Wednesday (1 hr)
- Lab: Add Key Vault to your API (45 min)
- Configure Application Insights (15 min)

### Thursday (1 hr)
- Watch remainder of Section 8 + 10 (15 min)
- Debug API in cloud using portal logs (45 min)

### Friday (1.5 hrs)
- Add health check endpoint (30 min)
- Add info endpoint (30 min)
- Push to GitHub (15 min)

### Saturday (3 hrs)
- Build: Add document upload endpoint (60 min)
- Build: Add question endpoint skeleton (60 min)
- Deploy and test (60 min)

### Sunday (1.5 hrs)
- Review: Check Application Insights logs (30 min)
- Notes: Document learnings in markdown (60 min)

**Total Week 1: 10.5 hours** ✓

---

## 📊 Success Metrics

Track these:

| Metric | Week 1 | Week 3 | Week 5 |
|--------|--------|--------|--------|
| Endpoints working | 1/5 | 3/5 | 5/5 |
| Cloud deployments | 1 | 3 | 5+ |
| GitHub commits | 2-3 | 10+ | 20+ |
| Application Insights queries | 1-2 | 5+ | 10+ |
| Sections completed | 3 | 7 | 10 |
| Production features | 1 | 3 | 8 |

---

## 🚀 After Week 6: Exam Prep Sprint

Once POC is complete:
- **Take practice exams** (use learnings from building)
- **Review weak areas** (vector search, partition keys, RU management)
- **Deepen skipped topics** (AKS, advanced indexing, Event Grid)
- **Exam booking** → Schedule 1-2 weeks out
- **Final week** → Mock exams only

---

## 📚 Quick Reference Commands

### Setup (Phase 0)
```bash
# Install .NET 8
dotnet --version

# Install Azure CLI
az --version

# Login to Azure
az login

# Create resource group
az group create -n my-group -l eastus

# Create App Service
az appservice plan create -n my-plan -g my-group --sku B1 --is-linux
az webapp create -n my-ai-support-api -g my-group --plan my-plan --runtime dotnet:8
```

### Phase 1-5 Services
```bash
# Application Insights
az monitor app-insights component create -g my-group -n my-app --app-type web

# Service Bus
az servicebus namespace create -n my-bus -g my-group --sku Basic
az servicebus queue create -n documents-to-process --namespace-name my-bus -g my-group

# Azure Function
func new --template "Service Bus Queue trigger" --name ProcessDocument
func azure functionapp publish MyFunctionApp

# PostgreSQL
az postgres flexible-server create -n pg-server -g my-group -u admin -p P@ssw0rd

# Redis
az redis create -n my-redis -g my-group --sku Basic --location eastus

# Cosmos DB
az cosmosdb create -n my-cosmos -g my-group --default-consistency-level Session

# Key Vault
az keyvault create -n my-vault -g my-group -l eastus

# Container Registry
az acr create -n myregistry -g my-group --sku basic

# Container Apps
az containerapp create -n my-api-app -g my-group \
  --image myregistry.azurecr.io/my-api:latest \
  --environment my-env
```

### Deployment
```bash
# Deploy Web API
dotnet publish -c Release
cd bin/Release/net8.0/publish
az webapp deployment source config-zip -n my-ai-support-api -g my-group --src-path <zip-file>

# Docker & ACR
docker build -t my-api:1.0 .
az acr login --name myregistry
docker tag my-api:1.0 myregistry.azurecr.io/my-api:1.0
docker push myregistry.azurecr.io/my-api:1.0
```

### Monitoring
```bash
# KQL in Application Insights
# 1. Find slow endpoints
requests
| where duration > 3000
| summarize AvgDuration=avg(duration), Count=count() by name
| sort by AvgDuration desc

# 2. Document processing errors
exceptions
| where message contains "embedding"
| summarize Count=count() by bin(timestamp, 1h)

# 3. Function performance
traces
| where severityLevel == 0
| summarize Count=count() by operation_Name

# 4. Queue depth
customMetrics
| where name == "ServiceBusQueueLength"
| summarize QueueDepth=avg(todouble(value)) by bin(timestamp, 5m)
```

---

## 🔗 NuGet Packages You'll Use

```xml
<!-- Phase 1 -->
<PackageReference Include="Azure.Identity" Version="1.11.0" />
<PackageReference Include="Azure.Security.KeyVault.Secrets" Version="4.5.0" />
<PackageReference Include="Microsoft.Extensions.Logging" Version="8.0.0" />

<!-- Phase 2 -->
<PackageReference Include="Azure.Messaging.ServiceBus" Version="7.17.0" />
<PackageReference Include="Azure.Messaging.EventGrid" Version="4.21.0" />

<!-- Phase 3A -->
<PackageReference Include="Npgsql" Version="8.0.2" />
<PackageReference Include="Npgsql.EntityFrameworkCore.PostgreSQL" Version="8.0.0" />

<!-- Phase 3B -->
<PackageReference Include="StackExchange.Redis" Version="2.7.20" />

<!-- Phase 3C -->
<PackageReference Include="Azure.Cosmos" Version="4.0.0" />

<!-- Phase 5 -->
<PackageReference Include="Azure.Monitor.OpenTelemetry" Version="1.0.2" />
<PackageReference Include="Azure.Data.AppConfiguration" Version="1.3.0" />
```

---

## 🧪 KQL Cheat Sheet (Phase 5)

```kusto
// Count requests by status
requests
| summarize Count=count() by resultCode

// Find exceptions
exceptions
| project timestamp, outerMessage, problemId

// Performance by operation
requests
| summarize Duration=avg(duration) by operation_Name
| sort by Duration desc

// Failed operations
requests
| where success == false
| summarize Count=count() by name, resultCode

// Custom metric tracking
customMetrics
| where name == "EmbeddingGenerationTime"
| summarize AvgTime=avg(todouble(value)) by bin(timestamp, 1h)

// Service Bus message throughput
customMetrics
| where name contains "ServiceBus"
| summarize Messages=sum(todouble(value)) by bin(timestamp, 5m)

// Trace specific operation
traces
| where operation_Name == "POST /ask"
| order by timestamp desc
| project timestamp, severityLevel, message

// Exception spike detection
exceptions
| summarize Count=count() by bin(timestamp, 1h)
| where Count > 10
```

---

## 📞 Common Issues & Solutions

| Issue | Solution |
|-------|----------|
| Azure CLI not found | Install from https://learn.microsoft.com/cli/azure/install-azure-cli |
| Docker not installed | Phase 4 only—install Docker Desktop https://docker.com |
| DefaultAzureCredential fails | Run `az login` and ensure RBAC permissions assigned |
| PostgreSQL connection timeout | Check firewall rules, ensure client IP whitelisted |
| Redis connection fails | Verify "non-SSL port 6379" enabled, use connection string |
| Function won't trigger | Check binding configuration, verify `local.settings.json` |
| ACR authentication fails | Run `az acr login --name myregistry` |
| Container Apps deployment fails | Check image URI, ensure registry permissions, verify secrets |

---

## 📈 Progress Tracker Template

```
PHASE 0 (Days 1-2):
  [ ] Environment setup
  [ ] First API deployed
  [ ] Success: API accessible via URL

PHASE 1 (Week 1):
  [ ] Application Insights configured
  [ ] 3 API endpoints working
  [ ] Logs visible in portal
  [ ] Success: Can deploy + observe

PHASE 2 (Week 2):
  [ ] Service Bus queue created
  [ ] Function local testing
  [ ] Function deployed
  [ ] Success: Queue → Function workflow

PHASE 3A (Week 3, Days 1-3):
  [ ] PostgreSQL created
  [ ] Tables + indexes created
  [ ] Embeddings generated
  [ ] Similarity search working
  [ ] Success: Vector storage operational

PHASE 3B (Week 3, Days 4-5):
  [ ] Redis connected
  [ ] Cache layer implemented
  [ ] TTL configured
  [ ] Success: Caching working

PHASE 3C (Week 3, Day 6):
  [ ] Cosmos DB created
  [ ] Chat schema designed
  [ ] Save/retrieve working
  [ ] Success: Multi-database architecture

PHASE 4 (Week 4):
  [ ] Docker installed
  [ ] Image built locally
  [ ] Image pushed to ACR
  [ ] Deployed to Container Apps
  [ ] Success: Containerized app running

PHASE 5 (Week 5):
  [ ] Key Vault configured
  [ ] Secrets retrieved in code
  [ ] KQL queries working
  [ ] Monitoring dashboard
  [ ] Success: Production-ready

FINAL (Week 6):
  [ ] End-to-end workflow demo
  [ ] GitHub repo complete
  [ ] README + architecture doc
  [ ] Ready for portfolio + exam
```

---

## ✨ Final Thoughts

**This is NOT just exam prep—it's building a real product.**

Your POC becomes:
- ✅ **Portfolio piece** → Show employers real Azure skills
- ✅ **Hands-on knowledge** → Exam becomes easier
- ✅ **Architectural understanding** → Know trade-offs
- ✅ **Career foundation** → You can extend this later

**Timeline:**
- **Week 1-2:** Foundation (API + monitoring)
- **Week 2-3:** Async patterns (Service Bus + Functions)
- **Week 3:** AI/vectors (PostgreSQL, Redis, Cosmos)
- **Week 4:** Containerization (Docker, ACR, Container Apps)
- **Week 5:** Production (security, monitoring, queries)
- **Week 6:** Polish + demo + exam prep

**Total: ~40 hours of real coding + building = solid Azure AI skills**

Go build something awesome! 🚀

---

_Last Updated: June 17, 2026_  
_Framework: POC-First Learning (Portfolio + Certification)_  
_Status: Ready to Start Day 1_

### **PHASE 1: Azure Fundamentals & Secure Development (Weeks 1-2)**

**Goal:** Set up Azure account, understand basics, build your first .NET app  
**Complexity:** ⭐ Beginner  
**Topics:** Sections 1, 9 + prerequisite skills

#### What You'll Learn:

- Azure account setup & subscription management
- Azure Key Vault for secrets management
- Azure App Configuration for app settings
- Building a .NET Console App that connects to Azure

#### Mini-POC Project: **Secure Configuration Manager**

Create a .NET Console application that:

```
1. Retrieves secrets from Azure Key Vault
2. Reads app configuration from Azure App Configuration
3. Demonstrates secure credential handling
4. Implements proper exception handling & logging
```

#### Key Topics to Study:

- ✏️ **Section 9.25** - Secure secrets using Azure Key Vault (rotation & retrieval)
- ✏️ **Section 9.26** - Store & retrieve app config using Azure App Configuration
- ✏️ **Section 1** - Course introduction & Azure fundamentals

#### .NET Developer Tips:

```csharp
// Use these NuGet packages:
// Azure.Identity (DefaultAzureCredential)
// Azure.Security.KeyVault.Secrets
// Azure.Data.AppConfiguration

// Key pattern for Key Vault:
var credential = new DefaultAzureCredential();
var client = new SecretClient(vaultUri, credential);
var secret = await client.GetSecretAsync("SecretName");
```

#### Deliverables:

- Azure subscription created & configured
- Key Vault instance with sample secrets
- Console app retrieving secrets securely
- Documentation of setup steps

---

### **PHASE 2: Data Storage & Query (Weeks 3-5)**

**Goal:** Master cloud databases, learn semantic search, optimize queries  
**Complexity:** ⭐⭐ Intermediate  
**Topics:** Sections 4, 5, 6

#### What You'll Learn:

- Azure Cosmos DB (NoSQL) data modeling & SDK usage
- Azure Database for PostgreSQL schema design
- Azure Managed Redis for caching & vector search
- Query optimization & RU (Request Unit) management

#### Mini-POC Project: **Hybrid Data Store Solution**

Build a .NET API that demonstrates:

```
1. Cosmos DB: Store chat history, user profiles (NoSQL structure)
2. PostgreSQL: Store structured business data with indexing
3. Redis: Cache frequently accessed data + vector similarity search
4. Optimize queries for performance & cost
```

#### Key Topics to Study:

**Cosmos DB (Section 4):**

- ✏️ **4.9** - Connect to Cosmos DB using SDK & run queries
- ✏️ **4.10** - Optimize query performance & RU consumption (indexes!)
- ✏️ **4.11** - Store embeddings & execute vector similarity search
- ✏️ **4.12** - Implement change feed processor for real-time updates

**PostgreSQL (Section 5):**

- ✏️ **5.13** - Connect & query Azure Database for PostgreSQL
- ✏️ **5.14** - Model schemas & implement indexing strategies
- ✏️ **5.15** - Additional indexing strategies (BRIN, partitioning)
- ✏️ **5.16** - Configure compute, memory, storage for vector workloads
- ✏️ **5.17** - Run vector similarity search with RAG pattern

**Redis (Section 6):**

- ✏️ **6.19** - Implement Azure Managed Redis data operations
- ✏️ **6.20** - Implement vector indexing in Redis (RediSearch)

#### .NET Developer Tips:

```csharp
// Cosmos DB pattern:
var cosmosClient = new CosmosClient(endpoint, credential);
var database = cosmosClient.GetDatabase("YourDB");
var container = database.GetContainer("YourContainer");
var item = await container.ReadItemAsync<YourType>(id, new PartitionKey(pk));

// PostgreSQL pattern:
using (var connection = new NpgsqlConnection(connectionString))
{
    await connection.OpenAsync();
    var command = new NpgsqlCommand("SELECT * FROM table WHERE embedding <-> @emb < 0.5", connection);
    // Vector search using pgvector
}

// Redis pattern:
var redis = ConnectionMultiplexer.Connect(connectionString);
var db = redis.GetDatabase();
await db.StringSetAsync("key", "value");
```

#### Deliverables:

- Cosmos DB instance with sample chat history data
- PostgreSQL database with indexed business data
- Redis cache integrated into data access layer
- .NET API with all 3 databases integrated
- Performance comparison doc (RU costs, query times)
- Vector search implementation example

---

### **PHASE 3: Serverless & Event-Driven Architecture (Weeks 6-7)**

**Goal:** Build event-driven applications, implement serverless functions  
**Complexity:** ⭐⭐ Intermediate  
**Topics:** Sections 7, 8

#### What You'll Learn:

- Azure Functions (HTTP triggers, service bus, event grid)
- Event-driven workflows
- Message queuing patterns
- Serverless architecture best practices

#### Mini-POC Project: **Order Processing Pipeline**

Create a serverless workflow that:

```
1. HTTP Trigger Function: Accept new orders (REST API)
2. Service Bus Queue: Decouple order submission from processing
3. Function Trigger: Process orders asynchronously
4. Event Grid: Publish order events (created, shipped, delivered)
5. Logging: Correlate all operations with tracking IDs
```

#### Key Topics to Study:

**Event & Message-Based Solutions (Section 7):**

- ✏️ **7.21** - Queue & process back-end operations using Azure Service Bus
- ✏️ **7.22** - Implement event-driven workflows using Azure Event Grid

**Azure Functions (Section 8):**

- ✏️ **8.23** - Build serverless APIs with triggers & bindings
- ✏️ **8.24** - Configure & deploy function apps

#### .NET Developer Tips:

```csharp
// Azure Functions with Service Bus binding:
[Function("ProcessOrder")]
public static async Task Run(
    [ServiceBusTrigger("orders-queue", Connection = "ServiceBusConnection")] ServiceBusReceivedMessage message,
    ILogger log)
{
    log.LogInformation($"Processing order: {message.MessageId}");
    // Your business logic
}

// Event Grid publisher:
var topicClient = new EventGridPublisherClient(new Uri(topicEndpoint), credential);
await topicClient.SendEventsAsync(new[]
{
    new CloudEvent("source", "orderCreated", JsonSerializer.Serialize(orderData))
});
```

#### Deliverables:

- Azure Function App with multiple functions
- Service Bus namespace with queues
- Event Grid topic with subscriptions
- End-to-end order processing workflow
- Monitoring dashboard for function execution
- Documentation of async patterns used

---

### **PHASE 4: Container & Orchestration + Monitoring (Weeks 8-10)**

**Goal:** Learn containerization, monitoring, complete exam readiness  
**Complexity:** ⭐⭐⭐ Intermediate-Advanced  
**Topics:** Sections 2, 3, 10 + Docker installation

#### What You'll Learn:

- Container image creation & management
- Azure Container Apps & AKS basics
- Application monitoring with OpenTelemetry
- Log analysis with KQL
- KEDA autoscaling

#### Mini-POC Project: **AI-Powered Chat Application (Full Stack)**

Combine everything into a production-ready app:

```
1. Frontend: React/Angular (containerized)
2. Backend: .NET API (Azure Container Apps)
3. Database: Cosmos DB for chat history
4. AI Integration: Azure OpenAI for responses
5. Caching: Redis for session management
6. Monitoring: Application Insights + OpenTelemetry
7. Scaling: KEDA for event-driven autoscaling
8. Security: Key Vault for API keys
```

#### Key Topics to Study:

**Container Application Hosting (Section 2):**

- ✏️ **2.2** - Manage container images using Azure Container Registry (ACR)
- ✏️ **2.3** - Build & run images using ACR Tasks
- ✏️ **2.4** - Deploy containers to Azure App Service

**Container Orchestration (Section 3):**

- ✏️ **3.5** - Deploy to Azure Container Apps
- ✏️ **3.6** - Implement event-driven scaling using KEDA
- ✏️ **3.7** - Deploy to Azure Kubernetes Service (AKS)
- ✏️ **3.8** - Monitor AKS & Container Apps solutions

**Monitoring & Troubleshooting (Section 10):**

- ✏️ **10.27** - Trace distributed systems using OpenTelemetry SDKs
- ✏️ **10.28** - Write KQL queries to analyze logs & metrics

#### .NET Developer Tips:

**Install Docker (Finally!):**

```bash
# Windows: Install Docker Desktop
# https://docs.docker.com/desktop/install/windows-install/

# Verify installation:
docker --version
```

**Create Dockerfile for .NET app:**

```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY ["YourApp.csproj", ""]
RUN dotnet restore
COPY . .
RUN dotnet publish -c Release -o /app/publish

FROM mcr.microsoft.com/dotnet/aspnet:8.0
WORKDIR /app
COPY --from=build /app/publish .
ENTRYPOINT ["dotnet", "YourApp.dll"]
```

**OpenTelemetry instrumentation:**

```csharp
// Install: Azure.Monitor.OpenTelemetry
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddOpenTelemetry()
    .UseAzureMonitor();
```

**KQL Query Example:**

```kusto
// Find slow function executions
requests
| where duration > 5000
| summarize Count=count() by bin(timestamp, 1m), name
| render timechart
```

#### Deliverables:

- Dockerfile & containerized .NET API
- Container image pushed to ACR
- Deployed to Azure Container Apps (or AKS)
- Application Insights monitoring configured
- KQL queries for performance analysis
- KEDA rules for autoscaling
- Complete POC architecture documentation
- **EXAM READINESS**: All topics covered

---

## 📊 Recommended Study & Development Schedule

```
Week 1-2:   Phase 1 - Azure Basics + Security (10-15 hrs)
            ├─ Video study: Sections 1, 9 (3-4 hrs)
            ├─ Hands-on: Key Vault + App Config (4-5 hrs)
            └─ POC: Console app (3-4 hrs)

Week 3-5:   Phase 2 - Data Storage (20-25 hrs)
            ├─ Video study: Sections 4, 5, 6 (6-8 hrs)
            ├─ Hands-on: Cosmos DB, PostgreSQL, Redis (8-10 hrs)
            └─ POC: Hybrid data store API (6-7 hrs)

Week 6-7:   Phase 3 - Serverless & Events (15-20 hrs)
            ├─ Video study: Sections 7, 8 (5-6 hrs)
            ├─ Hands-on: Functions, Service Bus (6-8 hrs)
            └─ POC: Order processing pipeline (4-6 hrs)

Week 8-10:  Phase 4 - Containers & Monitoring (20-25 hrs)
            ├─ Video study: Sections 2, 3, 10 (6-8 hrs)
            ├─ Docker installation & setup (2-3 hrs)
            ├─ Hands-on: ACR, Container Apps/AKS (6-8 hrs)
            ├─ OpenTelemetry & KQL (3-4 hrs)
            └─ POC: Full-stack AI application (3-5 hrs)

TOTAL:      60-90 hours (approximately 8-12 weeks)
```

---

## 🎓 Detailed Learning Strategy by Topic

### Topic-by-Topic Difficulty & Prerequisites

```
PHASE 1: Foundation
├─ Section 1: Introduction ✓ START HERE
│  └─ Prerequisites: None
│  └─ Time: 2 min (just overview)
│
└─ Section 9: Secure Solutions ✓ THEN DO THIS
   ├─ 9.25: Key Vault (7 min)
   │  └─ Prerequisites: Azure account, basic auth knowledge
   │  └─ .NET Skills Needed: Basic OOP, NuGet packages
   │
   └─ 9.26: App Configuration (6 min)
      └─ Prerequisites: Key Vault completion
      └─ .NET Skills Needed: Configuration patterns

PHASE 2: Data Layer
├─ Section 4: Cosmos DB (0/4 → 4/4)
│  ├─ 4.9: Connect & Query (12 min) ← Most important
│  │  └─ Prerequisites: Section 9 (security), Azure account
│  │  └─ .NET Skills Needed: async/await, LINQ, entity models
│  │
│  ├─ 4.10: Query Optimization (11 min) ← Mission-critical
│  │  └─ Prerequisites: 4.9 completion
│  │  └─ Exam Tip: Frequently tested - master RU optimization
│  │
│  ├─ 4.11: Vector Similarity Search (8 min) ← AI-focused
│  │  └─ Prerequisites: 4.10, understanding of embeddings
│  │  └─ Real-world: Foundation for RAG applications
│  │
│  └─ 4.12: Change Feed Processor (6 min) ← Advanced pattern
│     └─ Prerequisites: 4.9-4.11
│     └─ Real-world: Streaming data pipelines
│
├─ Section 5: PostgreSQL (0/5 → 5/5)
│  ├─ 5.13: Connect & Query (7 min) ← Start here
│  │  └─ Prerequisites: Cosmos DB basics (4.9)
│  │  └─ .NET Skills Needed: ADO.NET or Npgsql knowledge
│  │
│  ├─ 5.14: Schema Design & Indexing (6 min)
│  │  └─ Prerequisites: 5.13, database fundamentals
│  │
│  ├─ 5.15: Advanced Indexing (10 min) ← Optional deep dive
│  │  └─ Prerequisites: 5.14, performance optimization
│  │
│  ├─ 5.16: Compute & Resources (8 min)
│  │  └─ Prerequisites: 5.13
│  │
│  └─ 5.17: Vector Search & RAG (4 min) ← AI+Data combo
│     └─ Prerequisites: 4.11, 5.13-5.16
│
└─ Section 6: Azure Redis (0/2 → 2/2)
   ├─ 6.19: Data Operations (1 min) ← Quick overview
   │  └─ Prerequisites: Basic Redis knowledge
   │  └─ .NET Skills Needed: StackExchange.Redis library
   │
   └─ 6.20: Vector Indexing (5 min) ← Emerging tech
      └─ Prerequisites: 6.19, vector concepts

PHASE 3: Serverless & Events
├─ Section 7: Event/Message-Based (0/2 → 2/2)
│  ├─ 7.21: Service Bus (1 min) ← Queue patterns
│  │  └─ Prerequisites: Sections 1-6 (fundamentals)
│  │  └─ .NET Skills Needed: Message queue patterns
│  │
│  └─ 7.22: Event Grid (12 min) ← Publish-subscribe
│     └─ Prerequisites: 7.21, event-driven concepts
│
└─ Section 8: Azure Functions (0/2 → 2/2)
   ├─ 8.23: Build Serverless APIs (10 min) ← Hands-on heavy
   │  └─ Prerequisites: Service Bus basics (7.21)
   │  └─ .NET Skills Needed: Azure Functions runtime, C#
   │
   └─ 8.24: Configure & Deploy (Not specified) ← Deployment
      └─ Prerequisites: 8.23
      └─ Real-world: CI/CD integration

PHASE 4: Containers & Orchestration
├─ Section 2: Container Hosting (0/3 → 3/3)
│  ├─ 2.2: ACR Management (13 min) ← Start here
│  │  └─ Prerequisites: Docker basics, section 9 (security)
│  │  └─ .NET Skills Needed: Docker, image concepts
│  │
│  ├─ 2.3: ACR Tasks (Not specified)
│  │  └─ Prerequisites: 2.2
│  │  └─ Real-world: CI/CD automation
│  │
│  └─ 2.4: Deploy to App Service (Not specified)
│     └─ Prerequisites: 2.2-2.3
│     └─ Real-world: Container-based app service
│
├─ Section 3: Orchestration (0/4 → 4/4)
│  ├─ 3.5: Container Apps (7 min) ← Recommended first
│  │  └─ Prerequisites: Section 2, 8 (functions)
│  │  └─ Exam Tip: Modern alternative to VMs
│  │
│  ├─ 3.6: KEDA Scaling (12 min) ← Event-driven
│  │  └─ Prerequisites: 3.5, event concepts (section 7)
│  │
│  ├─ 3.7: AKS Deployment (9 min) ← Kubernetes
│  │  └─ Prerequisites: 3.5, Kubernetes knowledge
│  │  └─ Exam Tip: Know when to use AKS vs Container Apps
│  │
│  └─ 3.8: Monitoring Solutions (12 min) ← Integration
│     └─ Prerequisites: 3.5, 3.7, section 10
│
└─ Section 10: Monitoring & Troubleshooting (0/2 → 2/2)
   ├─ 10.27: Distributed Tracing (8 min) ← OpenTelemetry
   │  └─ Prerequisites: Sections 1-9 (context)
   │  └─ .NET Skills Needed: Instrumentation, logging
   │
   └─ 10.28: KQL Queries (5 min) ← Log Analytics
      └─ Prerequisites: 10.27, Log Analytics basics
      └─ Real-world: Troubleshooting & performance analysis
```

---

## 💡 Key Exam Tips for .NET Developers

### 1. **Leverage Your C# Background**

- Most Azure SDKs are written in C# first
- Async/await patterns are standard in Azure
- LINQ is heavily used in query operations

### 2. **Partition Key Design is Critical**

- Most exam questions test Cosmos DB partition key strategy
- Bad partition keys = hot partitions = exam failure
- Study Section 4.10 intensely

### 3. **RU (Request Unit) Management**

- Know how to estimate RU costs
- Understand indexing impact on RU consumption
- Practice query optimization

### 4. **Vector Search is Trending**

- Sections 4.11, 5.17, 6.20 focus on vector/semantic search
- Essential for RAG (Retrieval-Augmented Generation) patterns
- High probability of exam questions

### 5. **Timing of Container Topics**

- Don't start containers until Phase 4
- Many candidates struggle because they start with Docker
- Phase 1-3 build necessary cloud fundamentals

### 6. **OpenTelemetry + KQL Combo**

- Section 10 combines app instrumentation with log analysis
- Study them together, not separately
- Know the relationship between traces and Log Analytics queries

### 7. **Service Bus vs Event Grid**

- Service Bus = message queues (guaranteed delivery)
- Event Grid = publish-subscribe (event routing)
- Exam tests the difference

### 8. **Managed Services > DIY**

- Azure exams favor managed services
- Container Apps > AKS for most scenarios
- Cosmos DB > rolling your own database

---

## 🛠️ Development Environment Setup Checklist

### Phase 1 Setup (Before Week 1):

- [ ] Azure account with free credits
- [ ] Visual Studio 2022 or VS Code with C# extensions
- [ ] .NET 8 SDK installed
- [ ] Azure CLI installed (`az` command)
- [ ] Git configured

### Phase 2 Setup (Before Week 3):

- [ ] Phase 1 complete
- [ ] NuGet packages added:
  - `Azure.Cosmos`
  - `Npgsql` (PostgreSQL)
  - `StackExchange.Redis`
  - `Azure.Data.AppConfiguration`

### Phase 3 Setup (Before Week 6):

- [ ] Phase 1-2 complete
- [ ] Azure Functions Core Tools installed
- [ ] NuGet packages added:
  - `Azure.Messaging.ServiceBus`
  - `Azure.Messaging.EventGrid`
  - `Microsoft.Azure.Functions.Worker`

### Phase 4 Setup (Before Week 8):

- [ ] Phase 1-3 complete
- [ ] **Docker Desktop installed** (finally!)
- [ ] NuGet packages added:
  - `Azure.Monitor.OpenTelemetry`
  - `Azure.Extensions.AspNetCore.DataProtection.Keys`

---

## 📚 Exam Readiness Scorecard

By the end of Phase 4, you should be able to:

| Topic                            | Confidence | Evidence                                   |
| -------------------------------- | ---------- | ------------------------------------------ |
| Cosmos DB queries & optimization | 95%+       | Can explain partition keys, RU costs       |
| PostgreSQL vector search         | 90%+       | RAG implementation in POC                  |
| Azure Functions patterns         | 90%+       | Working order processing pipeline          |
| Service Bus messaging            | 85%+       | Async message handling                     |
| Event Grid routing               | 85%+       | Event-driven workflow                      |
| Container deployment             | 80%+       | Image in ACR, app running                  |
| OpenTelemetry tracing            | 80%+       | Distributed traces visible in App Insights |
| KQL queries                      | 80%+       | Can write 5+ query types                   |
| Key Vault & security             | 95%+       | Secrets retrieved in app                   |
| AKS vs Container Apps            | 75%+       | Know when to use each                      |

**Target Exam Score:** 70%+ (passing) with this roadmap, aim for 80%+

---

## 🎯 Success Milestones

```
✅ End of Week 2:
   - Secure app config managed with Key Vault + App Configuration
   - Exam topics 1, 9 → Mastered

✅ End of Week 5:
   - Hybrid data store (Cosmos DB, PostgreSQL, Redis) operational
   - Exam topics 4, 5, 6 → Mastered
   - Ready for Section 4 exam questions

✅ End of Week 7:
   - Serverless order processing pipeline live
   - Exam topics 7, 8 → Mastered
   - Ready for async/event questions

✅ End of Week 10:
   - Full-stack AI app in Container Apps
   - All topics 1-10 → Mastered
   - **EXAM READY** 🎓
```

---

## ⚠️ Common Pitfalls to Avoid

1. **Starting with Docker too early** → Defer until Phase 4
2. **Skipping Key Vault** → Security is foundational
3. **Not understanding partition keys** → Will fail Cosmos questions
4. **Confusing Service Bus & Event Grid** → Study the comparison
5. **Ignoring monitoring until the end** → Integrate from Phase 2
6. **Not doing hands-on labs** → 70% learning should be hands-on
7. **Rushing through vector search** → This is 20% of the exam
8. **Not practicing KQL queries** → Exam has dedicated KQL questions

---

## 📖 Additional Resources

### Microsoft Learn Paths (Free):

- [Azure Cosmos DB Developer](https://learn.microsoft.com/training/paths/az-204-cosmos-db/)
- [Develop Azure Functions](https://learn.microsoft.com/training/modules/develop-azure-functions/)
- [Implement secure cloud solutions](https://learn.microsoft.com/training/paths/az-204-secure-code/)

### Official Exam Resources:

- AI-200 Exam Skills Outline
- Microsoft Learn AI modules
- Azure documentation (bookmark these!)

### .NET-Specific Resources:

- Azure SDK for .NET GitHub
- MSDN magazines on Azure

---

## 📞 Quick Reference: .NET-Specific Commands

```bash
# Create new Azure Function project
func new --template "HTTP trigger" --name MyFunction

# Deploy to ACR
az acr build --registry myregistry --image myapp:latest .

# Create Cosmos DB with CLI
az cosmosdb create --name myaccount --resource-group mygroup --default-consistency-level Eventual

# Deploy container to Container Apps
az containerapp create --name myapp --resource-group mygroup --image myregistry.azurecr.io/myapp:latest

# View Azure Functions logs
func azure functionapp fetch-app-settings MyFunctionApp
```

---

## ✨ Final Notes

This roadmap is **designed specifically for you** as a .NET developer. You have significant advantages:

- Immediate productivity with Azure SDKs (C#-first)
- Strong async/await foundation
- Understanding of enterprise patterns

**The 8-10 week timeline is aggressive but achievable** with consistent effort (8-12 hours/week). By following this phase-by-phase approach, you'll build real skills AND pass the exam.

**Good luck! You've got this! 🚀**

---

_Last Updated: June 17, 2026_  
_Customized for: .NET Developer transitioning to Azure AI_  
_Exam Target: AI-200 Azure AI Cloud Developer Associate_
