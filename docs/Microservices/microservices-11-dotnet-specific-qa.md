# Microservices — 11. .NET-Specific Microservices — Interview Q&A

---

### Q1. How do you build Microservices using ASP.NET Core?

**Answer:**
"Each microservice is its own ASP.NET Core Web API project — its own solution/project, its own `Program.cs` bootstrapping its dependencies, its own Dockerfile, its own database context. Cross-cutting concerns (health checks, logging, auth) get configured per service via the standard ASP.NET Core middleware pipeline. Shared code that's genuinely common (e.g., a shared contracts/DTO library) goes in a small shared NuGet package — kept minimal, since over-sharing code between microservices reintroduces coupling."

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
builder.Services.AddDbContext<OrderDbContext>(opt => opt.UseSqlServer(connectionString));
builder.Services.AddHealthChecks().AddSqlServer(connectionString);

var app = builder.Build();
app.MapControllers();
app.MapHealthChecks("/health");
app.Run();
```

---

### Q2. How do you implement an API Gateway in .NET? (Ocelot, YARP)

**Answer:**
"Ocelot is a .NET API Gateway with JSON-based route configuration and features such as routing, authentication integration, rate limiting, and aggregation. YARP (Yet Another Reverse Proxy) is Microsoft's extensible reverse-proxy toolkit for building custom proxy and gateway solutions with ASP.NET Core. Compare their routing, transformation, deployment, operational, and extensibility requirements rather than assuming one is the right choice for every gateway."

```json
// Ocelot route example
{
  "Routes": [
    {
      "DownstreamPathTemplate": "/api/orders/{id}",
      "DownstreamScheme": "https",
      "DownstreamHostAndPorts": [{ "Host": "order-service", "Port": 443 }],
      "UpstreamPathTemplate": "/gateway/orders/{id}"
    }
  ]
}
```

---

### Q3. How do you implement communication between services? (HttpClient, gRPC, MassTransit)

**Answer:**
"For synchronous REST calls, `HttpClient` via `IHttpClientFactory` (avoids socket exhaustion issues from manually managing `HttpClient` instances), often wrapped with Polly policies for retry/circuit breaker. For high-performance internal calls, gRPC with `Grpc.AspNetCore` and generated client/server code from `.proto` contracts. For async/event-driven messaging, MassTransit is the standard .NET abstraction over brokers (RabbitMQ, Azure Service Bus, Kafka) — it handles serialization, retries, and routing without hand-rolling broker-specific code."

```csharp
// IHttpClientFactory + Polly
builder.Services.AddHttpClient<InventoryClient>()
    .AddTransientHttpErrorPolicy(policy => policy.WaitAndRetryAsync(3, i => TimeSpan.FromSeconds(i)));

// MassTransit publish
await _bus.Publish(new OrderCreated { OrderId = order.Id });
```

---

### Q4. How do you implement Health Checks in ASP.NET Core?

**Answer:**
"Using the built-in `Microsoft.Extensions.Diagnostics.HealthChecks` package — register checks for critical dependencies (database, downstream services) via `AddHealthChecks()`, and expose them at an endpoint (commonly `/health`) that Kubernetes probes for liveness/readiness. You can also separate liveness (is the process alive) from readiness (is it ready for traffic) using tags."

```csharp
builder.Services.AddHealthChecks()
    .AddSqlServer(connectionString, tags: new[] { "ready" })
    .AddCheck("self", () => HealthCheckResult.Healthy(), tags: new[] { "live" });

app.MapHealthChecks("/health/ready", new HealthCheckOptions { Predicate = c => c.Tags.Contains("ready") });
app.MapHealthChecks("/health/live", new HealthCheckOptions { Predicate = c => c.Tags.Contains("live") });
```

---

### Q5. How do you implement distributed logging?

**Answer:**
"Use a structured logging library like Serilog, configured to enrich every log entry with a correlation ID and ship logs to a centralized sink (Elasticsearch, Seq, Application Insights) instead of just writing to local files/console. Structured logging (logging objects/properties, not just formatted strings) is what makes centralized log querying actually useful — you can filter/search by specific fields (OrderId, CorrelationId) instead of grepping through text."

```csharp
Log.Logger = new LoggerConfiguration()
    .Enrich.WithProperty("Service", "OrderService")
    .WriteTo.Elasticsearch(new ElasticsearchSinkOptions(new Uri(elasticUrl)))
    .CreateLogger();

