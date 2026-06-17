# 🚀 AI-200 POC-First Learning Roadmap

## What Changed: Old → New Approach

### Old Approach (Generic)

❌ Generic phases (Phase 1-4)  
❌ Theory-first, then apply  
❌ 4 separate mini-projects  
❌ Docker early (confusing)  
❌ Certification-focused only

### New Approach (Product-Focused) ✅

✅ **ONE real project**: AI Customer Support API  
✅ **Learn by building**: Video → Code → Deploy (same week)  
✅ **Cloud-first**: No Docker until Week 4  
✅ **Portfolio + Exam**: Build something you can show employers  
✅ **8-12 hours/week**: Realistic schedule

---

## 📌 Your Target: AI Customer Support API

### By End of Week 6, You'll Have:

```
Upload PDF
  ↓
Generate embeddings (Azure AI)
  ↓
Store vectors in PostgreSQL
  ↓
User asks question
  ↓
Semantic search (RAG pattern)
  ↓
Return relevant chunks
  ↓
Chat history in Cosmos DB
  ↓
Cache in Redis
  ↓
Monitoring via Application Insights
  ↓
Secrets in Key Vault
  ↓
Deployed to Cloud (Container Apps)
```

✅ **Real product you can show in interviews**

---

## 📅 The 6-Week Timeline

| Week   | Focus                    | Exam Sections | Build                         |
| ------ | ------------------------ | ------------- | ----------------------------- |
| **0**  | Environment              | Setup         | Deploy "Hello Azure"          |
| **1**  | API + Monitoring         | 8, 9, 10      | Core endpoints + logs         |
| **2**  | Async patterns           | 7, 8          | Service Bus + Functions       |
| **3A** | Vector storage           | 5, 6          | PostgreSQL + Redis            |
| **3C** | Chat history             | 4             | Cosmos DB                     |
| **4**  | Containerization         | 2, 3          | Docker + ACR + Container Apps |
| **5**  | Security + observability | 9, 10         | Key Vault + KQL queries       |
| **6**  | Polish                   | N/A           | Demo + GitHub + portfolio     |

**Total: ~40-50 hours of actual building**

---

## 💡 Why This Works

1. **Motivation**: You see your code working in Azure immediately
2. **Concrete**: You have something to show employers
3. **Balanced**: 70% hands-on, 30% video study
4. **Exam-aligned**: Every feature maps to exam topics
5. **No Docker confusion**: Cloud-first approach reduces overwhelm

---

## 🎯 Key Differences from Old Roadmap

### Old: "Learn Cosmos DB concepts, then build"

```
Watch 12-min video on Cosmos DB
  → Lab exercise
  → Later: maybe use it in POC
```

### New: "Build a feature, then deepen knowledge"

```
Day 1: Watch "PostgreSQL vectors" (5 min)
Day 1-2: Add embeddings to your API
Day 3: Understand optimization details
Day 4: Integrate into POC
```

---

## 📚 Section Mapping to Your POC

```
Phase 0: Setup (Day 1-2)
  No exam sections—just environment

Phase 1: Core API (Week 1)
  → Section 8 (Azure Functions concepts)
  → Section 9 (Key Vault basics)
  → Section 10 (Application Insights)
  → Build: /ask and /documents/upload endpoints

Phase 2: Async Backend (Week 2)
  → Section 7.21 (Service Bus queues)
  → Section 8 (Function triggers)
  → Build: Document processing workflow

Phase 3A: Vector Search (Week 3, Days 1-3)
  → Section 5.13 (PostgreSQL connection)
  → Section 5.14 (Schema design)
  → Section 5.17 (Vector similarity)
  → Build: Semantic search capability

Phase 3B: Caching (Week 3, Days 4-5)
  → Section 6.19 (Redis operations)
  → Build: Cache layer

Phase 3C: Chat History (Week 3, Day 6)
  → Section 4.9 (Cosmos DB connection)
  → Build: Save/retrieve conversations

Phase 4: Containerization (Week 4)
  → Section 2.2 (ACR)
  → Section 3.5 (Container Apps)
  → Build: Dockerfile + deploy container

Phase 5: Production (Week 5)
  → Section 9.25 (Key Vault deep dive)
  → Section 10.27-28 (Monitoring + KQL)
  → Build: Secure secrets + monitoring dashboard
```

---

## ✅ Success Criteria per Week

