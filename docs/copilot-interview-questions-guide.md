# Generative AI & GitHub Copilot – Advanced Interview Questions (100+)

## 1. What is Generative AI (GenAI)?

Generative AI refers to AI systems that can **create new content** such as text, code, images, or audio using learned patterns from large datasets.

**Example:**
* Writing C# code from a natural language prompt
* Generating unit tests automatically

---

## 2. Is GitHub Copilot a Generative AI tool?

Yes. GitHub Copilot uses generative AI models to suggest code, tests, comments, and explanations. The specific models and capabilities available can change by product surface and plan.

---

## 3. What type of AI model powers Copilot?

Copilot uses one or more supported AI models, depending on the product surface and the model selected or assigned. Avoid assuming a single fixed model powers every Copilot feature.

---

## 4. How is Copilot different from IntelliSense?

| IntelliSense | Copilot |
|-------------|---------|
| Rule-based | GenAI-based |
| Suggests known APIs | Generates new logic |
| Syntax-aware | Context + intent aware |

---

## 5. What is an LLM?

An LLM is a deep learning model trained on massive text/code data to understand and generate human-like responses.

---

## 6. What data is GitHub Copilot trained on?

Do not assume that Copilot is trained only on public code or that every plan uses customer content in the same way. Model training, data retention, and privacy protections depend on the Copilot plan and applicable policy settings.

For individual plans, review the current data-use setting in Copilot settings. GitHub documents separate protections for Business and Enterprise customers. Never put credentials, production secrets, or sensitive personal data into prompts unless the organization's policies explicitly allow that use.

**Interview point:** Distinguish model training data from the context Copilot receives during an individual request. They are different concepts.

