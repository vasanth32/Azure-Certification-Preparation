# AI-200 Learning Checklist & Quick Reference Guide

**Your Personalized Study Companion**

---

## 📋 Phase-by-Phase Checklist

### PHASE 1: Azure Basics & Security (Weeks 1-2)

**Goal:** 70 hours prerequisites + secure configuration\*\*

#### Week 1 Checklist

- [ ] Azure account created & subscription active
- [ ] CLI, SDK, and VS Code set up
- [ ] Watched Section 1 (Introduction) - 2 min
- [ ] Watched Section 9 (Security) - 13 min combined
  - [ ] Key Vault lesson 25
  - [ ] App Configuration lesson 26
- [ ] Read Azure Key Vault documentation
- [ ] Read App Configuration documentation
- [ ] Created Key Vault in Azure Portal
- [ ] Created App Configuration in Azure Portal

#### Week 2 Checklist

- [ ] .NET Console app created (`AzureSecureConfigManager`)
- [ ] NuGet packages installed:
  - [ ] Azure.Identity
  - [ ] Azure.Security.KeyVault.Secrets
  - [ ] Azure.Data.AppConfiguration
- [ ] Code written: Retrieve secret from Key Vault
- [ ] Code written: Read setting from App Configuration
- [ ] Error handling implemented
- [ ] Unit tests written for secret retrieval
- [ ] POC runs successfully locally
- [ ] Pod documentation created
- [ ] Exam tip: DefaultAzureCredential patterns understood

#### Phase 1 Deliverables Checklist

- [ ] Key Vault instance with ≥2 secrets
- [ ] App Configuration instance with ≥2 settings
- [ ] Working .NET Console app
- [ ] GitHub repo created with Phase 1 code
- [ ] Learning notes document
- [ ] **Self-test:** Can you explain why DefaultAzureCredential is better than connection strings?

---

### PHASE 2: Data Storage Layer (Weeks 3-5)

**Goal:** 3-database hybrid architecture\*\*

#### Week 3 Checklist

- [ ] Watched Section 4: Cosmos DB videos
  - [ ] 4.9: Connect & Query (12 min)
  - [ ] 4.10: Query Optimization (11 min)
  - [ ] 4.11: Vector Search (8 min)
  - [ ] 4.12: Change Feed (6 min)
- [ ] Created Cosmos DB account in Azure
- [ ] Created `ChatDb` database
- [ ] Created `Messages` container with partition key `/userId`
- [ ] Studied Cosmos DB RU calculation
- [ ] Read about Cosmos DB indexing policy

#### Week 4 Checklist

- [ ] Watched Section 5: PostgreSQL videos
  - [ ] 5.13: Connect & Query (7 min)
  - [ ] 5.14: Schema & Indexing (6 min)
  - [ ] 5.16: Compute Resources (8 min)
  - [ ] 5.17: Vector Search (4 min)
- [ ] Created Azure Database for PostgreSQL
- [ ] Created tables (orders, order_items)
- [ ] Installed pgvector extension
- [ ] Created indexes on key columns
- [ ] Tested vector similarity queries
- [ ] Watched Section 6: Redis videos
  - [ ] 6.19: Data Operations (1 min)
  - [ ] 6.20: Vector Indexing (5 min)
- [ ] Created Azure Managed Redis instance
- [ ] Tested basic cache operations

#### Week 5 Checklist

- [ ] .NET Data Service layer created
  - [ ] CosmosDbService class
  - [ ] PostgreSqlService class
  - [ ] RedisService class
- [ ] Cosmos DB operations:
  - [ ] Query with partition key
  - [ ] Vector similarity search
  - [ ] Upsert operations
  - [ ] Change feed implementation
- [ ] PostgreSQL operations:
  - [ ] Connection pooling
  - [ ] Transaction handling
  - [ ] Index creation
  - [ ] Vector similarity queries
- [ ] Redis operations:
  - [ ] Cache set/get
  - [ ] Session storage
  - [ ] Cache invalidation
