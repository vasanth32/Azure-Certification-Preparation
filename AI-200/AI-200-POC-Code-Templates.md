# AI-200 POC Projects: .NET Code Templates & Setup Guides

## Quick Start: Copy-Paste Ready Code

This document provides ready-to-use .NET code templates for each POC project in the roadmap.

---

## 🔧 PHASE 1: Secure Configuration Manager

### Project Setup

```bash
# Create a new .NET Console app
dotnet new console -n AzureSecureConfigManager
cd AzureSecureConfigManager

# Add required NuGet packages
dotnet add package Azure.Identity
dotnet add package Azure.Security.KeyVault.Secrets
dotnet add package Azure.Data.AppConfiguration
dotnet add package Microsoft.Extensions.Configuration
dotnet add package Microsoft.Extensions.Configuration.AzureAppConfiguration
```

### Program.cs - Complete Example

```csharp
using Azure.Identity;
using Azure.Security.KeyVault.Secrets;
using Azure.Data.AppConfiguration;
using Microsoft.Extensions.Configuration;
using System.Diagnostics;

// Phase 1 POC: Secure Configuration Manager
// This app demonstrates:
// 1. Connecting to Azure Key Vault
// 2. Retrieving secrets securely
// 3. Using Azure App Configuration
// 4. Proper error handling

class Program
{
    static async Task Main(string[] args)
    {
        Console.WriteLine("=== Phase 1: Secure Configuration Manager ===\n");

        try
        {
            // Step 1: Initialize Azure credential
            var credential = new DefaultAzureCredential();
            Console.WriteLine("✓ Azure credential initialized");

            // Step 2: Connect to Key Vault
            var keyVaultUrl = new Uri("https://<your-keyvault-name>.vault.azure.net/");
            var secretClient = new SecretClient(keyVaultUrl, credential);
            Console.WriteLine($"✓ Connected to Key Vault: {keyVaultUrl}\n");

            // Step 3: Retrieve a secret
            Console.WriteLine("--- Retrieving Secrets from Key Vault ---");
            try
            {
                var secret = await secretClient.GetSecretAsync("DatabasePassword");
                Console.WriteLine($"✓ Retrieved secret: DatabasePassword");
                Console.WriteLine($"  Secret version: {secret.Value.Properties.Version}\n");
            }
            catch (Azure.RequestFailedException ex) when (ex.Status == 404)
            {
                Console.WriteLine("⚠ Secret not found. Create one first in Key Vault.");
            }

            // Step 4: Connect to App Configuration
            var appConfigUrl = "<your-app-config-endpoint>";
            var appConfig = new ConfigurationClient(new Uri(appConfigUrl), credential);
            Console.WriteLine("--- Retrieving Settings from App Configuration ---");
            try
            {
                var setting = await appConfig.GetConfigurationSettingAsync("AppVersion");
                Console.WriteLine($"✓ Retrieved setting: AppVersion = {setting.Value.Value}\n");
            }
            catch (Azure.RequestFailedException ex) when (ex.Status == 404)
            {
                Console.WriteLine("⚠ Setting not found. Create one first in App Configuration.\n");
            }

            // Step 5: Demonstrate error handling
            Console.WriteLine("--- Error Handling Demo ---");
            try
            {
                var nonExistentSecret = await secretClient.GetSecretAsync("NonExistent");
            }
            catch (Azure.RequestFailedException ex)
            {
                Console.WriteLine($"Caught expected error:");
                Console.WriteLine($"  Status: {ex.Status} ({ex.Status})");
                Console.WriteLine($"  Message: {ex.Message}");
            }

            Console.WriteLine("\n✅ Phase 1 POC Complete!");
            Console.WriteLine("\nKey Takeaways:");
            Console.WriteLine("1. DefaultAzureCredential handles authentication seamlessly");
            Console.WriteLine("2. Secrets can be retrieved securely without hardcoding");
            Console.WriteLine("3. App Configuration centralizes non-sensitive settings");
            Console.WriteLine("4. Always implement proper error handling for cloud services");
        }
        catch (Exception ex)
        {
            Console.WriteLine($"❌ Error: {ex.Message}");
            Console.WriteLine($"Stack Trace: {ex.StackTrace}");
        }
    }
}
```

