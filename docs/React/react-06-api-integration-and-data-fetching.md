# React API Integration and Data Fetching — Interview Q&A

Most business applications display data from APIs. A good React implementation must handle more than the successful response: loading, empty results, errors, cancellation, stale responses, and mutations all affect the user experience.

### Q1. Where should API calls live in a React application?

**Short answer:** Keep request logic in reusable data-access functions or services. Let components or custom Hooks coordinate the request lifecycle and render the resulting UI state.

**Detailed explanation**

Putting raw request code in every component creates duplication and inconsistent error handling. A small API function can own the endpoint, headers, response parsing, and error conversion. A component can then focus on what the user sees.

For larger applications, a dedicated data-loading layer or framework may manage caching, deduplication, invalidation, and revalidation. The important point is to define a clear owner for server data rather than copying it into multiple unrelated states.

**Example**

```js
export async function getEmployees({ signal } = {}) {
  const response = await fetch("/api/employees", { signal });

  if (!response.ok) {
    throw new Error(`Unable to load employees: ${response.status}`);
  }

  return response.json();
}
```

The function can be reused by different screens and tested independently.

### Q2. What states should an API-driven component handle?

**Short answer:** Handle loading, success, empty results, and error states. For mutations, also communicate pending and completion states.

**Detailed explanation**

A component that only handles the successful response will behave poorly when the network is slow or the server returns an error. The UI should tell users what is happening and provide a recovery action where appropriate.

**Example**

```jsx
function EmployeeResults({ loading, error, employees, onRetry }) {
  if (loading) return <p role="status">Loading employees...</p>;

  if (error) {
    return (
      <div role="alert">
        <p>Could not load employees.</p>
        <button onClick={onRetry}>Try again</button>
      </div>
    );
  }

  if (employees.length === 0) {
    return <p>No employees found.</p>;
  }

  return (
    <ul>
      {employees.map(employee => (
        <li key={employee.id}>{employee.name}</li>
      ))}
    </ul>
  );
}
```

Keep empty results distinct from failures: an empty list can be a successful response.

### Q3. How do you fetch data when a component mounts?

**Short answer:** Synchronize with the request using an effect when appropriate, or use the data-loading mechanism supplied by the framework. Clean up work when the component no longer needs it.

**Detailed explanation**

An effect is appropriate for connecting a component to an external request when the request depends on component inputs. The effect should include its reactive dependencies and clean up obsolete work.

**Example**

```jsx
function EmployeeList() {
  const [employees, setEmployees] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState("");

  useEffect(() => {
    const controller = new AbortController();

    async function loadEmployees() {
      try {
        setLoading(true);
        setError("");

        const response = await fetch("/api/employees", {
          signal: controller.signal
        });

        if (!response.ok) throw new Error("Unable to load employees");

        setEmployees(await response.json());
      } catch (error) {
        if (error.name !== "AbortError") setError(error.message);
      } finally {
        if (!controller.signal.aborted) setLoading(false);
      }
    }

    loadEmployees();
    return () => controller.abort();
  }, []);

  if (loading) return <p>Loading...</p>;
  if (error) return <p role="alert">{error}</p>;

  return (
    <ul>
      {employees.map(employee => (
        <li key={employee.id}>{employee.name}</li>
      ))}
    </ul>
  );
}
```

The cleanup aborts the request if the component is removed. In a larger application, extract the repeated request lifecycle into a custom Hook or use the framework's data APIs.

### Q4. How do you cancel an API request in React?

**Short answer:** Use `AbortController` with APIs that support an abort signal, such as `fetch`, and abort the request during effect cleanup.

**Detailed explanation**

Cancellation is useful when the user navigates away, changes a search term, or selects another record before the previous request finishes. It avoids wasting work and helps prevent obsolete responses from updating the UI.

Cancellation is not always possible for every operation. In those cases, track whether a response is still relevant before applying it.

**Example**

```jsx
useEffect(() => {
  const controller = new AbortController();

  fetch(`/api/employees/${employeeId}`, {
    signal: controller.signal
  })
    .then(response => {
      if (!response.ok) throw new Error("Request failed");
      return response.json();
    })
    .then(setEmployee)
    .catch(error => {
      if (error.name !== "AbortError") setError(error.message);
    });

  return () => controller.abort();
}, [employeeId]);
```

When `employeeId` changes, React runs the previous cleanup before starting the new effect.

### Q5. What is a race condition in API data fetching?

**Short answer:** A race condition occurs when multiple requests are in flight and complete in a different order from the order they were started. An older response can incorrectly overwrite newer data.

**Detailed explanation**

Consider a search box. The user types “ca” and then quickly types “car”. The request for “car” may complete first, followed by the slower “ca” request. Without cancellation or a relevance check, the UI could end by showing results for “ca” even though the input says “car”.

