# React Practical and Senior Interview Scenarios

This article focuses on questions where interviewers expect more than a definition. Explain your approach, identify edge cases, write a working solution, and discuss trade-offs.

## Practical coding questions

### Q1. Build a counter with increment, decrement, and reset.

**What the interviewer is checking:** State management, event handlers, functional updates, and component structure.

**Solution**

```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <section>
      <h2>Count: {count}</h2>

      <button onClick={() => setCount(value => value + 1)}>
        Increment
      </button>

      <button onClick={() => setCount(value => value - 1)}>
        Decrement
      </button>

      <button onClick={() => setCount(0)}>
        Reset
      </button>
    </section>
  );
}
```

**Explanation**

The count is component state because it changes in response to user actions and determines the UI. Functional updates are used for increment and decrement because each new value depends on the previous value.

**Possible follow-ups**
- How would you prevent the count from going below zero?
- How would you move the state to a parent?
- How would you test all three actions?

### Q2. Build a searchable employee list.

**What the interviewer is checking:** Controlled inputs, derived data, array operations, and stable keys.

**Solution**

```jsx
import { useState } from "react";

const initialEmployees = [
  { id: 1, name: "Asha", department: "Engineering" },
  { id: 2, name: "Ravi", department: "Finance" },
  { id: 3, name: "Meera", department: "Engineering" }
];

function EmployeeSearch() {
  const [query, setQuery] = useState("");

  const filteredEmployees = initialEmployees.filter(employee =>
    employee.name.toLowerCase().includes(query.trim().toLowerCase())
  );

  return (
    <section>
      <label>
        Search employees
        <input
          value={query}
          onChange={event => setQuery(event.target.value)}
          placeholder="Enter a name"
        />
      </label>

      {filteredEmployees.length === 0 ? (
        <p>No matching employees.</p>
      ) : (
        <ul>
          {filteredEmployees.map(employee => (
            <li key={employee.id}>
              {employee.name} — {employee.department}
            </li>
          ))}
        </ul>
      )}
    </section>
  );
}
```

**Explanation**

The search text is state because it changes as the user types. The filtered array is derived from the source list and query during rendering. It does not need separate state, which avoids keeping two values synchronized.

For a large dataset, consider server-side search or measure whether memoizing the filter is useful.

**Possible follow-ups**
- How would you debounce an API search?
- How would you filter by department as well?
- Why should the list use an employee ID as its key?

### Q3. How would you build a reusable modal component?

**What the interviewer is checking:** Component composition, controlled visibility, accessibility, focus management, and event handling.

**Design**

The parent should usually control whether the modal is open. The modal should expose a small API such as `open`, `onClose`, and `children`.

**Basic example**

```jsx
function Modal({ open, onClose, title, children }) {
  if (!open) return null;

  return (
    <div className="modal-backdrop" onMouseDown={onClose}>
      <section
        role="dialog"
        aria-modal="true"
        aria-labelledby="modal-title"
        className="modal"
        onMouseDown={event => event.stopPropagation()}
      >
        <h2 id="modal-title">{title}</h2>
        {children}
        <button onClick={onClose}>Close</button>
      </section>
    </div>
  );
}
```

**Important production considerations**

This is a teaching example, not a complete accessible dialog implementation. A production modal should:
- Move focus into the dialog when it opens.
- Keep keyboard focus inside while modal.
- Close on Escape when appropriate.
- Restore focus to the element that opened it.
- Provide an accessible name and clear close action.
- Consider rendering through a portal to avoid stacking and overflow problems.

**Possible follow-up:** Why might you use a portal? A portal lets the modal render elsewhere in the DOM while remaining part of the same React tree, which can help with stacking contexts and clipping.

### Q4. How would you implement a debounced search field?

**What the interviewer is checking:** Effects, timers, cleanup, request volume, and stale response handling.

**Solution**