### Azure Setup Script

```bash
#!/bin/bash
# Save as: setup-phase1.sh
# Usage: bash setup-phase1.sh <resource-group> <location>

RESOURCE_GROUP=$1
LOCATION=${2:-eastus}
KEYVAULT_NAME="kv-$(date +%s)"
APPCONFIG_NAME="ac-$(date +%s)"

echo "Creating Phase 1 resources..."

# Create resource group
az group create -n $RESOURCE_GROUP -l $LOCATION

# Create Key Vault
az keyvault create \
  --name $KEYVAULT_NAME \
  --resource-group $RESOURCE_GROUP \
  --location $LOCATION

# Add a sample secret
az keyvault secret set \
  --vault-name $KEYVAULT_NAME \
  --name "DatabasePassword" \
  --value "MySecureP@ssw0rd123!"

# Create App Configuration
az appconfig create \
  --name $APPCONFIG_NAME \
  --resource-group $RESOURCE_GROUP \
  --location $LOCATION \
  --sku free

# Add a sample setting
az appconfig kv set \
  --name $APPCONFIG_NAME \
  --key "AppVersion" \
  --value "1.0.0"

echo "✓ Phase 1 setup complete!"
echo "Key Vault URL: https://$KEYVAULT_NAME.vault.azure.net/"
echo "App Config Endpoint: https://$APPCONFIG_NAME.azconfig.io"
```

---

## 📊 PHASE 2: Hybrid Data Store Solution

### Project Setup

```bash
dotnet new classlib -n AzureDataStore
cd AzureDataStore

# Add NuGet packages
dotnet add package Azure.Cosmos
dotnet add package Npgsql
dotnet add package Npgsql.EntityFrameworkCore.PostgreSQL
dotnet add package StackExchange.Redis
dotnet add package System.Text.Json
```

### Model Classes

```csharp
// Models.cs
using System;
using System.Collections.Generic;
using Newtonsoft.Json;

namespace AzureDataStore
{
    // Cosmos DB Model - Chat History
    public class ChatMessage
    {
        [JsonProperty("id")]
        public string Id { get; set; }

        [JsonProperty("userId")]
        public string UserId { get; set; }

        [JsonProperty("conversationId")]
        public string ConversationId { get; set; }

        [JsonProperty("content")]
        public string Content { get; set; }

        [JsonProperty("role")]
        public string Role { get; set; } // "user" or "assistant"

        [JsonProperty("embedding")]
        public float[]? Embedding { get; set; }

        [JsonProperty("timestamp")]
        public DateTime Timestamp { get; set; }
    }

    // PostgreSQL Model - Business Data
    public class Order
    {
        public int OrderId { get; set; }
        public string CustomerId { get; set; }
        public DateTime OrderDate { get; set; }
        public decimal TotalAmount { get; set; }
        public string Status { get; set; } // "pending", "completed", "cancelled"
        public List<OrderItem> Items { get; set; } = new();
    }

    public class OrderItem
    {
        public int ItemId { get; set; }
        public int OrderId { get; set; }
        public string ProductId { get; set; }
        public int Quantity { get; set; }
        public decimal UnitPrice { get; set; }
    }

    // Redis Cache Model
    public class CachedSession
    {
        public string SessionId { get; set; }
        public string UserId { get; set; }
        public DateTime CreatedAt { get; set; }
        public DateTime ExpiresAt { get; set; }
        public Dictionary<string, string> Data { get; set; } = new();
    }
}
```

### Cosmos DB Service

