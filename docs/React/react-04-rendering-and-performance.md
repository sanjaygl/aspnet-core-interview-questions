# React Rendering and Performance — Interview Q&A

Performance interviews often test whether a developer understands what a render means, how React preserves component identity, and how to diagnose an actual bottleneck instead of adding memoization everywhere.

### Q1. What causes a React component to render?

**Short answer:** A component can render when its state changes, its parent renders, or a context value it consumes changes. External-store subscriptions and other React features can also schedule updates.

**Detailed explanation**

Rendering means React calls component code to calculate the next UI description. It does not mean the browser DOM is necessarily changed. React may compare the new result with the previous result and find that no host updates are required.

A component should therefore be pure: it should not mutate external values or perform side effects while rendering. React may render components more than once in development or as part of its scheduling behavior.

**Example**

```jsx
function Counter() {
  const [count, setCount] = useState(0);

  console.log("Counter rendered");

  return (
    <button onClick={() => setCount(value => value + 1)}>
      Count: {count}
    </button>
  );
}
```

Clicking the button updates state and schedules a render. The browser only needs to update the text and any other changed DOM properties.

### Q2. Does every parent render cause all child components to update the DOM?

**Short answer:** No. A parent render can cause React to evaluate child components again, but that does not mean every child causes a DOM update.

**Detailed explanation**

React reconciles the new element tree with the previous tree. If the output for a child is equivalent, React may not need to change the DOM. A child wrapped with `React.memo` can also skip rendering when its props compare equal, although its own state or consumed context can still cause it to render.

This distinction is important: component function execution, React reconciliation, and DOM commits are related but different activities.

### Q3. What is `React.memo`, and when should it be used?

**Short answer:** `React.memo` memoizes a component and can skip rendering it when its props have not changed according to a shallow comparison.

**Detailed explanation**

Memoization can help when a component is expensive to render and frequently receives the same props. It is less useful if the parent creates new object or function props on every render, because their references will differ.

Memoization is not a guarantee that the component never renders. Its own state and context updates still matter, and React treats memoization as an optimization rather than a semantic promise.

**Example**

```jsx
const EmployeeRow = React.memo(function EmployeeRow({ employee, onSelect }) {
  console.log("Rendering", employee.name);

  return (
    <button onClick={() => onSelect(employee.id)}>
      {employee.name}
    </button>
  );
});
```

If the parent renders but passes the same employee object and callback reference, React may skip rendering this row.

**Common mistake:** Wrapping every component in `React.memo` without measuring whether rendering is actually expensive.

### Q4. How can you reduce unnecessary rendering?

**Short answer:** Keep state close to the components that need it, avoid broad context updates, derive values instead of duplicating them in state, and profile before applying memoization.

**Detailed explanation**

Start by identifying which state update triggers the render and which components are expensive. Then choose the smallest appropriate change:
- Move state down if unrelated parts of the page do not need it.
- Split a component when it separates independent state and rendering responsibilities.
- Avoid recreating expensive values unnecessarily when their inputs have not changed.
- Use memoization when stable identity or measured rendering cost justifies it.
- Keep context providers focused so unrelated consumers do not receive every update.

**Example**

Instead of storing both the original employees and a filtered copy in state, derive the filtered list:

```jsx
function EmployeeList({ employees, searchText }) {
  const visibleEmployees = employees.filter(employee =>
    employee.name.toLowerCase().includes(searchText.toLowerCase())
  );

  return (
    <ul>
      {visibleEmployees.map(employee => (
        <li key={employee.id}>{employee.name}</li>
      ))}
    </ul>
  );
}
```

This avoids synchronization bugs between two copies of related data. If filtering becomes expensive, measure it and consider `useMemo`.

### Q5. What is code splitting, and how does `React.lazy` help?

**Short answer:** Code splitting divides application JavaScript into smaller chunks. `React.lazy` can load a component's module when that component is first rendered.

**Detailed explanation**

Without code splitting, a large application may send code for screens the user does not immediately need. Splitting at route or feature boundaries can reduce the initial JavaScript payload. The trade-off is additional network requests and loading states when the user opens a deferred feature.

**Example**

```jsx
import { lazy, Suspense } from "react";

const ReportsPage = lazy(() => import("./ReportsPage"));

function App() {
  return (
    <Suspense fallback={<p>Loading reports...</p>}>
      <ReportsPage />
    </Suspense>
  );
}
```

