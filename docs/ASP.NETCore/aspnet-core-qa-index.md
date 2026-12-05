# ASP.NET Core — Senior-Level Interview Questions

A focused question-and-answer series for mid-level and senior .NET developers. It emphasizes request-pipeline behavior, dependency lifetime traps, production concerns, trade-offs, and hands-on exercises rather than isolated definition questions.

## Study map

1. [Middleware and request pipeline](aspnet-core-01-middleware-pipeline-qa.md) — middleware execution, routing, ordering, custom middleware, exception handling, and short-circuiting.
2. [Dependency Injection and configuration](aspnet-core-02-dependency-injection-configuration-qa.md) — service lifetimes, captive dependencies, scopes, options, and configuration precedence.
3. [Authentication and authorization](aspnet-core-03-authentication-authorization-qa.md) — JWT, cookies, claims, policies, authorization handlers, and OpenID Connect.
4. [Web API and MVC](aspnet-core-04-web-api-mvc-qa.md) — Minimal APIs, controllers, binding, validation, filters, Problem Details, versioning, and content negotiation.
5. [Performance and caching](aspnet-core-05-performance-caching-qa.md) — distributed caching, output caching, HttpClientFactory, resilience, rate limiting, and diagnostics.
6. [Hosting, background services, and real-time](aspnet-core-06-hosting-background-realtime-qa.md) — hosting model, hosted services, background work, and real-time communication.
7. [Testing, observability, and scenarios](aspnet-core-07-testing-observability-scenarios-qa.md) — automated tests, logging, tracing, and production troubleshooting.
8. [Coding practice](aspnet-core-08-coding-practice-qa.md) — practical exercises and implementation tasks.

## How to prepare

For each question, give a concise explanation first, then discuss an implementation, a real production failure mode, and the trade-offs. Use the linked deep-dive guides in the root README when you need a broader walkthrough.

## Topic ownership and overlap

This Q&A series is the interview-oriented entry point for ASP.NET Core request handling and application-host concerns. Use the focused deep dives for full walkthroughs (middleware, DI, authentication, caching, logging, and hosting). The [REST API guide](rest-api-interview-questions-guide.md) owns HTTP/REST resource design, methods, status semantics, idempotency, and API versioning; this series owns ASP.NET Core implementation details such as controllers, Minimal APIs, model binding, filters, and framework integration. Keep one full answer in the owning guide and cross-link from the other collection.

## Related deep dives

- [Middleware complete guide](../ASP.NETCore/middleware-complete-guide.md)
- [Dependency Injection complete guide](../ASP.NETCore/dependency-injection-complete-guide.md)
- [Authentication and authorization](../ASP.NETCore/authentication-authorization-guide.md)
- [REST API interview questions](../ASP.NETCore/rest-api-interview-questions-guide.md)
- [Caching](../ASP.NETCore/caching-guide.md)
- [Logging](../ASP.NETCore/logging-complete-guide.md)
- [EF Core](../ASP.NETCore/ef-core-interview-questions-guide.md)
