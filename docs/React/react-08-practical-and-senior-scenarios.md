# React Practical and Senior Interview Scenarios

## Practical coding questions

### Q1. Build a counter with increment, decrement, and reset.

**Expected approach:** Use `useState`, update from the previous value when the next value depends on it, and keep event handlers simple.

### Q2. Build a searchable list.

**Expected approach:** Keep the query in state, derive the filtered list during render, normalize comparisons where appropriate, and use stable item IDs as keys. Do not store derived filtered data in separate state without a clear reason.

### Q3. Build a reusable modal.

**Expected approach:** Define a clear open/close API, support Escape and backdrop behavior intentionally, manage focus, restore focus on close, and expose an accessible dialog name. Consider a portal when the DOM placement requires it.

### Q4. Build a debounced search field.

**Expected approach:** Debounce requests rather than delaying every keystroke's visual update. Cancel or ignore stale requests, show pending and error states, and ensure the latest query wins.

### Q5. Build a paginated table.

**Expected approach:** Keep page and page size explicit, handle loading and empty states, reset or clamp the page when filters change, and use stable row keys. Decide whether pagination is client-side or server-side based on data size.

## Senior-level scenarios

### Q6. A component has become very large. How would you refactor it?

**Answer:** Identify state ownership and responsibilities first. Extract cohesive child components and custom Hooks where they clarify behavior; keep shared state at the closest common owner. Avoid splitting files mechanically without improving boundaries.

### Q7. A page renders too often. What do you do?

**Answer:** Profile before changing code. Trace which state, props, or context updates trigger renders; then narrow state ownership, reduce broad context updates, and apply memoization only where measurements show value.

### Q8. How do you handle global errors?

**Answer:** Use error boundaries for render-tree failures and explicit error handling for event handlers, requests, and asynchronous tasks. Log useful diagnostic context without exposing secrets or sensitive user data.

### Q9. How do you design reusable components?

**Answer:** Define a small, predictable public API; make composition possible; support accessibility; document controlled and uncontrolled behavior; and avoid adding configuration props for hypothetical future use cases.

### Q10. How do you prevent memory leaks?

**Answer:** Clean up subscriptions, event listeners, timers, observers, and external connections. Abort obsolete requests where possible. Verify cleanup under repeated mount/unmount and development Strict Mode behavior.

### Q11. How do you make a React application accessible?

**Answer:** Prefer semantic HTML, provide labels and accessible names, support keyboard use and visible focus, manage focus for dialogs and navigation, and announce important asynchronous changes. Test with keyboard and assistive technology.

### Q12. How would you handle a production UI that shows stale data?

**Answer:** Trace the data source, cache lifetime, invalidation rules, request ordering, and state ownership. Reproduce the sequence, add request identifiers or cancellation if needed, and define explicit refresh behavior after mutations.

### Q13. What would you review before releasing a major React UI change?

**Answer:** Check user flows, error and empty states, keyboard accessibility, responsive behavior, network failures, performance on realistic data, analytics/logging, and rollback strategy. Add tests for the highest-risk user-visible behavior.

## Interview discussion checklist

- Explain why state belongs where it does.
- Distinguish rendering from DOM commits.
- Explain effect setup and cleanup.
- Use keys based on stable identity.
- Profile before optimizing.
- Treat client-side route checks as UX, not security enforcement.
- Test behavior users can observe.
