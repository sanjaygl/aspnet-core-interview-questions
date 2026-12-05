# Short-Circuiting in the ASP.NET Core Middleware Pipeline

> **Canonical guide:** The complete middleware and request pipeline discussion is maintained in [Middleware in ASP.NET Core – Complete Guide](middleware-complete-guide.md).

Short-circuiting means a middleware component completes the response without invoking the next request delegate. Downstream middleware and endpoint execution are skipped.

## When is it useful?

Common examples include rejecting an invalid API key, enforcing maintenance mode, applying a request limit, or serving a response directly from middleware.

## Example

```csharp
app.Use(async (context, next) =>
{
    var apiKey = context.Request.Headers["X-API-Key"].FirstOrDefault();

    if (apiKey is null || !apiKeyValidator.IsValid(apiKey))
    {
        context.Response.StatusCode = StatusCodes.Status401Unauthorized;
        await context.Response.WriteAsync("Invalid API key.");
        return; // Do not invoke the next middleware.
    }

    await next(context);
});
```

For an unconditional terminal component, app.Run(...) does not accept or invoke a next delegate. app.Map(...) branches the pipeline based on a path; it is not simply a synonym for early termination.

## Interview points

- Not calling next is the mechanism that prevents downstream execution.
- Middleware already entered earlier in the pipeline can still run its post-next code when downstream execution returns normally.
- Prefer built-in authentication, authorization, and rate-limiting middleware for those concerns rather than implementing security controls from scratch.

See the canonical [middleware guide](middleware-complete-guide.md) for pipeline order, built-in components, custom middleware, and request/response flow.