```jsx
import { useEffect, useState } from "react";

function EmployeeSearch() {
  const [query, setQuery] = useState("");
  const [results, setResults] = useState([]);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState("");

  useEffect(() => {
    if (!query.trim()) {
      setResults([]);
      setLoading(false);
      return;
    }

    const controller = new AbortController();

    const timerId = setTimeout(async () => {
      try {
        setLoading(true);
        setError("");

        const response = await fetch(
          `/api/employees?search=${encodeURIComponent(query)}`,
          { signal: controller.signal }
        );

        if (!response.ok) throw new Error("Search failed");

        setResults(await response.json());
      } catch (error) {
        if (error.name !== "AbortError") setError(error.message);
      } finally {
        if (!controller.signal.aborted) setLoading(false);
      }
    }, 300);

    return () => {
      clearTimeout(timerId);
      controller.abort();
    };
  }, [query]);

  return (
    <section>
      <label>
        Search
        <input value={query} onChange={event => setQuery(event.target.value)} />
      </label>
      {loading && <p>Searching...</p>}
      {error && <p role="alert">{error}</p>}
      <ul>
        {results.map(employee => (
          <li key={employee.id}>{employee.name}</li>
        ))}
      </ul>
    </section>
  );
}
```

**Explanation**

The timer waits until typing pauses before sending a request. Cleanup clears the old timer and aborts an obsolete request when the query changes. This reduces unnecessary requests and prevents old results from replacing newer results.

A production version may also distinguish initial loading from background refresh and handle server-side paging.

### Q5. How would you build a paginated employee table?

**What the interviewer is checking:** State modeling, derived data, edge cases, and client-side versus server-side pagination.

**Client-side example**

```jsx
function EmployeeTable({ employees, pageSize = 5 }) {
  const [page, setPage] = useState(1);
  const totalPages = Math.max(1, Math.ceil(employees.length / pageSize));
  const safePage = Math.min(page, totalPages);

  const startIndex = (safePage - 1) * pageSize;
  const visibleEmployees = employees.slice(
    startIndex,
    startIndex + pageSize
  );

  return (
    <section>
      <table>
        <thead>
          <tr><th>Name</th><th>Department</th></tr>
        </thead>
        <tbody>
          {visibleEmployees.map(employee => (
            <tr key={employee.id}>
              <td>{employee.name}</td>
              <td>{employee.department}</td>
            </tr>
          ))}
        </tbody>
      </table>

      <button
        disabled={safePage <= 1}
        onClick={() => setPage(value => Math.max(1, value - 1))}
      >
        Previous
      </button>

      <span> Page {safePage} of {totalPages} </span>

      <button
        disabled={safePage >= totalPages}
        onClick={() => setPage(value => Math.min(totalPages, value + 1))}
      >
        Next
      </button>
    </section>
  );
}
```

**Explanation**

This example paginates an array already loaded in the browser. It clamps the displayed page if the list becomes shorter. For large datasets, use server-side pagination so the API returns only the requested page and total/count metadata.

**Possible follow-ups**
- What happens if the user deletes the last item on the last page?
- How should filters affect the current page?
- When would cursor-based pagination be preferable?

## Senior-level scenarios

### Q6. A component has become very large. How would you refactor it?

**Answer:** First identify its responsibilities, state ownership, side effects, and dependencies. Then extract cohesive pieces into child components and custom Hooks where the boundaries improve clarity.

**Detailed approach**

1. Identify which state is local and which is shared.
2. Separate data-loading and synchronization logic from presentation where it improves reuse.
3. Extract repeated UI into components with small, explicit props.
4. Keep state close to the components that need it.
5. Avoid splitting code only to reduce line count.
6. Add or update tests around the behavior being moved.

**Example scenario:** An employee page handles filters, API calls, table rendering, selection, and an edit dialog. The table, filter bar, and dialog can become separate components; request synchronization can become a custom Hook if it is reused or meaningfully isolates behavior.

### Q7. A page renders too often. How would you investigate?

**Answer:** Profile first. Identify the state, props, or context update causing the render, then optimize the specific bottleneck.

**Detailed approach**

