# Legacy ASP.NET Backend Interview Questions — Consolidated Index

This page preserves the original backend interview question list while avoiding duplicate explanations. Use the canonical articles below for maintained answers and examples. Only questions that do not have a dedicated article are answered here.

## C# language and runtime

| Original question | Canonical article |
|---|---|
| What is `yield` and how does lazy iteration work? | [Yield and iterator state machines](CSharp/yield-keyword-interview.md) |
| What is the CLR, and how does .NET execute code? | [CLR and .NET runtime](CSharp/clr-complete-guide.md) |
| What changed in the current .NET release? | [What's new in .NET 10](https://learn.microsoft.com/en-us/dotnet/core/whats-new/dotnet-10/overview) |
| What is the difference between value types and reference types? | [Value types vs reference types](CSharp/value-types-vs-reference-types-interview.md) |
| What is garbage collection? | [CLR, GC generations, and memory management](CSharp/clr-complete-guide.md) |
| What are delegates, Func, Action, and Predicate? | [C# delegates and events](CSharp/c-sharp-delegates-complete-guide.md) |
| What is reflection? | [Reflection interview Q&A](CSharp/reflection-interview.md) |
| What are the default access modifiers? | [C# access modifiers](CSharp/c-sharp-access-modifiers-complete-guide.md) |
| What is the difference between const, readonly, and static? | [const vs readonly vs static](CSharp/const-vs-readonly-vs-static-interview.md) |
| Array vs ArrayList vs Dictionary? | [C# collections](CSharp/c-sharp-collections-complete-guide.md) |
| What is an extension method? | [C# extension methods](CSharp/c-sharp-extension-methods-guide.md) |
| What is the difference between `==` and `Equals()`? | [Equality operators and Equals](CSharp/operator-vs-equals-interview.md) |
| How do you diagnose and prevent deadlocks? | [Deadlocks interview Q&A](CSharp/deadlocks-interview.md) |
| What is the difference between IEnumerable and IQueryable? | [LINQ and EF Core senior-level questions](LINQ/linq-ef-core-qa-index.md) |
| What are the differences between an interface and an abstract class? | [Interface vs abstract class](CSharp/c-sharp-interface-vs-abstract-class-guide.md) |
| What are async and await, and how do they differ from multithreading? | [Async and await interview Q&A](ASP.NETCore/async-await-interview.md) |

## ASP.NET Core

| Original question | Canonical article |
|---|---|
| What is middleware, and how do you create custom middleware? | [Middleware and request pipeline](ASP.NETCore/middleware-complete-guide.md) |
| What is dependency injection? When should you use Singleton, Scoped, and Transient? | [Dependency Injection](ASP.NETCore/dependency-injection-complete-guide.md) |
| What do HTTP status code families represent? | [HTTP status codes](ASP.NETCore/http-status-codes-complete-guide.md) |
| How is resilience implemented in ASP.NET Core? | [ASP.NET Core performance, resilience, and caching Q&A](ASP.NETCore/aspnet-core-05-performance-caching-qa.md) |

## Object-oriented programming

| Original question | Canonical article |
|---|---|
| What is encapsulation? | [Encapsulation example](../src/OOP-Csharp-Concepts/Encapsulation.md) |
| What is abstraction? | [Abstraction example](../src/OOP-Csharp-Concepts/Abstraction.md) |
| How do base, parent, and child constructors execute? | [Inheritance and polymorphism examples](../src/OOP-Csharp-Concepts/Polymorphism.md) |

## Questions retained here

### What is resilience in an ASP.NET Core application?

Resilience is an application's ability to continue operating or recover gracefully when dependencies or infrastructure experience transient failures. Common strategies include timeouts, retries with backoff, circuit breakers, concurrency limits, and fallbacks where a safe fallback exists. Apply these policies selectively: retries can amplify load, and operations that are not idempotent need special care.

For outbound HTTP calls, use the .NET HTTP resilience support and configure policies according to the downstream service's failure modes.

### How do you make an ASP.NET Core application scalable?

Scalability is the ability to handle increasing traffic or workload while meeting performance and reliability goals. Common approaches include:

- Keep API instances stateless where possible and scale them horizontally behind a load balancer.
- Use asynchronous I/O for network and database operations; avoid blocking request threads.
- Measure and optimize database queries, indexes, connection usage, and pagination.
- Use distributed caching for data that can safely be cached across instances.
- Move long-running work to background processing and message queues.
- Apply rate limiting, backpressure, and timeouts to protect the service and its dependencies.
- Monitor latency, throughput, error rates, resource usage, and dependency health before scaling.

The right combination depends on the workload. Scaling application instances alone will not solve a database or downstream-service bottleneck.

---

*Archive note: this index is retained for historical questions. New explanations and examples should be added to the canonical topic guides linked above rather than duplicated here.*