- [ ] Performance testing:
  - [ ] Measured RU consumption
  - [ ] Query execution times
  - [ ] Cache hit rates
- [ ] Load testing:
  - [ ] Simulated 100+ concurrent users
  - [ ] Recorded performance metrics
- [ ] API created with all 3 databases integrated

#### Phase 2 Deliverables Checklist

- [ ] Cosmos DB with sample chat data
- [ ] PostgreSQL with sample orders
- [ ] Redis with cached sessions
- [ ] .NET API returning data from all 3
- [ ] Performance comparison document:
  - [ ] Cosmos DB RU costs
  - [ ] PostgreSQL query times
  - [ ] Redis cache hit %
- [ ] Architecture diagram
- [ ] **Self-test:** When would you choose Cosmos DB vs PostgreSQL for this scenario?

---

### PHASE 3: Serverless & Event-Driven (Weeks 6-7)

**Goal:** Order processing pipeline with messaging\*\*

#### Week 6 Checklist

- [ ] Watched Section 7: Event/Message-Based
  - [ ] 7.21: Service Bus (1 min)
  - [ ] 7.22: Event Grid (12 min)
- [ ] Watched Section 8: Azure Functions
  - [ ] 8.23: Build Serverless APIs (10 min)
  - [ ] 8.24: Configure & Deploy (time varies)
- [ ] Created Service Bus namespace
- [ ] Created queue: `orders-queue`
- [ ] Created Event Grid topic: `orders-topic`
- [ ] Studied Service Bus vs Event Grid comparison
- [ ] Read Azure Functions documentation

#### Week 7 Checklist

- [ ] Azure Functions project created
- [ ] Function 1: HTTP Trigger (AcceptOrder)
  - [ ] Accepts POST with order data
  - [ ] Sends message to Service Bus
  - [ ] Returns 202 Accepted
  - [ ] Includes request/response logging
- [ ] Function 2: Service Bus Trigger (ProcessOrder)
  - [ ] Triggered by Service Bus message
  - [ ] Processes order (simulated)
  - [ ] Publishes to Event Grid
  - [ ] Includes error handling
- [ ] Function 3: Event Grid Trigger (optional)
  - [ ] Listens for OrderProcessed event
  - [ ] Logs event details
- [ ] local.settings.json configured
- [ ] Deployed to Azure
- [ ] Tested end-to-end workflow:
  - [ ] Submit order via HTTP
  - [ ] Confirm message in Service Bus
  - [ ] Verify processing function runs
  - [ ] Check Event Grid events
- [ ] Application Insights monitoring
- [ ] Documentation with sequence diagram

#### Phase 3 Deliverables Checklist

- [ ] Azure Function App deployed
- [ ] Service Bus with queues
- [ ] Event Grid topic with subscriptions
- [ ] Working order pipeline (end-to-end)
- [ ] Monitoring dashboard
- [ ] Request/response examples
- [ ] **Self-test:** What's the difference between Service Bus and Event Grid?

---

### PHASE 4: Containers & Orchestration (Weeks 8-10)

**Goal:** Full-stack containerized application\*\*

#### Week 8 Checklist

- [ ] **Docker Desktop installed**
  - [ ] Verified: `docker --version`
  - [ ] Verified: `docker run hello-world`
- [ ] Watched Section 2: Container Hosting
  - [ ] 2.2: ACR Management (13 min)
  - [ ] 2.3: ACR Tasks (time varies)
  - [ ] 2.4: Deploy to App Service (time varies)
- [ ] Watched Section 3: Orchestration
  - [ ] 3.5: Container Apps (7 min)
  - [ ] 3.6: KEDA (12 min) - optional
  - [ ] 3.7: AKS (9 min) - optional
  - [ ] 3.8: Monitoring (12 min)
- [ ] Created Azure Container Registry
- [ ] Read Azure Container Apps documentation
- [ ] Created test Dockerfile
- [ ] Built first image locally
- [ ] Pushed image to ACR

