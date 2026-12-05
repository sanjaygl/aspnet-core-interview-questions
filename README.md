# .NET & ASP.NET Core Interview Knowledge Base

A practical, blog-style knowledge base for C#, modern .NET, ASP.NET Core, Web API, data access, architecture, and backend engineering interviews. The material is organized by topic and experience level, with explanations, C# examples, production scenarios, and follow-up questions.

Use the learning paths below to move from fundamentals to senior-level design discussions. Focused articles are the canonical references; older overlapping collections are retained as archives or cross-reference pages until their unique material has been fully reviewed.

## Start here

- **New to .NET interviews?** Start with [C# fundamentals](docs/CSharp/c-sharp-interview-questions-complete.md), then [CLR and runtime](docs/CSharp/clr-complete-guide.md).
- **Preparing for a senior role?** Use [50 senior C# questions](docs/c-sharp-50-senior-interview-questions.md) and the [senior .NET interview guide](docs/dotnet-practical-interview-exercises.md).
- **Building APIs?** Follow the [ASP.NET Core senior-level Q&A index](docs/ASP.NETCore/aspnet-core-qa-index.md) and [REST API guide](docs/ASP.NETCore/rest-api-interview-questions-guide.md).
- **Practising coding?** Work through the [C# coding questions](docs/CSharp/c-sharp-coding-questions-complete-guide.md) and [coding problem project](src/CodingProblem/Coding-Problems-Interview-Set.md).

## Learning paths

### 1. C# and .NET fundamentals

| Topic | Study material |
|---|---|
| C# language and core interview questions | [C# Interview Questions](docs/CSharp/c-sharp-interview-questions-complete.md) |
| CLR, JIT, GC, CTS and CLS | [CLR and .NET Runtime](docs/CSharp/clr-complete-guide.md) |
| Value/reference types, boxing and memory | [Boxing, Unboxing, Stack and Heap](docs/CSharp/c-sharp-boxing-unboxing-stack-heap-guide.md) |
| Access modifiers | [Access Modifiers](docs/CSharp/c-sharp-access-modifiers-complete-guide.md) |
| Records and modern C# | [Records](docs/CSharp/c-sharp-records-complete-guide.md) |
| Strings and equality | [string vs StringBuilder](docs/CSharp/string-vs-string-builder-interview.md), [== vs Equals](docs/CSharp/operator-vs-equals-interview.md) |
| Reflection, iterators and extension methods | [Reflection](docs/CSharp/reflection-interview.md), [yield](docs/CSharp/yield-keyword-interview.md), [Extension Methods](docs/CSharp/c-sharp-extension-methods-guide.md), [project interview scenario](docs/CSharp/extension-methods-interview.md) |

### 2. Object-oriented programming, collections and language features

| Topic | Study material |
|---|---|
| OOP concepts | [OOP examples and explanations](src/OOP-Csharp-Concepts/Abstraction.md) |
| Interfaces and abstract classes | [Interface vs Abstract Class](docs/CSharp/c-sharp-interface-vs-abstract-class-guide.md) |
| Collections and generics | [C# Collections Guide](docs/CSharp/c-sharp-collections-complete-guide.md) |
| Delegates and events | [Delegates Guide](docs/CSharp/c-sharp-delegates-complete-guide.md) |
| Indexers, ref/out and constants | [Indexers](docs/CSharp/indexers-interview.md), [ref vs out](docs/CSharp/ref-vs-out-interview.md), [const vs readonly vs static](docs/CSharp/const-vs-readonly-vs-static-interview.md) |

### 3. LINQ and Entity Framework Core

- [LINQ and EF Core senior-level index](docs/LINQ/linq-ef-core-qa-index.md)
- [Deferred execution and LINQ fundamentals](docs/LINQ/linq-01-fundamentals-deferred-execution-qa.md)
- [Advanced LINQ operators](docs/LINQ/linq-02-advanced-operators-qa.md)
- [EF Core core concepts](docs/LINQ/linq-03-ef-core-core-concepts-qa.md)
- [EF Core production performance](docs/LINQ/linq-04-ef-core-performance-production-qa.md)
- [EF Core advanced scenarios](docs/LINQ/linq-05-ef-core-advanced-scenarios-qa.md)
- [EF Core coding practice](docs/LINQ/linq-06-coding-practice-joins-groupby-qa.md)
- [Complete EF Core interview guide](docs/ASP.NETCore/ef-core-interview-questions-guide.md)

### 4. Async programming, threading and performance

- [C# threading guide](docs/CSharp/c-sharp-threading-complete-guide.md)
- [Async and await interview notes](docs/ASP.NETCore/async-await-interview.md)
- [Deadlocks](docs/CSharp/deadlocks-interview.md)
- [ASP.NET Core performance and caching Q&A](docs/ASP.NETCore/aspnet-core-05-performance-caching-qa.md)
- [Caching guide](docs/ASP.NETCore/caching-guide.md)
- [Rate limiting guide](docs/ASP.NETCore/rate-limiting-guide.md)

### 5. ASP.NET Core and Web API

Start with the [ASP.NET Core senior-level Q&A index](docs/ASP.NETCore/aspnet-core-qa-index.md).

| Topic | Study material |
|---|---|
| Middleware and request pipeline | [Middleware Q&A](docs/ASP.NETCore/aspnet-core-01-middleware-pipeline-qa.md), [complete guide](docs/ASP.NETCore/middleware-complete-guide.md) |
| Dependency Injection and options | [DI Q&A](docs/ASP.NETCore/aspnet-core-02-dependency-injection-configuration-qa.md), [complete DI guide](docs/ASP.NETCore/dependency-injection-complete-guide.md), [Options pattern](docs/ASP.NETCore/configuration-options-pattern-guide.md) |
| Authentication and authorization | [Senior Q&A](docs/ASP.NETCore/aspnet-core-03-authentication-authorization-qa.md), [authentication guide](docs/ASP.NETCore/authentication-authorization-guide.md), [JWT and refresh tokens](docs/ASP.NETCore/jwt-authentication-refresh-token-guide.md) |
| Controllers, Minimal APIs and MVC | [Web API and MVC Q&A](docs/ASP.NETCore/aspnet-core-04-web-api-mvc-qa.md), [ASP.NET Core MVC 100-question reference](docs/ASP.NETCore/aspnet-mvc-interview-questions-complete.md), [REST API guide](docs/ASP.NETCore/rest-api-interview-questions-guide.md) |
| Model binding and validation | [Model Binding and Validation](docs/ASP.NETCore/model-binding-validation-guide.md) |
| CORS and HTTP | [CORS](docs/ASP.NETCore/cors-guide.md), [HTTP Status Codes](docs/ASP.NETCore/http-status-codes-complete-guide.md) |
| Hosting and deployment | [Kestrel](docs/ASP.NETCore/kestrel-web-server-guide.md), [Deployment and Hosting](docs/ASP.NETCore/deployment-hosting-guide.md), [Environment Management](docs/ASP.NETCore/environment-management-guide.md) |
| Logging and observability | [Logging guide](docs/ASP.NETCore/logging-complete-guide.md) |
| Request lifecycle and API versioning | [Request Lifecycle](docs/ASP.NETCore/request-lifecycle-guide.md), [API Versioning](docs/ASP.NETCore/api-versioning-guide.md) |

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
- [Complete C# design patterns guide](docs/design-patterns/c-sharp-design-patterns-complete-guide.md)
- [SOLID principles](docs/solid-principles/solid-design-principles-introduction.md)
- [Clean Architecture with ASP.NET Core](docs/clean-architecture/implementing-clean-architecture-aspnet-core.md)
- [Microservices interview series](docs/Microservices/microservices-01-basics-qa.md)
- [Microservices scenario questions](docs/Microservices/microservices-10-scenario-based-qa.md)
- [.NET-specific microservices](docs/Microservices/microservices-11-dotnet-specific-qa.md)

### 8. Testing and coding practice

- [Software testing interview index](docs/Testing/testing-qa-index.md)
- [Testing in .NET](docs/Testing/testing-03-dotnet-unit-integration-qa.md)
- [TDD guide](docs/ASP.NETCore/test-driven-development-guide.md)
- [C# coding questions](docs/CSharp/c-sharp-coding-questions-complete-guide.md)
- [Coding problem set](src/CodingProblem/Coding-Problems-Interview-Set.md)
- [TDD and design-thinking scenarios](src/CodingProblem/TDD-Design-Thinking-Interview-Scenarios.md)

## Additional collections

The repository also contains useful material outside the main .NET backend learning path. These collections remain intentionally separate:

- [Angular interview guide and Q&A index](docs/Angular/angular-qa-index.md), including [production integration and UI scenarios](docs/Angular/angular-09-production-integration-ui-scenarios-qa.md)
- [React interview guide and topic index](docs/React/README.md), including [practical coding and senior scenarios](docs/React/react-08-practical-and-senior-scenarios.md)
- [GitHub Copilot interview guide](docs/copilot-interview-questions-guide.md)
- [Angular sample application](src/AngularApp/README.md)
- [API sample project](src/API/README.md)

## Repository layout

```text
docs/
  ASP.NETCore/       Detailed framework guides
  CSharp/            C# topic guides and interview questions
  LINQ/              LINQ and EF Core Q&A series
  SQL/               SQL interview series and practice schema
  Microservices/     Distributed systems Q&A series
  Testing/           Testing concepts and platform-specific Q&A
  design-patterns/   Pattern catalog and examples
  solid-principles/  SOLID principles
  clean-architecture/
  Angular/           Angular interview Q&A series
  React/             React interview Q&A series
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
