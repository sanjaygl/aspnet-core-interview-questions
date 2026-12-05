# Dependency Injection Lifetimes in .NET

> **Canonical guide:** The full explanation is maintained in the [complete Dependency Injection guide](dependency-injection-complete-guide.md).

This short reference is retained for quick revision.

## The three built-in lifetimes

| Lifetime | Instance reuse | Typical use |
|---|---|---|
| **Transient** | A new instance each time the service is resolved | Lightweight, stateless helpers |
| **Scoped** | One instance per scope (normally one HTTP request in a web app) | EF Core DbContext, repositories, request-level services |
| **Singleton** | One instance for the application lifetime | Shared, thread-safe services and caches |

```csharp
builder.Services.AddTransient<IPriceCalculator, PriceCalculator>();
builder.Services.AddScoped<IOrderRepository, OrderRepository>();
builder.Services.AddSingleton<IClock, SystemClock>();
```

## Interview points

- A scoped service is scoped to an IServiceScope, not intrinsically to HTTP. ASP.NET Core creates a request scope for each request.
- Singleton instances are shared across concurrent requests. Mutable singleton state must be concurrency-safe.
- Avoid injecting a scoped service into a singleton (a captive dependency). Use IServiceScopeFactory when a long-lived hosted service must perform scoped work.
- EF Core registers DbContext as scoped by default through AddDbContext.
- Transient does not mean “disposed immediately”; container-created disposable services are disposed with their owning scope.

See the [complete guide](dependency-injection-complete-guide.md) for registrations, resolution, disposal, options, scope validation, background services, and production pitfalls.