#### Week 9 Checklist

- [ ] Dockerfile optimized for .NET
  - [ ] Multi-stage build (SDK → publish → runtime)
  - [ ] Minimized image size
  - [ ] Added health check
  - [ ] Set environment variables
- [ ] CI/CD script created (ACR build)
- [ ] Local image tested thoroughly
- [ ] Image pushed to ACR
- [ ] Watched Section 10: Monitoring
  - [ ] 10.27: OpenTelemetry (8 min)
  - [ ] 10.28: KQL Queries (5 min)
- [ ] OpenTelemetry configured in .NET
  - [ ] Traces configured
  - [ ] Metrics configured
  - [ ] Application Insights connected
- [ ] KQL queries written:
  - [ ] Query 1: Find slow endpoints
  - [ ] Query 2: Function performance
  - [ ] Query 3: Error rates
  - [ ] Query 4: Message throughput

#### Week 10 Checklist

- [ ] Deployed to Azure Container Apps
  - [ ] Environment created
  - [ ] Container app created
  - [ ] Image from ACR
  - [ ] Environment variables set
  - [ ] Secrets from Key Vault
- [ ] Deployed to AKS (optional)
  - [ ] AKS cluster created
  - [ ] Deployment YAML created
  - [ ] Service created
  - [ ] Image deployed
- [ ] KEDA autoscaling configured (if applicable)
- [ ] Monitoring dashboard created
  - [ ] Performance metrics
  - [ ] Error rates
  - [ ] Request duration
  - [ ] Resource utilization
- [ ] Load testing performed
- [ ] KQL queries executed
- [ ] Full-stack POC working:
  - [ ] Frontend → Backend
  - [ ] Backend → Cosmos DB
  - [ ] Backend → PostgreSQL
  - [ ] Backend → Redis
  - [ ] Functions → Service Bus
  - [ ] Telemetry → Application Insights

#### Phase 4 Deliverables Checklist

- [ ] Dockerfile optimized
- [ ] Image in ACR
- [ ] Deployed to Container Apps or AKS
- [ ] OpenTelemetry fully configured
- [ ] KQL queries working
- [ ] Monitoring dashboard
- [ ] Performance test results
- [ ] Architecture documentation
- [ ] **Self-test:** Explain when to use Container Apps vs AKS

---

## 🎯 Exam Preparation Summary

### Topics Mastered (Mark when complete)

| Section | Topic               | Status | Confidence |
| ------- | ------------------- | ------ | ---------- |
| 1       | Introduction        | ⬜     | %          |
| 2.2     | ACR Management      | ⬜     | %          |
| 2.3     | ACR Tasks           | ⬜     | %          |
| 2.4     | App Service         | ⬜     | %          |
| 3.5     | Container Apps      | ⬜     | %          |
| 3.6     | KEDA                | ⬜     | %          |
| 3.7     | AKS                 | ⬜     | %          |
| 3.8     | Monitoring          | ⬜     | %          |
| 4.9     | Cosmos Connect      | ⬜     | %          |
| 4.10    | Cosmos Optimization | ⬜     | %          |
| 4.11    | Vector Search       | ⬜     | %          |
| 4.12    | Change Feed         | ⬜     | %          |
| 5.13    | PostgreSQL Connect  | ⬜     | %          |
| 5.14    | Schema Design       | ⬜     | %          |
| 5.15    | Indexing            | ⬜     | %          |
| 5.16    | Compute Resources   | ⬜     | %          |
| 5.17    | Vector Similarity   | ⬜     | %          |
| 6.19    | Redis Operations    | ⬜     | %          |
| 6.20    | Redis Vectors       | ⬜     | %          |
| 7.21    | Service Bus         | ⬜     | %          |
| 7.22    | Event Grid          | ⬜     | %          |
| 8.23    | Serverless APIs     | ⬜     | %          |
| 8.24    | Deploy Functions    | ⬜     | %          |
| 9.25    | Key Vault           | ⬜     | %          |
| 9.26    | App Configuration   | ⬜     | %          |
| 10.27   | OpenTelemetry       | ⬜     | %          |
| 10.28   | KQL Queries         | ⬜     | %          |

