# React API Integration and Data Fetching — Interview Q&A

### Q1. Where should API calls live in a React application?

**Answer:** Keep request logic in a reusable data-access function or service and let components or custom Hooks coordinate UI state. This separates transport concerns from presentation and makes behavior easier to test.

### Q2. What states should an API-driven component handle?

**Answer:** At minimum: initial/loading, success (including empty results), and error. Mutations should also communicate pending and completion states and prevent confusing duplicate submissions where needed.

### Q3. How do you fetch data when a component mounts?

**Answer:** Synchronize with the external request from an effect or use the data-loading mechanism provided by the application framework. Ensure cleanup or cancellation is handled when the component no longer needs the result.

### Q4. How do you avoid updating state after a request is no longer relevant?

**Answer:** Abort the request with `AbortController` when supported, or guard the result so stale work cannot overwrite newer state. This matters when users quickly change search terms or navigate between records.

### Q5. What is a race condition in data fetching?

**Answer:** Multiple requests can complete in a different order from the order they were started. A slower response for an old query must not overwrite the result for the latest query.

### Q6. How do you handle HTTP errors?

**Answer:** Check the response status because `fetch` does not reject for ordinary HTTP error status codes. Convert non-success responses into a consistent error shape and render a useful recovery message.

```js
async function getUsers(signal) {
  const response = await fetch("/api/users", { signal });
  if (!response.ok) {
    throw new Error(`Request failed: ${response.status}`);
  }
  return response.json();
}
```

### Q7. How do you submit a form to an API safely?

**Answer:** Validate input, show pending state, handle server validation errors, and prevent accidental duplicate submissions. Do not treat client validation as a substitute for server-side validation.

### Q8. What is optimistic UI?

**Answer:** The UI updates immediately as if a mutation succeeded, then reconciles with the server response. If the request fails, the UI must roll back or clearly communicate and recover from the failure.

### Q9. Where should authentication tokens be stored?

**Answer:** Choose storage based on the threat model and authentication architecture. Avoid casually storing sensitive tokens in JavaScript-accessible storage; secure, HttpOnly cookies can reduce token theft through script access but require appropriate CSRF protections and cookie settings.

### Q10. Why should API state not always be duplicated in component state?

**Answer:** Duplicating server data creates synchronization and invalidation problems. Keep a clear source of truth and define when data is refreshed, cached, or invalidated.