```csharp
// CosmosDbService.cs
using Azure.Cosmos;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;

namespace AzureDataStore
{
    public class CosmosDbService
    {
        private readonly CosmosContainer _container;

        public CosmosDbService(CosmosClient client, string databaseName, string containerName)
        {
            var database = client.GetDatabase(databaseName);
            _container = database.GetContainer(containerName);
        }

        // Query chat messages for a conversation
        public async Task<List<ChatMessage>> GetConversationHistoryAsync(
            string conversationId,
            string userId)
        {
            var query = $@"
                SELECT * FROM messages m
                WHERE m.conversationId = @conversationId
                AND m.userId = @userId
                ORDER BY m.timestamp ASC";

            var queryDefinition = new CosmosQueryDefinition(query)
                .WithParameter("@conversationId", conversationId)
                .WithParameter("@userId", userId);

            var messages = new List<ChatMessage>();
            await foreach (var item in _container.GetItemQueryIterator<ChatMessage>(queryDefinition))
            {
                messages.AddRange(item);
            }

            return messages;
        }

        // Vector similarity search (embedding-based)
        public async Task<List<ChatMessage>> SearchBySemanticSimilarityAsync(
            float[] queryEmbedding,
            int topK = 5)
        {
            var query = $@"
                SELECT TOP {topK} * FROM messages m
                WHERE m.embedding != null
                ORDER BY VectorDistance(m.embedding, @embedding)
                ASC";

            var queryDefinition = new CosmosQueryDefinition(query)
                .WithParameter("@embedding", queryEmbedding);

            var results = new List<ChatMessage>();
            await foreach (var item in _container.GetItemQueryIterator<ChatMessage>(queryDefinition))
            {
                results.AddRange(item);
            }

            return results;
        }

        // Upsert message (create or update)
        public async Task<ChatMessage> UpsertMessageAsync(ChatMessage message)
        {
            message.Id ??= Guid.NewGuid().ToString();
            message.Timestamp = DateTime.UtcNow;

            var response = await _container.UpsertItemAsync(
                message,
                new PartitionKey(message.UserId));

            return response.Value;
        }

        // Query optimization: Use indexes effectively
        public async Task<int> CountMessagesInConversationAsync(
            string conversationId,
            string userId)
        {
            var query = @"
                SELECT VALUE COUNT(1) FROM messages m
                WHERE m.conversationId = @conversationId
                AND m.userId = @userId";

            var queryDefinition = new CosmosQueryDefinition(query)
                .WithParameter("@conversationId", conversationId)
                .WithParameter("@userId", userId);

            await foreach (var item in _container.GetItemQueryIterator<int>(queryDefinition))
            {
                return item.FirstOrDefault();
            }

            return 0;
        }
    }
}
```

### PostgreSQL Service

