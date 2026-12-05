# Extension Methods — Project Interview Scenario

This page preserves the project-specific interview example from the earlier extension-method Q&A. General extension-method concepts, compiler behavior, syntax, limitations, best practices, and advanced examples are maintained in the [C# Extension Methods Complete Guide](c-sharp-extension-methods-guide.md).

## Q1. Where have you implemented extension methods in a real project?

**Answer:**

"In the Party service, there is an `ApiControllerExtensions` class in `WebAPI/Common`. It adds a `ReturnResponse<T>()` method to `ApiController`, a Web API framework type we do not own. This lets controllers create a content-negotiated `HttpResponseMessage` with one call instead of repeating response negotiation and formatting logic in every action."

```csharp
namespace System.Web.Http
{
    public static class ApiControllerExtensions
    {
        public static HttpResponseMessage ReturnResponse<T>(
            this ApiController apiController,
            object responseObject)
        {
            if (responseObject == null)
            {
                var response = new HttpResponseMessage(HttpStatusCode.BadRequest);
                throw new HttpResponseException(response);
            }

            var negotiator = apiController.Configuration.Services.GetContentNegotiator();
            var result = negotiator.Negotiate(
                typeof(T),
                apiController.Request,
                apiController.Configuration.Formatters);

            return new HttpResponseMessage
            {
                Content = new ObjectContent<T>(
                    (T)Convert.ChangeType(responseObject, typeof(T)),
                    result.Formatter,
                    result.MediaType.MediaType)
            };
        }
    }
}
```

A controller action can then call the extension as though it were an instance method:

```csharp
public HttpResponseMessage Get(int id)
{
    var party = _partyService.GetById(id);
    return this.ReturnResponse<PartyDto>(party);
}
```

The same codebase also has `SwaggerExtensions`, `TelemetryExtensions`, and `AuthorizationExtensions` in `WebAPI/Middlewares`. They extend framework types such as `IAppBuilder` and `HttpConfiguration` with one-line setup calls, hiding repetitive configuration at the composition root.

**Where this pattern is useful:** when adding cohesive, reusable setup behavior to a framework or third-party type that the application does not own. Avoid using extensions to hide business rules that belong on a domain or application service.

**Important context:** this example uses the older ASP.NET Web API hosting model and types such as `ApiController` and `HttpResponseMessage`; it should not be presented as an ASP.NET Core controller example.

## Further reading

- [C# Extension Methods — Complete Guide](c-sharp-extension-methods-guide.md) — canonical explanations and general interview questions.
