# ASP.NET Core — Coding Practice — Interview Q&A

---

### Q1. Write a custom middleware component that logs request duration.

**Answer:**
```csharp
public class RequestTimingMiddleware
{
    private readonly RequestDelegate _next;
    private readonly ILogger<RequestTimingMiddleware> _logger;

    public RequestTimingMiddleware(RequestDelegate next, ILogger<RequestTimingMiddleware> logger)
    {
        _next = next;
        _logger = logger;
    }

    public async Task InvokeAsync(HttpContext context)
    {
        var stopwatch = Stopwatch.StartNew();
        try
        {
            await _next(context);
        }
        finally
        {
            stopwatch.Stop();
            _logger.LogInformation(
                "{Method} {Path} responded {StatusCode} in {ElapsedMs}ms",
                context.Request.Method,
                context.Request.Path,
                context.Response.StatusCode,
                stopwatch.ElapsedMilliseconds);
        }
    }
}

// Program.cs
app.UseMiddleware<RequestTimingMiddleware>();
```

---

### Q2. Write a custom Action Filter that validates an API key header before the action runs.

**Answer:**
```csharp
public class RequireApiKeyAttribute : ActionFilterAttribute
{
    public override void OnActionExecuting(ActionExecutingContext context)
    {
        if (!context.HttpContext.Request.Headers.TryGetValue("X-Api-Key", out var providedKey))
        {
            context.Result = new UnauthorizedObjectResult(new { error = "Missing API key" });
            return;
        }

        var configuredKey = context.HttpContext.RequestServices
            .GetRequiredService<IConfiguration>()["ApiKey"];

        if (providedKey != configuredKey)
        {
            context.Result = new UnauthorizedObjectResult(new { error = "Invalid API key" });
        }
    }
}

[RequireApiKey]
[HttpGet("reports")]
public IActionResult GetReports() => Ok();
```

**Production note:** This is a small MVC-filter exercise, not a complete API-key authentication design. For production, prefer an authentication handler or another centralized authentication mechanism, store keys securely, compare secrets safely, support rotation, and avoid exposing key values in logs.

---

### Q3. Write a custom `IAuthorizationHandler` + requirement for a "resource owner only" check.

**Answer:**
```csharp
public class ResourceOwnerRequirement : IAuthorizationRequirement { }

public class ResourceOwnerHandler : AuthorizationHandler<ResourceOwnerRequirement, Order>
{
    protected override Task HandleRequirementAsync(
        AuthorizationHandlerContext context, ResourceOwnerRequirement requirement, Order resource)
    {
        var userId = context.User.FindFirst(ClaimTypes.NameIdentifier)?.Value;
        if (userId != null && resource.CustomerId == userId)
            context.Succeed(requirement);

        return Task.CompletedTask;
    }
}

// Registration
builder.Services.AddScoped<IAuthorizationHandler, ResourceOwnerHandler>();

// Usage in an endpoint
[HttpGet("orders/{id}")]
public async Task<IActionResult> GetOrder(int id, [FromServices] IAuthorizationService authService)
{
    var order = await _db.Orders.FindAsync(id);
    if (order is null) return NotFound();

    var result = await authService.AuthorizeAsync(User, order, new ResourceOwnerRequirement());
    return result.Succeeded ? Ok(order) : Forbid();
}
```

---

### Q4. Write a minimal API endpoint with route parameters, model binding, and validation.

**Answer:**
```csharp
public record CreateOrderRequest(
    [Required] string CustomerName,
    [Range(1, int.MaxValue)] int Quantity);

app.MapPost("/customers/{customerId}/orders", async (
    int customerId,
    CreateOrderRequest request,
    AppDbContext db) =>
{
    var validationContext = new ValidationContext(request);
    var errors = new List<ValidationResult>();
    if (!Validator.TryValidateObject(request, validationContext, errors, true))
    {
        var validationErrors = errors
            .SelectMany(error => error.MemberNames.DefaultIfEmpty(string.Empty)
                .Select(member => new
                {
                    Member = member,
                    Message = error.ErrorMessage ?? "The supplied value is invalid."
                }))
            .GroupBy(error => error.Member)
            .ToDictionary(
                group => group.Key,
                group => group.Select(error => error.Message).ToArray());

        return Results.ValidationProblem(validationErrors);
    }

    var order = new Order { CustomerId = customerId, CustomerName = request.CustomerName, Quantity = request.Quantity };
    db.Orders.Add(order);
    await db.SaveChangesAsync();

    return Results.Created($"/orders/{order.Id}", order);
});
```

---

### Q5. Write a custom model binder for a type the default binder can't handle automatically.

**Answer:**
"A custom `IModelBinder` for something like a comma-separated list of integers passed as a single query string value, which the default binder wouldn't automatically split and convert."