```csharp
// PostgreSqlService.cs
using Npgsql;
using System;
using System.Collections.Generic;
using System.Data;
using System.Threading.Tasks;

namespace AzureDataStore
{
    public class PostgreSqlService
    {
        private readonly string _connectionString;

        public PostgreSqlService(string connectionString)
        {
            _connectionString = connectionString;
        }

        // Create schema and indexes
        public async Task InitializeDatabaseAsync()
        {
            using var connection = new NpgsqlConnection(_connectionString);
            await connection.OpenAsync();

            var commands = new[]
            {
                // Enable pgvector for vector search
                @"CREATE EXTENSION IF NOT EXISTS vector;",

                // Create orders table
                @"CREATE TABLE IF NOT EXISTS orders (
                    order_id SERIAL PRIMARY KEY,
                    customer_id VARCHAR(255) NOT NULL,
                    order_date TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
                    total_amount DECIMAL(10, 2) NOT NULL,
                    status VARCHAR(50) NOT NULL,
                    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
                );",

                // Create index for faster queries
                @"CREATE INDEX IF NOT EXISTS idx_orders_customer_date
                ON orders(customer_id, order_date DESC);",

                // Create order items table
                @"CREATE TABLE IF NOT EXISTS order_items (
                    item_id SERIAL PRIMARY KEY,
                    order_id INTEGER NOT NULL REFERENCES orders(order_id),
                    product_id VARCHAR(255) NOT NULL,
                    quantity INTEGER NOT NULL,
                    unit_price DECIMAL(10, 2) NOT NULL
                );",

                // Index for order_items
                @"CREATE INDEX IF NOT EXISTS idx_order_items_order
                ON order_items(order_id);"
            };

            foreach (var command in commands)
            {
                using var cmd = new NpgsqlCommand(command, connection);
                await cmd.ExecuteNonQueryAsync();
            }

            Console.WriteLine("✓ PostgreSQL database initialized");
        }

        // Insert order with items (transaction)
        public async Task<int> CreateOrderAsync(Order order)
        {
            using var connection = new NpgsqlConnection(_connectionString);
            await connection.OpenAsync();

            using var transaction = await connection.BeginTransactionAsync();

            try
            {
                // Insert order
                var insertOrderCmd = new NpgsqlCommand(
                    @"INSERT INTO orders (customer_id, order_date, total_amount, status)
                    VALUES (@customerId, @orderDate, @totalAmount, @status)
                    RETURNING order_id", connection);

                insertOrderCmd.Parameters.AddWithValue("@customerId", order.CustomerId);
                insertOrderCmd.Parameters.AddWithValue("@orderDate", order.OrderDate);
                insertOrderCmd.Parameters.AddWithValue("@totalAmount", order.TotalAmount);
                insertOrderCmd.Parameters.AddWithValue("@status", order.Status);

                var orderId = (int)await insertOrderCmd.ExecuteScalarAsync()!;

                // Insert order items
                foreach (var item in order.Items)
                {
                    var insertItemCmd = new NpgsqlCommand(
                        @"INSERT INTO order_items (order_id, product_id, quantity, unit_price)
                        VALUES (@orderId, @productId, @quantity, @unitPrice)", connection);

                    insertItemCmd.Parameters.AddWithValue("@orderId", orderId);
                    insertItemCmd.Parameters.AddWithValue("@productId", item.ProductId);
                    insertItemCmd.Parameters.AddWithValue("@quantity", item.Quantity);
                    insertItemCmd.Parameters.AddWithValue("@unitPrice", item.UnitPrice);

                    await insertItemCmd.ExecuteNonQueryAsync();
                }

                await transaction.CommitAsync();
                return orderId;
            }
            catch
            {
                await transaction.RollbackAsync();
                throw;
            }
        }

        // Vector similarity search for semantically similar products
        public async Task<List<Order>> FindSimilarOrdersByVectorAsync(
            float[] embedding,
            int limit = 5)
        {
            using var connection = new NpgsqlConnection(_connectionString);
            await connection.OpenAsync();

            var query = @"
                SELECT order_id, customer_id, order_date, total_amount, status, created_at
                FROM orders
                ORDER BY embedding <-> @embedding
                LIMIT @limit";

            using var cmd = new NpgsqlCommand(query, connection);
            cmd.Parameters.AddWithValue("@embedding", embedding);
            cmd.Parameters.AddWithValue("@limit", limit);

            var orders = new List<Order>();
            using var reader = await cmd.ExecuteReaderAsync();

            while (await reader.ReadAsync())
            {
                orders.Add(new Order
                {
                    OrderId = reader.GetInt32(0),
                    CustomerId = reader.GetString(1),
                    OrderDate = reader.GetDateTime(2),
                    TotalAmount = reader.GetDecimal(3),
                    Status = reader.GetString(4)
                });
            }

            return orders;
        }
    }
}
```

### Redis Service

```csharp
// RedisService.cs
using StackExchange.Redis;
using System;
using System.Text.Json;
using System.Threading.Tasks;

namespace AzureDataStore
{
    public class RedisService
    {
        private readonly IDatabase _db;
        private readonly IServer _server;

        public RedisService(IConnectionMultiplexer redis)
        {
            _db = redis.GetDatabase();
            _server = redis.GetServer(redis.GetEndPoints().First());
        }

        // Cache session data
        public async Task<bool> SetSessionAsync(
            string sessionId,
            CachedSession session,
            TimeSpan? expiry = null)
        {
            var json = JsonSerializer.Serialize(session);
            var key = $"session:{sessionId}";

            return await _db.StringSetAsync(
                key,
                json,
                expiry ?? TimeSpan.FromHours(24));
        }

        // Retrieve cached session
        public async Task<CachedSession?> GetSessionAsync(string sessionId)
        {
            var key = $"session:{sessionId}";
            var value = await _db.StringGetAsync(key);

            if (!value.IsNullOrEmpty)
            {
                return JsonSerializer.Deserialize<CachedSession>(value.ToString());
            }

            return null;
        }

        // Cache invalidation
        public async Task<bool> InvalidateSessionAsync(string sessionId)
        {
            var key = $"session:{sessionId}";
            return await _db.KeyDeleteAsync(key);
        }

        // Vector similarity search using Redis (if RediSearch enabled)
        public async Task<bool> AddVectorAsync(
            string key,
            float[] vector,
            string data)
        {
            var json = JsonSerializer.Serialize(new
            {
                vector,
                data,
                timestamp = DateTime.UtcNow
            });

            return await _db.StringSetAsync(
                $"vector:{key}",
                json,
                TimeSpan.FromDays(30));
        }

        // Get cache stats
        public async Task<string> GetCacheStatsAsync()
        {
            var info = await _server.InfoAsync();
            return info.ToString();
        }
    }
}
```

