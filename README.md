# .NET & ASP.NET Core Interview Knowledge Base

A practical, blog-style knowledge base for C#, modern .NET, ASP.NET Core, Web API, data access, architecture, and backend engineering interviews. The material is organized by topic and experience level, with explanations, C# examples, production scenarios, and follow-up questions.

Use the learning paths below to move from fundamentals to senior-level design discussions. Focused articles are the canonical references; older overlapping collections are retained as archives or cross-reference pages until their unique material has been fully reviewed.

## Start here

- **New to .NET interviews?** Start with [C# fundamentals](docs/CSharp/CSharp-Interview-Questions-Complete.md), then [CLR and runtime](docs/CSharp/CLR-Complete-Guide.md).
- **Preparing for a senior role?** Use [100 senior C# questions](docs/CSharp-100-Senior-Interview-Questions.md) and the [senior .NET interview guide](docs/CSharp-DotNetCore-Complete-Interview-Guide.md).
- **Building APIs?** Follow the [ASP.NET Core senior-level Q&A index](docs/ASP.NETCore/aspnetcore-qa-index.md) and [REST API guide](docs/ASP.NETCore/REST-API-Interview-Questions-Guide.md).
- **Practising coding?** Work through the [C# coding questions](docs/CSharp/CSharp-Coding-Questions-Complete-Guide.md) and [coding problem project](src/CodingProblem/Coding-Problems-Interview-Set.md).

## Learning paths

### 1. C# and .NET fundamentals

| Topic | Study material |
|---|---|
| C# language and core interview questions | [C# Interview Questions](docs/CSharp/CSharp-Interview-Questions-Complete.md) |
| CLR, JIT, GC, CTS and CLS | [CLR and .NET Runtime](docs/CSharp/CLR-Complete-Guide.md) |
| Value/reference types, boxing and memory | [Boxing, Unboxing, Stack and Heap](docs/CSharp/CSharp-Boxing-Unboxing-Stack-Heap-Guide.md) |
| Access modifiers | [Access Modifiers](docs/CSharp/CSharp-Access-Modifiers-Complete-Guide.md) |
| Records and modern C# | [Records](docs/CSharp/CSharp-Records-Complete-Guide.md) |
| Strings and equality | [string vs StringBuilder](docs/CSharp/string-vs-StringBuilder—Interview.md), [== vs Equals](docs/CSharp/==Operator-vs-Equals—Interview.md) |
| Reflection, iterators and extension methods | [Reflection](docs/CSharp/Reflection—Interview.md), [yield](docs/CSharp/yield-keyword-interview.md), [Extension Methods](docs/CSharp/CSharp-Extension-Methods-Guide.md) |

### 2. Object-oriented programming, collections and language features

| Topic | Study material |
|---|---|
| OOP concepts | [OOP examples and explanations](src/OOP-Csharp-Concepts/Abstraction.md) |
| Interfaces and abstract classes | [Interface vs Abstract Class](docs/CSharp/CSharp-Interface-vs-AbstractClass-Guide.md) |
| Collections and generics | [C# Collections Guide](docs/CSharp/CSharp-Collections-Complete-Guide.md) |
| Delegates and events | [Delegates Guide](docs/CSharp/CSharp-Delegates-Complete-Guide.md) |
| Indexers, ref/out and constants | [Indexers](docs/CSharp/Indexers—Interview.md), [ref vs out](docs/CSharp/ref-vs-out—Interview.md), [const vs readonly vs static](docs/CSharp/const-vs-readonly-vs-static—Interview.md) |

### 3. LINQ and Entity Framework Core

- [LINQ and EF Core senior-level index](docs/LINQ/linq-efcore-qa-index.md)
- [Deferred execution and LINQ fundamentals](docs/LINQ/linq-01-fundamentals-deferred-execution-qa.md)
- [Advanced LINQ operators](docs/LINQ/linq-02-advanced-operators-qa.md)
- [EF Core core concepts](docs/LINQ/linq-03-efcore-core-concepts-qa.md)
- [EF Core production performance](docs/LINQ/linq-04-efcore-performance-production-qa.md)
- [EF Core advanced scenarios](docs/LINQ/linq-05-efcore-advanced-scenarios-qa.md)
- [EF Core coding practice](docs/LINQ/linq-06-coding-practice-joins-groupby-qa.md)
- [Complete EF Core interview guide](docs/ASP.NETCore/EF-Core-Interview-Questions-Guide.md)

### 4. Async programming, threading and performance

- [C# threading guide](docs/CSharp/CSharp-Threading-Complete-Guide.md)
- [Async and await interview notes](docs/ASP.NETCore/async-await—Interview.md)
- [Deadlocks](docs/CSharp/Deadlocks—Interview.md)
- [ASP.NET Core performance and caching Q&A](docs/ASP.NETCore/aspnetcore-05-performance-caching-qa.md)
- [Caching guide](docs/ASP.NETCore/Caching-Guide.md)
- [Rate limiting guide](docs/ASP.NETCore/Rate-Limiting-Guide.md)

### 5. ASP.NET Core and Web API

Start with the [ASP.NET Core senior-level Q&A index](docs/ASP.NETCore/aspnetcore-qa-index.md).

| Topic | Study material |
|---|---|
| Middleware and request pipeline | [Middleware Q&A](docs/ASP.NETCore/aspnetcore-01-middleware-pipeline-qa.md), [complete guide](docs/ASP.NETCore/Middleware-Complete-Guide.md) |
| Dependency Injection and options | [DI Q&A](docs/ASP.NETCore/aspnetcore-02-dependency-injection-configuration-qa.md), [complete DI guide](docs/ASP.NETCore/DependencyInjection-Complete-Guide.md), [Options pattern](docs/ASP.NETCore/Configuration-Options-Pattern-Guide.md) |
| Authentication and authorization | [Senior Q&A](docs/ASP.NETCore/aspnetcore-03-authentication-authorization-qa.md), [authentication guide](docs/ASP.NETCore/Authentication-Authorization-Guide.md), [JWT and refresh tokens](docs/ASP.NETCore/JWT-Authentication-Refresh-Token-Guide.md) |
| Controllers, Minimal APIs and MVC | [Web API and MVC Q&A](docs/ASP.NETCore/aspnetcore-04-web-api-mvc-qa.md), [REST API guide](docs/ASP.NETCore/REST-API-Interview-Questions-Guide.md) |
| Model binding and validation | [Model Binding and Validation](docs/ASP.NETCore/Model-Binding-Validation-Guide.md) |
| CORS and HTTP | [CORS](docs/ASP.NETCore/CORS-Guide.md), [HTTP Status Codes](docs/ASP.NETCore/HTTP-Status-Codes-Complete-Guide.md) |
| Hosting and deployment | [Kestrel](docs/ASP.NETCore/Kestrel-Web-Server-Guide.md), [Deployment and Hosting](docs/ASP.NETCore/Deployment-Hosting-Guide.md), [Environment Management](docs/ASP.NETCore/Environment-Management-Guide.md) |
| Logging and observability | [Logging guide](docs/ASP.NETCore/Logging-Complete-Guide.md) |
| Request lifecycle and API versioning | [Request Lifecycle](docs/ASP.NETCore/Request-Lifecycle-Guide.md), [API Versioning](docs/ASP.NETCore/API-Versioning-Guide.md) |

### 6. SQL and database concepts

- [SQL interview index](docs/SQL/sql-qa-index.md)
- [SQL fundamentals and keys](docs/SQL/sql-01-fundamentals-keys-qa.md)
- [Joins and database design](docs/SQL/sql-02-joins-database-design-qa.md)
- [Aggregates, CTEs and window functions](docs/SQL/sql-03-aggregates-subqueries-window-functions-qa.md)
- [SQL coding practice](docs/SQL/sql-04-coding-practice-qa.md)
- [Indexes, optimization and transactions](docs/SQL/sql-05-indexes-optimization-transactions-qa.md)
- [Database objects and scenarios](docs/SQL/sql-06-db-objects-scenarios-qa.md)
- [SQL practice schema](docs/SQL/practice-schema.sql)

### 7. Design, architecture and distributed systems

- [Design patterns index](docs/design-patterns/index.md)
- [Complete C# design patterns guide](docs/design-patterns/CSharp-Design-Patterns-Complete-Guide.md)
- [SOLID principles](docs/solid-principles/SOLID-Design-Principles-Introduction.md)
- [Clean Architecture with ASP.NET Core](docs/clean-architecture/Implementing-Clean-Architecture-ASPNET-Core.md)
- [Microservices interview series](docs/Microservices/microservices-01-basics-qa.md)
- [Microservices scenario questions](docs/Microservices/microservices-10-scenario-based-qa.md)
- [.NET-specific microservices](docs/Microservices/microservices-11-dotnet-specific-qa.md)

### 8. Testing and coding practice

- [Software testing interview index](docs/Testing/testing-qa-index.md)
- [Testing in .NET](docs/Testing/testing-03-dotnet-unit-integration-qa.md)
- [TDD guide](docs/ASP.NETCore/Test-Driven-Development-Guide.md)
- [C# coding questions](docs/CSharp/CSharp-Coding-Questions-Complete-Guide.md)
- [Coding problem set](src/CodingProblem/Coding-Problems-Interview-Set.md)
- [TDD and design-thinking scenarios](src/CodingProblem/TDD-Design-Thinking-Interview-Scenarios.md)

## Additional collections

The repository also contains useful material outside the main .NET backend learning path. These collections remain intentionally separate:

- [Angular interview guide](docs/Angular-Interview-Questions-Guide.md) and [Angular Q&A index](docs/Angular/angular-qa-index.md)
- [GitHub Copilot interview guide](docs/Copilot-Interview-Questions-Guide.md)
- [Angular sample application](src/AngularApp/README.md)
- [API sample project](src/API/README.md)

## Repository layout

```text
docs/
  ASP.NETCore/       Detailed framework guides
  AspNetCore/        Senior-level question-and-answer series
  CSharp/            C# topic guides and interview questions
  LINQ/              LINQ and EF Core Q&A series
  SQL/               SQL interview series and practice schema
  Microservices/     Distributed systems Q&A series
  Testing/           Testing concepts and platform-specific Q&A
  design-patterns/   Pattern catalog and examples
  solid-principles/  SOLID principles
  clean-architecture/
  Angular/
src/
  API/               ASP.NET Core API sample
  CodingProblem/     C# coding practice
  OOP-Csharp-Concepts/
  ThreadingPractice/
  BackgroundWorkerService/
  AngularApp/
```

## How to use this knowledge base

1. Read the topic overview to understand the concept and its place in .NET.
2. Practise the questions in order, starting with fundamentals and progressing to advanced trade-offs.
3. Run the C# examples and modify them to test your understanding.
4. Explain the concept aloud, then answer the follow-up questions without referring to the article.
5. For senior interviews, focus on production behavior, performance, failure modes, security, observability, and trade-offs.

## Content conventions

- Articles should introduce the topic, explain the key concepts, and then present interview questions with clear answers.
- Group questions by concept or difficulty instead of creating tiny files for individual questions.
- Prefer compilable, focused C# examples and realistic ASP.NET Core scenarios.
- Link to an existing canonical explanation instead of copying the same answer into several documents.
- Clearly call out version-specific behavior where framework or language versions matter.
- Preserve useful legacy material until its unique content has been reviewed and moved into a canonical article.

## Contributing

When adding a question, place it in the closest existing topic article, check for an existing equivalent question, and add cross-links where a concept is explained elsewhere. Keep examples relevant to modern .NET and verify version-sensitive claims before updating them.