```csharp
public class CommaSeparatedIntsBinder : IModelBinder
{
    public Task BindModelAsync(ModelBindingContext bindingContext)
    {
        var valueResult = bindingContext.ValueProvider.GetValue(bindingContext.ModelName);
        if (valueResult == ValueProviderResult.None)
        {
            bindingContext.Result = ModelBindingResult.Success(new List<int>());
            return Task.CompletedTask;
        }

        bindingContext.ModelState.SetModelValue(bindingContext.ModelName, valueResult);
        var value = valueResult.FirstValue;
        if (string.IsNullOrWhiteSpace(value))
        {
            bindingContext.Result = ModelBindingResult.Success(new List<int>());
            return Task.CompletedTask;
        }

        var ids = new List<int>();
        foreach (var part in value.Split(',', StringSplitOptions.TrimEntries))
        {
            if (int.TryParse(part, out var id))
            {
                ids.Add(id);
            }
            else
            {
                bindingContext.ModelState.TryAddModelError(
                    bindingContext.ModelName,
                    $"'{part}' is not a valid integer.");
            }
        }

        bindingContext.Result = bindingContext.ModelState.IsValid
            ? ModelBindingResult.Success(ids)
            : ModelBindingResult.Failed();
        return Task.CompletedTask;
    }
}

// Usage
[HttpGet("orders")]
public IActionResult GetOrders([ModelBinder(typeof(CommaSeparatedIntsBinder))] List<int> ids) => Ok(ids);
// GET /orders?ids=1,2,3 -> binds to List<int> { 1, 2, 3 }
```

---

### Q6. Write an `IHostedService`/`BackgroundService` that processes items from a queue.

**Answer:**
```csharp
public interface IBackgroundTaskQueue
{
    void Enqueue(Func<CancellationToken, Task> workItem);
    Task<Func<CancellationToken, Task>> DequeueAsync(CancellationToken cancellationToken);
}

public class BackgroundTaskQueue : IBackgroundTaskQueue
{
    private readonly Channel<Func<CancellationToken, Task>> _channel = Channel.CreateUnbounded<Func<CancellationToken, Task>>();
    public void Enqueue(Func<CancellationToken, Task> workItem) => _channel.Writer.TryWrite(workItem);
    public async Task<Func<CancellationToken, Task>> DequeueAsync(CancellationToken cancellationToken) =>
        await _channel.Reader.ReadAsync(cancellationToken);
}

public class QueuedHostedService : BackgroundService
{
    private readonly IBackgroundTaskQueue _queue;
    private readonly ILogger<QueuedHostedService> _logger;
    public QueuedHostedService(IBackgroundTaskQueue queue, ILogger<QueuedHostedService> logger)
    {
        _queue = queue; _logger = logger;
    }

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        while (!stoppingToken.IsCancellationRequested)
        {
            var workItem = await _queue.DequeueAsync(stoppingToken);
            try { await workItem(stoppingToken); }
            catch (Exception ex) { _logger.LogError(ex, "Error executing background work item"); }
        }
    }
}

// Registration
builder.Services.AddSingleton<IBackgroundTaskQueue, BackgroundTaskQueue>();
builder.Services.AddHostedService<QueuedHostedService>();

// Enqueueing work from a controller
app.MapPost("/orders/{id}/notify", (int id, IBackgroundTaskQueue queue) =>
{
    queue.Enqueue(async ct => await SendNotificationAsync(id, ct)); // fire-and-forget, processed in the background
    return Results.Accepted();
});

// Teaching example only: this queue is in-memory and unbounded. A process restart
// loses queued work, and sustained producers can grow memory usage. Use a bounded
// channel with backpressure or a durable broker for production workloads.
```

---

### Q7. Configure a rate limiter policy and apply it to a specific endpoint.

**Answer:**
```csharp
builder.Services.AddRateLimiter(options =>
{
    options.AddSlidingWindowLimiter("search-policy", opt =>
    {
        opt.Window = TimeSpan.FromMinutes(1);
        opt.SegmentsPerWindow = 4;
        opt.PermitLimit = 30;
        opt.QueueLimit = 0; // reject immediately once over the limit, no queueing
    });
    options.OnRejected = async (context, token) =>
    {
        context.HttpContext.Response.StatusCode = StatusCodes.Status429TooManyRequests;
        await context.HttpContext.Response.WriteAsync("Rate limit exceeded. Try again shortly.", token);
    };
});

app.UseRouting(); // Endpoint metadata must be available to endpoint-specific policies.
app.UseRateLimiter();
app.MapGet("/search", SearchHandler).RequireRateLimiting("search-policy");
```

---

### Q8. Configure `IHttpClientFactory` with a named client and a Polly retry policy attached.

**Version note:** The following uses the Polly v7 `AddPolicyHandler` integration (`Microsoft.Extensions.Http.Polly`). For new applications using Polly v8, prefer the `Microsoft.Extensions.Http.Resilience` integration and its `AddResilienceHandler` API.