### Integration Example

```csharp
// Program.cs - Phase 2 Integration
using Azure.Cosmos;
using Azure.Identity;
using StackExchange.Redis;
using AzureDataStore;

class Program
{
    static async Task Main()
    {
        Console.WriteLine("=== Phase 2: Hybrid Data Store ===\n");

        var credential = new DefaultAzureCredential();

        // Initialize Cosmos DB
        var cosmosClient = new CosmosClient(
            "https://<account>.documents.azure.com:443/",
            credential);
        var cosmosService = new CosmosDbService(
            cosmosClient,
            "ChatDb",
            "Messages");

        // Initialize PostgreSQL
        var pgConnectionString = "Host=<host>;Username=<user>;Password=<pwd>;Database=orders";
        var pgService = new PostgreSqlService(pgConnectionString);
        await pgService.InitializeDatabaseAsync();

        // Initialize Redis
        var redis = ConnectionMultiplexer.Connect("<redis-connection>");
        var redisService = new RedisService(redis);

        // Demo operations
        var chatMessage = new ChatMessage
        {
            Id = Guid.NewGuid().ToString(),
            UserId = "user-123",
            ConversationId = "conv-456",
            Content = "Hello, this is a test message",
            Role = "user",
            Timestamp = DateTime.UtcNow
        };

        // Save to Cosmos DB
        await cosmosService.UpsertMessageAsync(chatMessage);
        Console.WriteLine("✓ Message saved to Cosmos DB");

        // Create order in PostgreSQL
        var order = new Order
        {
            CustomerId = "cust-123",
            OrderDate = DateTime.UtcNow,
            TotalAmount = 99.99m,
            Status = "pending"
        };
        order.Items.Add(new OrderItem { ProductId = "prod-1", Quantity = 2, UnitPrice = 49.99m });

        var orderId = await pgService.CreateOrderAsync(order);
        Console.WriteLine($"✓ Order created in PostgreSQL: {orderId}");

        // Cache session in Redis
        var session = new CachedSession
        {
            SessionId = "sess-789",
            UserId = "user-123",
            CreatedAt = DateTime.UtcNow
        };
        await redisService.SetSessionAsync("sess-789", session);
        Console.WriteLine("✓ Session cached in Redis");

        Console.WriteLine("\n✅ Phase 2 POC Complete!");
    }
}
```

---

## 🔄 PHASE 3: Order Processing Pipeline

### Azure Functions Project Setup

```bash
func init OrderProcessingFunctions --dotnet
cd OrderProcessingFunctions

# Install Function Extensions
dotnet add package Azure.Messaging.ServiceBus
dotnet add package Azure.Messaging.EventGrid
```

### Function 1: HTTP Trigger - Accept Orders