The fallback appears while the lazy component's module is loading.

### Q6. What is Suspense?

**Short answer:** Suspense lets a component tree display fallback UI while a supported child is not ready.

**Detailed explanation**

A Suspense boundary defines where a loading fallback should appear. A common example is a lazy-loaded component. Suspense can also be used by supported framework or data-loading integrations, but simply starting an ordinary fetch inside an effect does not automatically make that request suspend.

Place boundaries around meaningful portions of the interface. A single boundary around the entire application may replace too much content during loading; many tiny boundaries can make the UI inconsistent.

### Q7. What is an error boundary, and what errors does it catch?

**Short answer:** An error boundary is a component boundary that catches errors thrown while rendering its descendant tree and displays fallback UI.

**Detailed explanation**

Error boundaries help prevent a rendering failure in one part of an application from blanking the entire interface. Traditional error boundaries are implemented with class component lifecycle methods or provided by an application framework.

They do not catch every kind of error. Errors in event handlers, arbitrary asynchronous callbacks, and server-side rendering need their own error-handling paths.

**Conceptual example**

```jsx
class ErrorBoundary extends React.Component {
  state = { hasError: false };

  static getDerivedStateFromError() {
    return { hasError: true };
  }

  componentDidCatch(error, info) {
    logError(error, info);
  }

  render() {
    if (this.state.hasError) {
      return <p>Something went wrong. Please try again.</p>;
    }

    return this.props.children;
  }
}
```

A production implementation should include a recovery strategy and avoid exposing sensitive diagnostic information to users.

### Q8. Why are stable keys important for both correctness and performance?

**Short answer:** Stable keys help React preserve the identity of list items when items are inserted, removed, or reordered.

**Detailed explanation**

Without stable identity, React may reuse a component instance for a different logical item. This can cause local state, input values, or focus to appear on the wrong row. Stable keys also reduce unnecessary remounting when a collection changes.

**Example**

```jsx
{orders.map(order => (
  <OrderRow key={order.orderNumber} order={order} />
))}
```

Use a unique, stable identifier from the data. Avoid generating a random key during rendering because it changes on every render and forces remounts.

### Q9. How would you investigate a slow React page?

**Short answer:** Reproduce the issue, profile the render and commit work, identify the actual bottleneck, make one targeted change, and measure again.

**Detailed explanation**

A slow page is not always caused by React rendering. It can be caused by network latency, large JavaScript bundles, expensive calculations, excessive DOM nodes, images, layout thrashing, or slow third-party scripts.

A practical investigation:
1. Reproduce the problem with realistic data and hardware.
2. Use React Developer Tools Profiler to identify expensive component renders.
3. Use browser performance tools to inspect scripting, layout, paint, and network activity.
4. Check large lists, repeated calculations, and broad state/context updates.
5. Apply a targeted optimization and compare before/after measurements.

**Common mistake:** Adding `useMemo`, `useCallback`, or `React.memo` without knowing which operation is slow.

### Q10. What is list virtualization?

**Short answer:** Virtualization renders only the visible portion of a large list instead of mounting every item in the DOM.

**Detailed explanation**

If a page contains thousands of rows, rendering all rows can consume memory and make layout and scrolling expensive. A virtualized list renders the visible rows plus a small buffer and reuses or replaces rows as the user scrolls.

Virtualization introduces complexity around row heights, scroll position, keyboard navigation, focus, and accessibility. It is most useful when profiling shows that a large collection is a real bottleneck.

### Q11. What is batching in React?

**Short answer:** Batching groups multiple state updates so React can process them together and avoid unnecessary intermediate renders.

**Detailed explanation**

React batches updates in common event scenarios and, in modern React versions, supports automatic batching across more asynchronous contexts when using the modern root API. Batching does not mean state setters immediately mutate the current render's values. Use functional updates when several updates depend on previous state.

**Example**

```jsx
function updateDashboard() {
  setLoading(false);
  setHasLoaded(true);
  setError(null);
}
```

React can batch these updates so the UI reflects the combined state rather than rendering after each setter individually.

## Quick revision

- A render is not the same as a DOM update.
- State, parent renders, and context changes are common render triggers.
- Memoization can skip work but is not a correctness guarantee.
- Suspense handles supported loading states; error boundaries handle descendant render errors.
- Profile real bottlenecks before optimizing.
- Virtualization is useful for very large collections, with accessibility trade-offs.