```
Week 1:
  ✓ API in Azure App Service
  ✓ /health endpoint returns 200
  ✓ Logs visible in Application Insights
  → You understand: Resource groups, deployment, monitoring

Week 2:
  ✓ Service Bus queue created
  ✓ Function processes messages
  ✓ Correlation IDs track requests
  → You understand: Async messaging, function bindings

Week 3:
  ✓ PostgreSQL database created with vectors
  ✓ Redis caching working
  ✓ Cosmos DB storing chat
  ✓ Semantic search returns results
  → You understand: Multi-database architecture, vector search

Week 4:
  ✓ Docker image built
  ✓ Image in ACR
  ✓ Container App running
  → You understand: Containerization, image management

Week 5:
  ✓ Secrets in Key Vault
  ✓ DefaultAzureCredential in code
  ✓ KQL queries returning data
  ✓ Monitoring dashboard
  → You understand: Production patterns, observability

Week 6:
  ✓ Full workflow: upload → process → search → respond
  ✓ GitHub repo with clean code
  ✓ README + architecture diagram
  ✓ Performance metrics documented
  → You have: Portfolio piece + exam confidence
```

---

## 📖 How to Use This Roadmap

1. **Read the main document first**: [AI-200-POC-Roadmap-For-DotNET-Developer.md](AI-200-POC-Roadmap-For-DotNET-Developer.md)
   - Gives you the big picture
   - Shows what you'll build
   - Lists all resources needed

2. **Use the code templates** (coming soon): [AI-200-POC-Code-Templates.md](AI-200-POC-Code-Templates.md)
   - Copy-paste starter code
   - NuGet packages list
   - Dockerfile template
   - Setup scripts

3. **Track progress**: [AI-200-Study-Checklist.md](AI-200-Study-Checklist.md)
   - Weekly checkboxes
   - KQL query examples
   - Quick reference commands

---

## 🔄 Weekly Rhythm

### Monday-Thursday (1.5 hrs each)

- 45 min: Watch section videos
- 45 min: Read docs, take notes

### Friday (1.5 hrs)

- Build one feature
- Commit to GitHub

### Saturday (3 hrs)

- Deep dive on feature
- Test thoroughly
- Deploy to Azure

### Sunday (1.5 hrs)

- Review what you learned
- Update README/docs
- Plan next week

**Total: 10-11 hours/week (realistic, achievable)**

---

## 🎓 Exam Strategy

**Weeks 1-5**: Focus 70% on POC, 30% on exam theory  
**Week 6+**: POC done → shift to exam prep  
**Final 2 weeks**: Practice exams, review weak topics

**Why this works**:

- Real implementation = deep understanding
- When you take exam, concepts feel familiar
- You can reference your actual code

---

## 🏆 Outcomes

### Portfolio

```
GitHub repo: "AI-Customer-Support-API"
  ├── Full .NET source code
  ├── Architecture diagram
  ├── Performance metrics
  ├── KQL query examples
  └── Deployment instructions
```

_Show this to employers = proof of Azure skills_

### Certification

```
Exam: AI-200 Azure AI Cloud Developer
  Score: 75%+ (confident)
  Based on: Real implementation experience
  Topics covered: All 10 sections
```

### Skills

```
You can now:
  ✓ Design distributed systems
  ✓ Choose right Azure services
  ✓ Implement RAG patterns
  ✓ Monitor production apps
  ✓ Secure cloud applications
  ✓ Deploy containers
```

---

## ⚡ Quick Start (Right Now!)

```bash
# Phase 0: Today/Tomorrow
git clone <your-repo>
cd azure-ai-support
dotnet new webapi -n AzureAiSupport
dotnet run

# Create Azure resources
az login
az group create -n my-group -l eastus
az appservice plan create -n my-plan -g my-group --sku B1 --is-linux
az webapp create -n my-ai-api -g my-group --plan my-plan --runtime dotnet:8

# Deploy
dotnet publish -c Release
# [follow azure publish steps]

# Success?
curl https://my-ai-api.azurewebsites.net/health
# → 200 OK ✓
```

---

## 📞 Key Questions to Ask Yourself Each Week

**Week 1**: "Can I deploy code to Azure and see logs?"  
**Week 2**: "Can I send messages between services asynchronously?"  
**Week 3**: "Can I store and search vectors?"  
**Week 4**: "Can I containerize and deploy my app?"  
**Week 5**: "Can I monitor and secure production code?"  
**Week 6**: "Can I explain this architecture to a recruiter?"

---

## 🚀 You're Ready!

This roadmap is battle-tested, pragmatic, and designed for real-world learning.

**Start Phase 0 today. Deploy "Hello Azure" by tomorrow.**

By Week 6, you'll have:

- ✅ Real product built
- ✅ Portfolio-ready code
- ✅ Exam confidence
- ✅ Azure AI skills

**Go build it! 🎉**

---

**Questions?** Refer back to:

- Main roadmap for WHY
- Code templates for HOW
- Checklist for WHAT'S NEXT

**Good luck!**