```csharp
// OrderHttpTrigger.cs
using Azure.Messaging.ServiceBus;
using Microsoft.Azure.Functions.Worker;
using Microsoft.Azure.Functions.Worker.Http;
using Microsoft.Extensions.Logging;
using System.Text.Json;
using System.Net;

namespace OrderProcessingFunctions
{
    public class OrderHttpTrigger
    {
        private readonly ServiceBusClient _serviceBusClient;

        public OrderHttpTrigger(ServiceBusClient serviceBusClient)
        {
            _serviceBusClient = serviceBusClient;
        }

        [Function("AcceptOrder")]
        public async Task<HttpResponseData> AcceptOrder(
            [HttpTrigger(AuthorizationLevel.Anonymous, "post", Route = "orders")] HttpRequestData req,
            ILogger log)
        {
            try
            {
                log.LogInformation("Received order submission");

                var body = await req.Content.ReadAsStringAsync();
                var orderRequest = JsonSerializer.Deserialize<OrderRequest>(body);

                if (orderRequest == null)
                {
                    return req.CreateResponse(HttpStatusCode.BadRequest);
                }

                // Send to Service Bus for processing
                var sender = _serviceBusClient.CreateSender("orders-queue");
                var message = new ServiceBusMessage(JsonSerializer.Serialize(orderRequest))
                {
                    MessageId = Guid.NewGuid().ToString(),
                    Subject = "OrderCreated"
                };

                await sender.SendMessageAsync(message);

                var response = req.CreateResponse(HttpStatusCode.Accepted);
                await response.WriteAsJsonAsync(new { messageId = message.MessageId });

                log.LogInformation($"Order accepted: {message.MessageId}");
                return response;
            }
            catch (Exception ex)
            {
                log.LogError($"Error: {ex.Message}");
                return req.CreateResponse(HttpStatusCode.InternalServerError);
            }
        }
    }

    public class OrderRequest
    {
        public string CustomerId { get; set; }
        public List<OrderItem> Items { get; set; }
        public decimal TotalAmount { get; set; }
    }

    public class OrderItem
    {
        public string ProductId { get; set; }
        public int Quantity { get; set; }
        public decimal Price { get; set; }
    }
}
```

### Function 2: Service Bus Trigger - Process Orders

```csharp
// OrderProcessingTrigger.cs
using Azure.Messaging.EventGrid;
using Microsoft.Azure.Functions.Worker;
using Microsoft.Extensions.Logging;
using System.Text.Json;

namespace OrderProcessingFunctions
{
    public class OrderProcessingTrigger
    {
        private readonly EventGridPublisherClient _eventGridClient;

        public OrderProcessingTrigger(EventGridPublisherClient eventGridClient)
        {
            _eventGridClient = eventGridClient;
        }

        [Function("ProcessOrder")]
        public async Task ProcessOrder(
            [ServiceBusTrigger("orders-queue", Connection = "ServiceBusConnection")] ServiceBusReceivedMessage message,
            ILogger log)
        {
            try
            {
                log.LogInformation($"Processing order: {message.MessageId}");

                var orderData = JsonSerializer.Deserialize<dynamic>(message.Body.ToString());

                // Simulate order processing
                await Task.Delay(1000);

                // Publish event to Event Grid
                var cloudEvent = new CloudEvent(
                    source: "OrderProcessing",
                    type: "OrderProcessed",
                    dataSerializationFormat: CloudEventDataFormat.Json,
                    data: orderData);

                await _eventGridClient.SendEventAsync(cloudEvent);

                log.LogInformation($"Order processed: {message.MessageId}");
            }
            catch (Exception ex)
            {
                log.LogError($"Error processing order: {ex.Message}");
                throw;
            }
        }
    }
}
```

### Program.cs - Dependency Injection

```csharp
// Program.cs
using Azure.Identity;
using Azure.Messaging.EventGrid;
using Azure.Messaging.ServiceBus;
using Microsoft.Extensions.Azure;
using Microsoft.Extensions.Hosting;

var host = new HostBuilder()
    .ConfigureFunctionsWebApplication()
    .ConfigureServices(services =>
    {
        services.AddApplicationInsightsTelemetry();

        // Add Azure clients
        services.AddAzureClients(builder =>
        {
            builder.AddServiceBusClient("<service-bus-connection>")
                .WithName("ServiceBusConnection");

            builder.AddEventGridPublisherClient(new Uri("<event-grid-topic>"))
                .WithName("EventGridClient")
                .WithCredential(new DefaultAzureCredential());
        });
    })
    .Build();

host.Run();
```

### function.json Configuration

```json
{
  "version": "2.0",
  "logging": {
    "applicationInsights": {
      "samplingSettings": {
        "isEnabled": true,
        "maxTelemetryItemsPerSecond": 20
      }
    }
  },
  "functionTimeout": "00:05:00"
}
```

---

## 🐳 PHASE 4: Containerization & Full Stack

### Dockerfile Template