- Use React Developer Tools Profiler to inspect component render and commit work.
- Check whether state is held too high in the component tree.
- Look for broad context providers that update frequently.
- Check whether object and function props are recreated unnecessarily.
- Measure expensive calculations and large collections.
- Apply memoization only when it addresses a measured cost or a stable-identity requirement.

**Important distinction:** A component function running again does not necessarily mean the browser DOM changed.

### Q8. How do you handle errors across a React application?

**Answer:** Use error boundaries for render-tree failures and explicit error handling for event handlers, network requests, and asynchronous work.

**Detailed explanation**

A useful error strategy has multiple layers:
- A route or page boundary can show a fallback when a screen fails to render.
- API functions can convert HTTP and network failures into consistent errors.
- Event handlers can catch expected operation failures and show user feedback.
- Logging can capture diagnostics for investigation without exposing tokens, secrets, or sensitive user data.
- Recovery actions should be clear, such as retrying a request or returning to a safe page.

Do not assume a single error boundary catches every error source.

### Q9. How do you design reusable React components?

**Answer:** Give the component a small, predictable API, support composition, follow accessibility semantics, and avoid adding configuration for hypothetical future needs.

**Detailed explanation**

A reusable component should solve a real repeated problem without knowing too much about the business domain. For example, a generic dialog can accept a title, content, and close callback rather than containing employee-specific save logic.

Prefer native HTML elements when they already provide the required behavior. A custom dropdown or button creates additional keyboard and accessibility responsibilities.

### Q10. How do you prevent memory leaks and stale work?

**Answer:** Clean up subscriptions, event listeners, timers, observers, and external connections. Abort obsolete requests where possible and ensure old asynchronous results cannot overwrite current state.

**Detailed explanation**

A common issue is a component subscribing to an event but never unsubscribing. Another is a search request that completes after the user has entered a different query. Effects should return cleanup functions for resources they create, and request logic should handle cancellation or relevance.

Development Strict Mode can help reveal missing cleanup by repeating effect setup and cleanup.

### Q11. How do you make a React application accessible?

**Answer:** Use semantic HTML, provide labels and accessible names, support keyboard navigation and visible focus, manage focus for dialogs, and communicate important asynchronous changes.

**Detailed explanation**

Accessibility should be part of component design rather than an afterthought. Use a real button for an action and a link for navigation. Associate labels with inputs. Ensure users can operate menus and dialogs with a keyboard. Announce errors and status changes when they are important to the user's task.

Automated tools are helpful, but keyboard testing and assistive-technology checks are still needed.

### Q12. A production page sometimes shows stale data. How would you debug it?

**Answer:** Trace the data source, cache lifetime, invalidation rules, request ordering, and state ownership. Reproduce the sequence and determine which response or cache entry is being displayed.

**Detailed approach**

1. Record the URL, user action, request parameters, and response timestamps.
2. Check whether an older request completes after a newer request.
3. Inspect whether cached data is invalidated after a mutation.
4. Check whether multiple components keep separate copies of the same server data.
5. Add cancellation, request identity checks, or explicit refresh behavior where appropriate.
6. Add a regression test for the sequence that caused the stale result.

### Q13. What would you review before releasing a major React UI change?

**Answer:** Review the critical user journeys, error and empty states, accessibility, responsive behavior, performance, API failure behavior, monitoring, and rollback plan.

**Release checklist**

- The main user journeys work with realistic data.
- Loading, empty, validation, and server-error states are clear.
- Keyboard navigation and accessible names are verified.
- Large lists and slow networks have been considered.
- Authentication and authorization behavior is correct.
- Critical flows have automated tests.
- Logging and monitoring avoid sensitive data.
- Deployment and rollback steps are understood.

## Interview discussion checklist

- Explain state ownership and one-way data flow.
- Distinguish component rendering from DOM commits.
- Explain effect dependencies and cleanup.
- Use stable keys for dynamic lists.
- Profile before optimizing.
- Treat client-side route checks as UX, not backend security.
- Test observable behavior and important failure states.
- Discuss accessibility and trade-offs, not only the happy path.