_logger.LogInformation("Order {OrderId} created for customer {CustomerId}", order.Id, order.CustomerId);
```

---

### Q6. How do you implement Retry and Circuit Breaker in .NET? (Polly)

**Answer:**
"Polly is the standard .NET resilience library — define policies (retry, circuit breaker, timeout, bulkhead) declaratively and apply them to any operation, either directly or wired into `IHttpClientFactory` so every call through that client automatically gets the policy applied without repeating the logic at every call site."

```csharp
// Retry with exponential backoff + circuit breaker, combined
var retryPolicy = Policy
    .Handle<HttpRequestException>()
    .WaitAndRetryAsync(3, attempt => TimeSpan.FromSeconds(Math.Pow(2, attempt)));

var circuitBreakerPolicy = Policy
    .Handle<HttpRequestException>()
    .CircuitBreakerAsync(5, TimeSpan.FromSeconds(30));

builder.Services.AddHttpClient<InventoryClient>()
    .AddPolicyHandler(retryPolicy.WrapAsync(circuitBreakerPolicy));
```

**Version note:** This sample uses the Polly v7 `AddPolicyHandler` integration. For new applications using Polly v8, prefer `Microsoft.Extensions.Http.Resilience` and `AddResilienceHandler`.

**Where to use:** apply bounded retries and timeouts to outbound calls only when the operation is safe to retry. Add a circuit breaker for dependencies known to have extended outages; do not blindly retry non-idempotent commands.

---

### Q7. How do you implement Event-Driven Architecture in .NET using Kafka?

**Answer:**
A .NET service publishes an integration event to a Kafka topic when an important business operation occurs. Other services consume that topic independently and react to the event. For example, an Order service can publish `OrderCreated`; Inventory and Notification services can consume it without the Order service calling each one directly.

**Example using a Kafka producer (Confluent.Kafka):**

```csharp
using Confluent.Kafka;

var config = new ProducerConfig { BootstrapServers = "localhost:9092" };
using var producer = new ProducerBuilder<string, string>(config).Build();

await producer.ProduceAsync(
    "orders",
    new Message<string, string>
    {
        Key = order.Id.ToString(),
        Value = JsonSerializer.Serialize(new OrderCreated(order.Id, order.CustomerId))
    });
```

A consumer group can process events from the topic and scale across multiple instances. Production implementations should also plan for idempotent consumers, retries and dead-letter handling, schema evolution, observability, and reliable event publication (for example, the transactional outbox pattern when database changes and event publication must stay consistent).

### Q8. Why use Event-Driven Architecture instead of direct API-to-API communication?

**Answer:**
Use events when a service needs to announce that something happened and multiple consumers may react independently. The producer does not need to know every consumer, and consumers can process work asynchronously. This reduces runtime coupling and can improve resilience when a downstream consumer is temporarily unavailable.

Direct synchronous APIs are still appropriate when the caller needs an immediate response or must validate a command before continuing. Event-driven communication introduces its own trade-offs: eventual consistency, duplicate delivery, ordering considerations, observability across asynchronous flows, and more complex failure handling. Choose based on the interaction's consistency and response requirements rather than treating events as a universal replacement for APIs.

---

### Q9. How do you optimize Kafka? Explain partitions, offsets, and consumer groups.

**Answer:**

- **Partitions:** A topic is divided into partitions so messages can be stored and processed in parallel. Choose a partition key that keeps related events ordered within the same partition, such as `OrderId`. Kafka guarantees ordering within a partition, not across the entire topic.
- **Consumer groups:** Consumers in the same group share the work. A partition is assigned to at most one consumer in a group at a time. Adding consumers can increase parallelism only up to the number of partitions assigned to that group.
- **Offsets:** An offset identifies a consumer's position in a partition. Commit offsets only after the corresponding work has been processed successfully when using at-least-once processing; otherwise a failure can cause data loss or duplicate processing.
- **Batching and compression:** Tune producer batching and compression to improve throughput, while measuring the effect on latency and resource use.
- **Reliability:** Make consumers idempotent because messages may be delivered again. Handle retries and poison messages deliberately, monitor consumer lag, and plan for rebalances and schema evolution.

**Interview trade-off:** More partitions can increase parallelism, but they also add operational overhead and affect ordering and rebalancing. Select partition count and keys based on expected throughput, ordering requirements, and growth—not simply by maximizing the number of partitions.