See [GitHub Copilot policies and data-use settings](https://docs.github.com/en/copilot/how-tos/manage-your-account/manage-policies).

---

## 7. Does Copilot understand project context?

Copilot can use context made available by the current product surface, such as the current file, selected code, referenced files, repository context, custom instructions, and tools. The exact context sources and limits vary by IDE, feature, model, and session.

Do not assume the entire repository is loaded into every request. For an important task, identify the relevant files, interfaces, tests, and constraints explicitly.

---

## 8. What are the main Copilot chat and agent workflows?

Copilot features and their labels vary by IDE, product surface, plan, and release. Broadly, developers use conversational assistance to ask questions or request explanations, edit workflows to propose targeted code changes, and agent workflows to plan and carry out multi-step tasks across files and tools.

**Interview point:** Describe the capability and the review process rather than memorizing a fixed set of UI mode names. Check the current feature matrix for the IDE being used.

See [Using agent mode in your IDE](https://docs.github.com/en/copilot/how-tos/copilot-in-your-ide/use-copilot-agents/use-agent-mode).

---

## 9. How should you use Copilot to understand an unfamiliar code path?

Give Copilot a focused question and provide the relevant file, method, error, or call path. Ask it to explain the flow, identify assumptions, and point to the code that supports its explanation.

**Example prompt:**

> Trace how an order request moves from the API endpoint to persistence. Identify the relevant files and explain where validation and authorization occur.

Verify the explanation against the source code. Treat generated explanations as suggestions, not as proof that the behavior is correct.

---

## 10. How should you apply and review Copilot's code edits?

Keep edits small enough to review. Ask for a specific change, inspect the diff, check affected call sites, and run the relevant formatter, analyzer, build, and tests. Reject changes that introduce unrelated refactoring or alter public behavior without a clear reason.

**Example prompt:**

> Refactor this method to use asynchronous I/O and accept a CancellationToken. Preserve its current behavior and update the related unit tests.

Do not accept a proposed edit solely because it looks plausible.

---

## 11. What is Copilot agent mode, and when is it useful?

Agent mode is intended for tasks that require multiple steps. Depending on the surface and enabled tools, the agent can inspect files, propose a plan, edit multiple files, run commands, use tools, and iterate based on results.

Use it for bounded tasks with clear acceptance criteria, such as implementing a feature across an API and its tests. Review the plan, inspect every diff, and approve commands or external actions according to the environment's controls.

**Example prompt:**

> Add pagination to the Orders endpoint. First inspect the existing API and repository patterns, then propose a plan. Do not change files until I approve the plan.

See [Using agent mode in your IDE](https://docs.github.com/en/copilot/how-tos/copilot-in-your-ide/use-copilot-agents/use-agent-mode).

---

## 12. Can Copilot write unit tests?

Yes.

**Example:**

```csharp
// Prompt: Generate NUnit tests for this service
```

---

## 13. What is MCP (Model Context Protocol) in GitHub Copilot?

MCP is an open protocol for connecting AI applications to external tools and data sources. With configured MCP servers, supported Copilot surfaces can discover and call tools such as issue trackers, documentation services, databases, or internal APIs.

**Use case:** Connect Copilot to a read-only database-schema tool so it can inspect approved schema metadata while helping generate Entity Framework models.

**Security considerations:** Use trusted servers, least-privilege permissions, read-only access where possible, and managed secrets. Review tool calls carefully, especially when an agent can act autonomously.

See [MCP in GitHub Copilot](https://docs.github.com/en/copilot/concepts/customizations/mcp).

---

## 14. How do you configure MCP servers for GitHub Copilot?

Configuration depends on where Copilot is running. IDEs use the MCP configuration mechanism supported by that client; GitHub.com also supports personal and repository-level MCP server configuration for supported Copilot experiences.

Do not assume that one JSON settings key works across every IDE and Copilot surface. Follow the setup instructions for the target client and verify the supported transport and authentication options.

**Good practice:**
- Keep credentials out of source control.
- Use environment variables or the client's supported secret store.
- Grant only the tools and permissions needed for the task.
- Test the connection with a harmless, read-only operation before enabling write-capable tools.

See the [official MCP setup and configuration guide](https://docs.github.com/en/copilot/concepts/customizations/mcp).

---

## 15. Which AI model should you choose in GitHub Copilot?

The available models and selection options change over time and can differ by plan, IDE, feature, and organization policy. Do not rely on a fixed comparison between GPT-3.5 and GPT-4 or quote fixed response times and token limits as Copilot-wide guarantees.

Choose a model based on the task, supported context window, reasoning options, latency, and usage cost shown in the current Copilot client. Use a faster option for routine completions and a stronger reasoning option for complex analysis when it is available and justified.

See [choosing a model in Copilot](https://docs.github.com/en/copilot/how-tos/copilot-chat/asking-github-copilot-questions-in-your-ide).

---

## 16. What is a context window, and why does it matter?

A context window is the amount of information a model can consider for a request. It can include system instructions, conversation messages, selected or retrieved files, tool definitions, and tool results. Its size varies by model and product surface.

When context is limited, relevant details may be omitted or summarized. Improve results by narrowing the task, pointing to the authoritative files, splitting large changes into stages, and summarizing decisions that must carry forward.

**Interview point:** A context window is not the same as a repository index. A tool may retrieve relevant files without loading the entire repository into the model's context.

See [Managing context for GitHub Copilot](https://docs.github.com/en/copilot/concepts/prompting-and-context/context-management).

---

## 17. Can developers configure temperature and top_p for GitHub Copilot?

Do not assume that model parameters such as `temperature` and `top_p` are exposed as supported user settings in GitHub Copilot. The available controls depend on the model and Copilot surface; many Copilot experiences expose model selection or reasoning options instead.

For more predictable results, state the required format, constraints, target framework, and acceptance criteria in the prompt or repository instructions. Avoid adding undocumented keys to editor settings.

---

## 18. Is there a general max_tokens setting for GitHub Copilot?

There is no single, portable `max_tokens` setting that should be assumed to work across Copilot IDE extensions, GitHub.com, and all supported models. Output limits are governed by the selected model and the product surface.

If you need a shorter response, request a specific length or format. If you need a larger change, split it into reviewable steps and ask the agent to summarize what it changed.

---

## 19. How do you handle Copilot suggestions that use deprecated . NET APIs?

**Scenario:** Copilot suggests `WebClient` instead of `HttpClient` in . NET code.

**Solutions:**
1. **Explicit context in comments:**

```csharp
// Use HttpClient (not WebClient) to fetch data from API
// Follow .NET 6+ best practices
```

2. **Provide modern example:**

```csharp
// Example: Use HttpClient with dependency injection
private readonly HttpClient _httpClient;

public UserService(HttpClient httpClient)
{
    _httpClient = httpClient;
}
```

3. **Use @workspace with modern files:**
Open recent code files using current patterns so Copilot learns from them.

4. **Configure settings to prefer newer models:**

```json
{
  "github.copilot.advanced": {
    "model": "gpt-4-turbo"
  }
}
```

---

## 20. Describe a scenario where Copilot's context window limitation caused issues and how you resolved it

**Scenario:**
Working on a large service class (800 lines) and asking Copilot to refactor a method. Copilot generated code that broke dependencies because it couldn't see private fields defined earlier.

**Resolution:**
1. **Split the request:**
   - First: Extract just the method and its dependencies to a new file
   - Then: Ask for refactoring
   - Finally: Merge back

2. **Use @workspace + specific instructions:**

```
@workspace Consider the ILogger and IConfiguration dependencies 
when refactoring this method
```

3. **Provide explicit context:**

```csharp
// Available dependencies:
// - private readonly ILogger<UserService> _logger;
// - private readonly IConfiguration _config;
// - private readonly IUserRepository _repo;

// Refactor this method:
public async Task<User> GetUserAsync(int id) { ... }
```

---

## 21. Does GitHub Copilot expose its embedding and retrieval implementation?

GitHub documents how developers can provide context and customize Copilot, but you should not present an assumed internal embedding, vector-search, or ranking pipeline as a guaranteed implementation detail unless GitHub documents it for the specific feature.

As a developer, improve relevance by:
- Referencing the files and symbols that define the behavior.
- Providing the relevant error message, API contract, and tests.
- Adding repository-wide or path-specific instructions.
- Using supported codebase search and MCP tools where appropriate.

**Interview point:** Separate documented product behavior from hypotheses about internal model architecture.

---

## 22. How should Copilot be used in a monorepo or multi-repository environment?

Do not assume Copilot automatically understands every project or repository. Context depends on the active workspace, selected files, repository indexing/search capabilities, custom instructions, and enabled tools.

For a cross-service task, identify the owning service, shared contracts, relevant client/server implementations, and tests. If the work spans repositories, provide links or file references and use approved tools to retrieve the required context.

**Example prompt:**

> Trace the order-creation contract from the API service to the inventory service. Identify the request/response types and relevant tests in each repository. Do not infer behavior from filenames alone.

---

## 23. Does GitHub Copilot Enterprise automatically fine-tune a model on private repositories?

Do not claim that a Copilot Business or Enterprise subscription automatically creates a custom fine-tuned model from an organization's private repositories. Enterprise customization is better described through documented features such as repository instructions, knowledge bases or spaces where available, custom agents, skills, prompt files, and MCP integrations.

These features provide context, workflow guidance, or tool access; they are not the same thing as fine-tuning a foundation model.

See the [Copilot customization overview](https://docs.github.com/en/copilot/reference/customization-cheat-sheet).

---

## 24. What is the difference between inline code completion and Copilot chat?

Inline completion offers code suggestions while a developer is editing. Chat is conversational: it can explain code, answer questions, propose changes, and—when the selected workflow supports it—use tools or agent capabilities.

Avoid claiming a fixed internal model, token budget, or caching strategy for either experience. Those details can vary by model, client, and release.

**Practical distinction:** Use inline completion for small local edits; use chat or an agent workflow when the task needs explanation, broader context, or coordinated changes.

---

## 25. How do you troubleshoot poor Copilot suggestions?

1. Check that the prompt describes the expected behavior and constraints.
2. Provide the relevant files, types, tests, and error messages.
3. State the target framework and dependency versions.
4. Add or correct repository instructions when the same guidance applies repeatedly.
5. Break broad requests into smaller tasks with explicit acceptance criteria.
6. Review generated code, run tests, and give Copilot the exact failure output when asking for a correction.

Do not rely on undocumented context logs, hidden ranking controls, or assumed training-data behavior.

---

## 26. How are Copilot suggestions ranked internally?

GitHub does not provide a stable public formula with fixed percentage weights for syntax validity, context match, training frequency, type safety, or recency. Do not quote invented ranking percentages as product facts.

For interview purposes, discuss how you evaluate a suggestion: correctness, fit with the repository's architecture, security, maintainability, performance, tests, and whether the change satisfies the task's acceptance criteria.

---

## 27. How should teams handle PII and secrets when using GitHub Copilot?

Do not assume Copilot detects or filters every email address, phone number, secret, or item of proprietary data using a specific regular-expression mechanism. Avoid sending sensitive data unless the organization's policy and the applicable Copilot plan explicitly permit it.

Review the plan's data-use and retention settings, organization policies, and GitHub's current privacy documentation. Keep credentials in a secret manager, use placeholders in examples, and never commit real tokens or passwords.

GitHub documents that data-use controls differ between individual plans and Business/Enterprise plans. Check the [current Copilot policy and data-use settings](https://docs.github.com/en/copilot/how-tos/manage-your-account/manage-policies).

---

## 28. How do you use Copilot effectively in a polyglot project?

Copilot can assist across languages, but do not assume it maintains a guaranteed, separate context window for each file type or automatically infers every cross-language contract.

For a task spanning C# and TypeScript, provide the API schema, generated client types, relevant backend DTOs, frontend service, and tests. Ask Copilot to compare the contract explicitly and identify mismatches rather than inferring a response shape from comments alone.

**Example:** Ask it to verify that a TypeScript API client matches the C# request/response DTOs, including nullability, enum values, and error responses.

---

## 29. Which customization features help Copilot follow project conventions?

Use documented customization mechanisms instead of relying on undocumented editor settings. Depending on the Copilot surface, these can include:
- Repository-wide and path-specific custom instructions.
- Reusable prompt files.
- Custom agents and agent skills.
- MCP servers for approved external tools and data.

Choose the smallest mechanism that fits the need: instructions for persistent guidance, prompt files for repeatable tasks, agents for specialized workflows, and MCP for external tool access.

See the [Copilot customization cheat sheet](https://docs.github.com/en/copilot/reference/customization-cheat-sheet).

---

## 30. How do you configure Copilot to respect your team's coding standards?

Use repository custom instructions for guidance that should apply consistently. A common repository-wide file is `.github/copilot-instructions.md`; path-specific instructions can live under `.github/instructions/`. Prompt files and custom agents are useful for repeatable tasks and specialized workflows.

`.editorconfig` remains useful for editor and formatter conventions, but do not assume it replaces Copilot instructions or that every Copilot surface interprets it as an instruction source.

**Example repository instruction:**

```markdown
# .github/copilot-instructions.md

- Target .NET 10 and use the repository's existing architectural patterns.
- Pass CancellationToken to asynchronous I/O methods.
- Keep controllers thin and put business rules in application services.
- Add or update NUnit tests for behavior changes.
- Do not introduce new dependencies without explaining the trade-off.
```

See [custom instructions for GitHub Copilot](https://docs.github.com/en/copilot/concepts/prompting-and-context/custom-instructions).

---

## 31. Explain Copilot's behavior with test-driven development (TDD)

**TDD workflow with Copilot:**

**Step 1: Write the test first**

```csharp
[Test]
public async Task CreateUser_WithValidData_ReturnsSuccess()
{
    // Arrange
    var service = new UserService(_mockRepo.Object);
    var dto = new CreateUserDto { Name = "John", Email = "john@example.com" };
    
    // Act
    var result = await service.CreateUserAsync(dto);
    
    // Assert
    Assert.IsTrue(result.IsSuccess);
    Assert.AreEqual("John", result.Value.Name);
}
```

**Step 2: Ask Copilot to generate implementation**

```csharp
// Copilot Chat: @workspace Implement UserService.CreateUserAsync to make this test pass

public async Task<Result<User>> CreateUserAsync(CreateUserDto dto)
{
    // Copilot generates implementation based on test expectations
    var user = new User
    {
        Name = dto.Name,
        Email = dto.Email,
        CreatedDate = DateTime.UtcNow
    };
    
    await _repo.AddAsync(user);
    return Result<User>.Success(user);
}
```

**Advanced TDD technique:**

```csharp
// Write multiple test cases first
[TestCase("", false)]  // Empty name should fail
[TestCase("A", false)] // Too short should fail
[TestCase("ValidName", true)] // Valid should succeed
public async Task CreateUser_ValidatesNameLength(string name, bool expectedSuccess)
{
    // Test implementation
}

// Then ask: Generate CreateUserAsync that satisfies all these test cases
```

---

## 32. How do you use Copilot during a framework or dependency upgrade?

Give Copilot the current and target framework versions, relevant migration notes, project files, affected APIs, and test failures. Ask it to identify breaking changes before proposing edits, then migrate in small groups and run the appropriate tests after each step.

Do not assume Copilot automatically knows the target framework or that `WebApplication.CreateBuilder` replaced `Host.CreateDefaultBuilder`. The generic host remains relevant; `WebApplication.CreateBuilder` is the web-app builder that adds ASP.NET Core web-host defaults.

**Example prompt:**

> Review this project for a .NET 8 to .NET 10 upgrade. First list obsolete APIs and breaking changes with file references. Do not edit files until I approve the migration plan.

---

## 33. How does context caching affect GitHub Copilot sessions?

Some Copilot experiences use prompt/context caching so repeated context does not need to be processed from scratch on every request. The exact behavior, duration, and billing treatment depend on the model and product surface.

Do not claim fixed cache TTLs, shared cross-user response caches, or that editing any file always invalidates a specific cache. GitHub documents that switching models or leaving a session idle can invalidate reusable context in some workflows.

See [Optimizing AI usage with GitHub Copilot](https://docs.github.com/en/copilot/tutorials/optimize-ai-usage).

---

## 34. How should you use Copilot to modernize a large legacy codebase?

Treat modernization as a controlled engineering project, not a single prompt over hundreds of files.

1. Inventory the solution, target frameworks, dependencies, and current tests.
2. Define a migration plan and a small vertical slice.
3. Give the agent the relevant source files, migration guidance, and acceptance criteria.
4. Ask it to make one bounded change at a time.
5. Review the diff, run builds and tests, and inspect security-sensitive changes.
6. Expand to the next slice only after the previous one is verified.
7. Keep a human reviewer responsible for architecture, compatibility, and production rollout.

Agent mode can help with multi-step edits, but generated changes still require normal code review and verification. See [Using agent mode in your IDE](https://docs.github.com/en/copilot/how-tos/copilot-in-your-ide/use-copilot-agents/use-agent-mode).

---