**Answer:**
```csharp
builder.Services.AddHttpClient("PaymentGateway", client =>
{
    client.BaseAddress = new Uri("https://payments.example.com");
    client.Timeout = TimeSpan.FromSeconds(10);
})
.AddPolicyHandler(GetRetryPolicy())
.AddPolicyHandler(GetCircuitBreakerPolicy());

static IAsyncPolicy<HttpResponseMessage> GetRetryPolicy() =>
    Policy<HttpResponseMessage>
        .Handle<HttpRequestException>()
        .OrResult(r => (int)r.StatusCode >= 500)
        .WaitAndRetryAsync(3, attempt => TimeSpan.FromSeconds(Math.Pow(2, attempt)));

static IAsyncPolicy<HttpResponseMessage> GetCircuitBreakerPolicy() =>
    Policy<HttpResponseMessage>
        .Handle<HttpRequestException>()
        .CircuitBreakerAsync(5, TimeSpan.FromSeconds(30));

// Usage - retry/circuit-breaker apply automatically to every call through this named client
public class PaymentService(IHttpClientFactory factory)
{
    public async Task<HttpResponseMessage> ChargeAsync(PaymentRequest request)
    {
        var client = factory.CreateClient("PaymentGateway");
        return await client.PostAsJsonAsync("/charge", request);
    }
}
```

**Important:** This example attaches retries to a payment `POST`, which is unsafe unless the payment provider supports idempotency and the same idempotency key is sent on every attempt. In production, do not retry non-idempotent operations merely because the response is a 5xx or the connection failed; the provider may have completed the charge before the response was lost. Prefer provider-supported idempotency keys and retry only failures known to be transient and safe to retry.

---

### Q9. Create an Order API controller with dependency injection and asynchronous actions.

**What the interviewer is checking:** REST conventions, controller responsibilities, dependency injection, asynchronous I/O, status codes, and DTO usage.

**Example:**

```csharp
[ApiController]
[Route("api/[controller]")]
public sealed class OrdersController : ControllerBase
{
    private readonly IOrderService _orders;

    public OrdersController(IOrderService orders) => _orders = orders;

    [HttpGet("{id:int}")]
    public async Task<ActionResult<OrderResponse>> GetById(int id, CancellationToken cancellationToken)
    {
        var order = await _orders.GetByIdAsync(id, cancellationToken);
        return order is null ? NotFound() : Ok(order);
    }

    [HttpPost]
    public async Task<ActionResult<OrderResponse>> Create(
        CreateOrderRequest request,
        CancellationToken cancellationToken)
    {
        var created = await _orders.CreateAsync(request, cancellationToken);
        return CreatedAtAction(nameof(GetById), new { id = created.Id }, created);
    }
}
```

Register the service in the composition root (for example, `builder.Services.AddScoped<IOrderService, OrderService>();`). Keep business rules in the application/service layer, validate request DTOs, and pass the request cancellation token to asynchronous dependencies. The example assumes the service and DTO types are defined elsewhere.

---

### Q10. How can you implement a simple custom rate-limiting middleware?

**Answer:**

A custom middleware can count requests per client and return HTTP 429 when the limit is exceeded. The following fixed-window example allows five requests per client in each one-minute window.

**Example (teaching implementation):**

```csharp
using System.Collections.Concurrent;
using Microsoft.AspNetCore.Http;

public sealed class FixedWindowRateLimitMiddleware(RequestDelegate next)
{
    private sealed class ClientWindow
    {
        public object SyncRoot { get; } = new();
        public DateTimeOffset StartedAt { get; set; } = DateTimeOffset.UtcNow;
        public int Count { get; set; }
    }

    private static readonly ConcurrentDictionary<string, ClientWindow> Clients = new();

    public async Task InvokeAsync(HttpContext context)
    {
        var key = context.Connection.RemoteIpAddress?.ToString() ?? "unknown";
        var window = Clients.GetOrAdd(key, _ => new ClientWindow());
        var allowed = false;

        lock (window.SyncRoot)
        {
            var now = DateTimeOffset.UtcNow;
            if (now - window.StartedAt >= TimeSpan.FromMinutes(1))
            {
                window.StartedAt = now;
                window.Count = 0;
            }

            if (window.Count < 5)
            {
                window.Count++;
                allowed = true;
            }
        }

        if (!allowed)
        {
            context.Response.StatusCode = StatusCodes.Status429TooManyRequests;
            await context.Response.WriteAsync("Rate limit exceeded.");
            return;
        }

        await next(context);
    }
}

// Register before endpoints:
// app.UseMiddleware<FixedWindowRateLimitMiddleware>();
```

**Important limitations:** This example is process-local, keeps client entries in memory, and uses the remote IP as its key. It is not suitable as-is for a multi-instance production system; forwarded headers, trusted client identity, entry cleanup, distributed coordination, and concurrency behavior all need deliberate handling. Prefer ASP.NET Core's built-in rate-limiting middleware for normal production use; use a custom implementation only when a specific requirement cannot be met by the built-in policies or an API gateway.