**Example using cancellation**

```jsx
useEffect(() => {
  if (!query.trim()) {
    setResults([]);
    return;
  }

  const controller = new AbortController();

  async function search() {
    try {
      const response = await fetch(
        `/api/search?q=${encodeURIComponent(query)}`,
        { signal: controller.signal }
      );

      if (!response.ok) throw new Error("Search failed");
      setResults(await response.json());
    } catch (error) {
      if (error.name !== "AbortError") setError(error.message);
    }
  }

  search();
  return () => controller.abort();
}, [query]);
```

The previous query's request is aborted when the query changes.

### Q6. Why does `fetch` not throw an error for every unsuccessful HTTP response?

**Short answer:** `fetch` rejects for network-level failures and aborts, but an HTTP response such as 404 or 500 still resolves to a Response object. Check `response.ok` or the status code.

**Detailed explanation**

A successful network exchange can return an unsuccessful HTTP status. If code immediately calls `response.json()`, it may accidentally treat an error response as normal data.

Convert HTTP failures into a consistent error shape in the API layer so components do not need to repeat status handling.

**Example**

```js
async function getUsers(signal) {
  const response = await fetch("/api/users", { signal });

  if (!response.ok) {
    const message = `Request failed with status ${response.status}`;
    throw new Error(message);
  }

  return response.json();
}
```

### Q7. How should a React form submit data to an API?

**Short answer:** Validate the input, submit the request, show a pending state, handle server-side validation errors, and communicate success or failure.

**Detailed explanation**

Client-side validation improves usability but is not a security boundary. The server must validate all submitted data. During submission, disable duplicate actions where appropriate and make the pending state visible. Preserve entered values when the request fails so users do not lose their work.

**Example**

```jsx
function CreateEmployeeForm() {
  const [name, setName] = useState("");
  const [saving, setSaving] = useState(false);
  const [message, setMessage] = useState("");

  async function handleSubmit(event) {
    event.preventDefault();
    setMessage("");

    if (!name.trim()) {
      setMessage("Name is required.");
      return;
    }

    try {
      setSaving(true);

      const response = await fetch("/api/employees", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ name: name.trim() })
      });

      if (!response.ok) throw new Error("Could not save employee");

      setMessage("Employee created successfully.");
      setName("");
    } catch (error) {
      setMessage(error.message);
    } finally {
      setSaving(false);
    }
  }

  return (
    <form onSubmit={handleSubmit}>
      <label>
        Employee name
        <input value={name} onChange={event => setName(event.target.value)} />
      </label>
      <button disabled={saving}>
        {saving ? "Saving..." : "Create employee"}
      </button>
      {message && <p role="status">{message}</p>}
    </form>
  );
}
```

A production form should also map server validation errors to the relevant fields and handle authentication or conflict responses appropriately.

### Q8. What is optimistic UI?

**Short answer:** Optimistic UI updates the interface immediately as if a mutation succeeded, then reconciles the UI with the server response.

**Detailed explanation**

Optimistic updates make an application feel responsive when a request is expected to succeed. However, the UI must have a rollback or recovery path if the server rejects the change. This pattern is most appropriate when the action is reversible and the expected result is predictable.

For important operations such as payments or inventory adjustments, do not imply final success before the server confirms the operation.

**Conceptual example**

A user marks a task complete. The UI immediately shows it as completed while the request is sent. If the API returns an error, the UI restores the previous state and displays an explanation.

### Q9. Where should authentication tokens be stored in a React application?

**Short answer:** Choose token storage based on the authentication architecture and threat model. Avoid casually storing sensitive tokens in JavaScript-accessible storage.

**Detailed explanation**

Tokens in local storage or session storage can be read by JavaScript running on the page, so a cross-site scripting vulnerability can expose them. Secure, HttpOnly cookies reduce direct JavaScript access but require appropriate SameSite, Secure, and CSRF protections.

There is no universal storage answer independent of the backend and deployment model. Prefer established authentication flows and keep authorization enforcement on the server.

### Q10. Why should server data not be duplicated unnecessarily in component state?

**Short answer:** Duplicating server data creates synchronization, stale-data, and invalidation problems.

**Detailed explanation**

If the same employee record is held in a data cache, a page state variable, and a child component state variable, each copy may diverge after an update. Define one clear owner for server data and make refresh or invalidation behavior explicit.

Local component state is still appropriate for UI-only values such as an open menu or an unsaved input draft. Distinguish server-owned data from temporary UI state.

## Quick revision

- Handle loading, success, empty, and error states.
- Check `response.ok` when using `fetch`.
- Cancel or ignore obsolete requests.
- Protect against race conditions when inputs change quickly.
- Validate on both client and server.
- Use optimistic UI only when rollback and failure behavior are well defined.