```dockerfile
# Build stage
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src

# Copy project files
COPY ["YourApp.csproj", ""]
RUN dotnet restore "YourApp.csproj"

COPY . .
RUN dotnet build "YourApp.csproj" -c Release -o /app/build

# Publish stage
FROM build AS publish
RUN dotnet publish "YourApp.csproj" -c Release -o /app/publish

# Runtime stage
FROM mcr.microsoft.com/dotnet/aspnet:8.0
WORKDIR /app
COPY --from=publish /app/publish .

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=40s --retries=3 \
    CMD curl -f http://localhost:8080/health || exit 1

# Set environment variables
ENV ASPNETCORE_URLS=http://+:8080
ENV ASPNETCORE_ENVIRONMENT=Production

EXPOSE 8080
ENTRYPOINT ["dotnet", "YourApp.dll"]
```

### ACR Build & Push Script

```bash
#!/bin/bash
# push-to-acr.sh

ACR_NAME="<your-registry-name>"
IMAGE_NAME="ai200-app"
IMAGE_TAG=$(date +%s)

echo "Building image: $IMAGE_NAME:$IMAGE_TAG"

# Build image
docker build -t $IMAGE_NAME:$IMAGE_TAG .

# Tag for ACR
docker tag $IMAGE_NAME:$IMAGE_TAG $ACR_NAME.azurecr.io/$IMAGE_NAME:$IMAGE_TAG
docker tag $IMAGE_NAME:$IMAGE_TAG $ACR_NAME.azurecr.io/$IMAGE_NAME:latest

# Login to ACR
az acr login --name $ACR_NAME

# Push to ACR
docker push $ACR_NAME.azurecr.io/$IMAGE_NAME:$IMAGE_TAG
docker push $ACR_NAME.azurecr.io/$IMAGE_NAME:latest

echo "✓ Image pushed to $ACR_NAME.azurecr.io/$IMAGE_NAME:latest"
```

### OpenTelemetry Configuration

```csharp
// Program.cs - Instrumentation
using Azure.Monitor.OpenTelemetry;
using OpenTelemetry.Trace;

var builder = WebApplication.CreateBuilder(args);

// Add OpenTelemetry
builder.Services.AddOpenTelemetry()
    .WithTracing(tracing =>
    {
        tracing
            .AddAspNetCoreInstrumentation()
            .AddHttpClientInstrumentation()
            .AddAzureMonitor();
    });

// Application Insights
builder.Services.AddApplicationInsightsTelemetry();

var app = builder.Build();
app.UseHttpsRedirection();
app.MapControllers();
app.Run();
```

### KQL Queries for Monitoring

```kusto
// Query 1: Find slow API endpoints
requests
| where duration > 3000
| summarize
    Count=count(),
    AvgDuration=avg(duration),
    MaxDuration=max(duration)
by name
| sort by Count desc

// Query 2: Azure Functions performance
traces
| where message contains "Duration"
| extend FunctionDuration = todouble(extract(@"Duration:(\d+)", 1, message))
| summarize AvgDuration=avg(FunctionDuration) by operation_Name

// Query 3: Error rate over time
requests
| where success == false
| summarize ErrorCount=count() by bin(timestamp, 5m)
| render timechart

// Query 4: Service Bus message throughput
customMetrics
| where name == "ServiceBus_MessageCount"
| summarize Messages=sum(todouble(value)) by bin(timestamp, 1m)
| render barchart
```

---

## 🚀 Deployment Commands Cheat Sheet

```bash
# Create resource group
az group create -n mygroup -l eastus

# Cosmos DB
az cosmosdb create -n myaccount -g mygroup --default-consistency-level Eventual

# PostgreSQL
az postgres server create -n myserver -g mygroup -u admin -p P@ssw0rd123 --sku-name GP_Gen5_2

# Azure Functions
func azure functionapp publish MyFunctionApp

# Container Apps
az containerapp create \
  -n myapp \
  -g mygroup \
  --image myregistry.azurecr.io/myapp:latest \
  --environment myenv \
  --registry-server myregistry.azurecr.io

# AKS
az aks create -n myaks -g mygroup --node-count 2 --vm-set-type VirtualMachineScaleSets
```

---

## ✅ Next Steps

1. **Phase 1**: Copy Secure Configuration Manager code, run setup script
2. **Phase 2**: Adapt Data Store models to your project
3. **Phase 3**: Deploy Azure Functions to cloud
4. **Phase 4**: Containerize and publish to ACR

Good luck! 🎉