---

## 💾 Study Resources Quick Links

### Microsoft Official

- [ ] [Cosmos DB Learning Path](https://learn.microsoft.com/training/paths/az-204-cosmos-db/)
- [ ] [Azure Functions Learning Path](https://learn.microsoft.com/training/modules/develop-azure-functions/)
- [ ] [Container Apps Documentation](https://learn.microsoft.com/azure/container-apps/)
- [ ] [Azure Security Best Practices](https://learn.microsoft.com/azure/security/)

### Documentation Bookmarks

- [ ] [Cosmos DB Docs](https://learn.microsoft.com/azure/cosmos-db/)
- [ ] [PostgreSQL Docs](https://learn.microsoft.com/azure/postgresql/)
- [ ] [Redis Docs](https://learn.microsoft.com/azure/azure-cache-for-redis/)
- [ ] [Service Bus Docs](https://learn.microsoft.com/azure/service-bus-messaging/)
- [ ] [Key Vault Docs](https://learn.microsoft.com/azure/key-vault/)

---

## 🧪 Practice Problems by Topic

### Cosmos DB (Most Important - 25% of exam)

- [ ] Design partition key for chat app
- [ ] Calculate RU cost for query
- [ ] Optimize index policy
- [ ] Implement vector search
- [ ] Explain change feed use cases

### PostgreSQL (15% of exam)

- [ ] Create optimal indexes
- [ ] Write efficient queries
- [ ] Implement vector search
- [ ] Design schemas

### Security (15% of exam)

- [ ] Retrieve secrets from Key Vault
- [ ] Use DefaultAzureCredential
- [ ] Configure app settings

### Functions & Messaging (15% of exam)

- [ ] Create function triggers
- [ ] Use Service Bus
- [ ] Publish Event Grid events

### Containers (15% of exam)

- [ ] Write Dockerfile
- [ ] Build and push to ACR
- [ ] Deploy to Container Apps

### Monitoring (10% of exam)

- [ ] Write KQL queries
- [ ] Configure OpenTelemetry
- [ ] Analyze performance

---

## 📝 Quick Reference Commands

### Azure CLI

```bash
# Cosmos DB
az cosmosdb create -n mydb -g mygroup
az cosmosdb sql database create -a mydb -g mygroup -d mydb
az cosmosdb sql container create -a mydb -d mydb -g mygroup -n mycontainer -p /userId

# PostgreSQL
az postgres flexible-server create -n myserver -g mygroup -u admin

# Service Bus
az servicebus namespace create -n mybus -g mygroup
az servicebus queue create -n orders --namespace-name mybus -g mygroup

# Container Registry
az acr create -n myregistry -g mygroup --sku basic

# Container Apps
az containerapp create -n myapp -g mygroup --image myregistry.azurecr.io/myapp:latest
```

### .NET CLI

```bash
# Create projects
dotnet new console -n MyApp
dotnet new functionapp -n MyFunctions
dotnet new webapi -n MyApi

# Add packages
dotnet add package Azure.Cosmos
dotnet add package Azure.Messaging.ServiceBus
dotnet add package Azure.Monitor.OpenTelemetry

# Deploy Functions
func azure functionapp publish MyFunctionApp

# Docker
docker build -t myapp:latest .
docker run -it myapp:latest
```

### Git Workflow

```bash
git clone <repo>
cd <repo>
git checkout -b feature/phase-1
git add .
git commit -m "Phase 1: Secure configuration"
git push origin feature/phase-1
git checkout main
git merge feature/phase-1
```

---

## 🎓 Exam Day Preparation (Last 2 weeks)

### 2 Weeks Before

- [ ] Complete all 4 phases
- [ ] Review weak areas
- [ ] Take practice exams
- [ ] Revisit vector search topics
- [ ] Practice partition key design

### 1 Week Before

- [ ] Review all KQL queries
- [ ] Review Cosmos DB RU calculations
- [ ] Practice Service Bus messaging
- [ ] Review Docker best practices
- [ ] Mock exam attempt

### Day Before

- [ ] Light review only
- [ ] Get good sleep
- [ ] Test exam environment (Pearson Vue)
- [ ] Review last weak area

### Exam Day

- [ ] Arrive 15 minutes early
- [ ] Take notes during exam
- [ ] Flag difficult questions
- [ ] Review flagged questions at end
- [ ] Submit exam

### After Exam

- [ ] Record which topics felt weak
- [ ] Update learning notes
- [ ] Schedule retake if needed

---

## 💬 Common Exam Questions to Prepare For

**Cosmos DB:**

- "Design a partition key for X scenario"
- "What's the RU cost for this query?"
- "How would you optimize this index?"

**PostgreSQL:**

- "Write a vector similarity query"
- "Design an efficient schema"

**Security:**

- "How should you store connection strings?"
- "What's the difference between Key Vault and App Configuration?"

**Functions:**

- "When would you use Service Bus vs Event Grid?"
- "How do you handle errors in functions?"

**Containers:**

- "What's wrong with this Dockerfile?"
- "When should you use AKS vs Container Apps?"

**Monitoring:**

- "Write a KQL query to find..."
- "How would you trace this operation?"

---

## ✅ Final Checklist Before Exam

### Knowledge

- [ ] All 10 sections studied
- [ ] All 28 topics covered
- [ ] Practice problems completed
- [ ] Mock exams scored >75%

### Practical Skills

- [ ] Cosmos DB queries written from memory
- [ ] PostgreSQL schema designed
- [ ] Service Bus messaging implemented
- [ ] Dockerfile created
- [ ] KQL queries written
- [ ] OpenTelemetry configured

### Confidence Levels

- [ ] Confident in Cosmos DB (>90%)
- [ ] Confident in Azure Functions (>85%)
- [ ] Confident in Security (>90%)
- [ ] Confident in Containers (>80%)
- [ ] Confident in Monitoring (>75%)

---

## 📞 Troubleshooting Quick Guide

| Problem                      | Solution                                         |
| ---------------------------- | ------------------------------------------------ |
| DefaultAzureCredential fails | Check `az login`, ensure RBAC assigned           |
| Cosmos DB RU limits          | Check partition key distribution, optimize index |
| PostgreSQL slow queries      | Add index, analyze EXPLAIN ANALYZE               |
| Function won't trigger       | Check binding configuration, app settings        |
| Docker build fails           | Check .NET SDK version, Dockerfile syntax        |
| OpenTelemetry not showing    | Check Application Insights credentials           |
| KQL query returns nothing    | Verify table name, time range, field names       |

---

## 📊 Progress Tracker

```
Week  Phase  Progress  Status
────────────────────────────
1-2   Phase 1  [ 0%] Not Started
3-5   Phase 2  [ 0%] Not Started
6-7   Phase 3  [ 0%] Not Started
8-10  Phase 4  [ 0%] Not Started
      Exam Prep [0%] Not Started

Update weekly:
Week 1:  [████░░░░] 40%
Week 2:  [████████] 100%
Week 3:  [██░░░░░░] 20%
```

---

## 🎯 Your Success Formula

**Success = (Video Study × 20%) + (Hands-On Practice × 50%) + (Real POC × 30%)**

- **20% Video Study** → Understand concepts
- **50% Hands-On Labs** → Practice implementation
- **30% Real POC Project** → Build real solution

This roadmap gives you the right balance. Stick to it!

---

**Last Updated:** June 17, 2026  
**Status:** Ready to Start  
**Estimated Timeline:** 8-10 weeks  
**Target Score:** 75%+ (Passing) / 85%+ (Excellent)

**GO GET THAT CERTIFICATION! 🚀**
