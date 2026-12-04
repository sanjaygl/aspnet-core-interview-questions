# React Hooks and Effects — Interview Q&A

Hooks let function components use React features such as state, context, refs, and effects. This article focuses on how the most commonly discussed Hooks work and when to use them.

## Built-in Hooks

### Q1. What are React Hooks, and why were they introduced?

**Short answer:** Hooks are functions that let function components use React features such as state and effects. They also make it possible to reuse stateful logic through custom Hooks.

**Detailed explanation**

Before Hooks, state and many lifecycle capabilities were primarily associated with class components. Hooks allow function components to manage state and synchronize with external systems without converting the component to a class.

Hooks also make it easier to extract related behavior into a reusable custom Hook. For example, subscription setup, cleanup, and state updates can live together rather than being spread across lifecycle methods.

**Example**

```jsx
import { useState } from "react";

function LikeButton() {
  const [liked, setLiked] = useState(false);

  return (
    <button onClick={() => setLiked(value => !value)}>
      {liked ? "Liked" : "Like"}
    </button>
  );
}
```

**Common follow-up:** Do Hooks share state between components? A custom Hook shares logic, not one shared state instance. Each component calling it gets its own Hook state unless the Hook uses a shared external store or common state owner.

### Q2. What are the Rules of Hooks?

**Short answer:** Call Hooks at the top level of a React function component or custom Hook. Do not call them conditionally, inside loops, or from ordinary nested functions.

**Detailed explanation**

React relies on Hooks being called in the same order on every render. If a Hook is called only when a condition is true, the order of Hook calls can change and React can associate state with the wrong call.

If behavior is conditional, call the Hook unconditionally and put the condition inside the Hook's callback or the component logic.

**Incorrect example**

```jsx
function Profile({ enabled }) {
  if (enabled) {
    const [name, setName] = useState("");
  }
  return null;
}
```

**Correct approach**

```jsx
function Profile({ enabled }) {
  const [name, setName] = useState("");

  if (!enabled) return null;

  return <p>{name}</p>;
}
```

Use the React Hooks lint rules to catch many invalid patterns.

### Q3. How does `useState` work?

**Short answer:** `useState` declares a state value and returns that value plus a setter function. Calling the setter schedules a future render with the next state.

**Detailed explanation**

The state variable belongs to a particular render. Calling the setter does not change the value already captured by the current function execution. React can batch updates and process them before rendering again.

When the next state depends on the previous state, use the functional form. The initializer function form can avoid recalculating an expensive initial value on every render.

**Example**

```jsx
function EmployeeFilter() {
  const [filter, setFilter] = useState("active");
  const [page, setPage] = useState(1);

  function changeFilter(nextFilter) {
    setFilter(nextFilter);
    setPage(1);
  }

  return (
    <>
      <select value={filter} onChange={event => changeFilter(event.target.value)}>
        <option value="active">Active</option>
        <option value="inactive">Inactive</option>
      </select>
      <p>Page: {page}</p>
    </>
  );
}
```

Changing the filter resets pagination because the selected page may not be valid for the new result set.

### Q4. What is `useEffect`, and when should it be used?

**Short answer:** `useEffect` synchronizes a component with an external system after rendering, such as a subscription, browser API, timer, or network connection.

**Detailed explanation**

Effects are for synchronization with something outside React. They are not needed for every calculation or for copying props into state. If a value can be derived from props or state during render, calculate it directly.

An effect runs after React commits the render. It may return a cleanup function. The effect's dependencies describe the reactive values it uses.

**Example**

```jsx
function WindowSize() {
  const [width, setWidth] = useState(null);

  useEffect(() => {
    function handleResize() {
      setWidth(window.innerWidth);
    }

    handleResize();
    window.addEventListener("resize", handleResize);
    return () => window.removeEventListener("resize", handleResize);
  }, []);

  return <p>{width === null ? "Loading..." : "Width: " + width + "px"}</p>;
}
```

This example reads browser APIs only inside the effect, so the initial render can also be used in a server-rendered application.

### Q5. What is the dependency array in `useEffect`?

**Short answer:** The dependency array tells React which reactive values used by an effect determine when it must run again.

**Detailed explanation**

React compares dependencies between renders. If a dependency changes, React runs the previous cleanup (if present) and then runs the effect with the new values. Include every reactive value referenced by the effect, and use the Hooks lint rule to detect missing dependencies.

- No dependency array: the effect runs after every committed render.
- Empty array: the effect runs after the initial mount, with development Strict Mode behavior considered.
- Dependencies: the effect re-runs when one of those values changes.

**Example**

```jsx
function EmployeeDetails({ employeeId }) {
  useEffect(() => {
    console.log("Load employee", employeeId);
  }, [employeeId]);

  return <p>Employee: {employeeId}</p>;
}
```

**Common mistake:** Omitting a dependency to force an effect to run less often can create stale closures. Fix the data flow or restructure the effect rather than suppressing the dependency.

### Q6. What is cleanup in `useEffect`, and why is it important?

**Short answer:** An effect can return a cleanup function. React runs it before the effect runs again and when the component is removed.

**Detailed explanation**

Cleanup prevents old subscriptions, timers, and requests from continuing after they are no longer needed. It is especially important when dependencies change: the old synchronization must stop before the new one starts.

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

When the employee ID changes or the component unmounts, the old request is aborted. A real implementation should also manage loading and error state.

### Q7. What is the difference between `useEffect` and `useLayoutEffect`?

**Short answer:** `useEffect` is generally preferred for synchronization that does not need to block painting. `useLayoutEffect` runs after DOM mutations but before the browser paints.

**Detailed explanation**

Use `useLayoutEffect` when you must measure layout or make a synchronous visual adjustment before the user sees the frame. For example, a tooltip may need to measure its dimensions and position itself before painting.

Because layout effects can delay painting, use them only when necessary. Network requests and ordinary subscriptions generally do not need a layout effect.

### Q8. What is `useRef`, and how is it different from state?

**Short answer:** `useRef` stores a mutable value that persists across renders. Changing its `current` property does not trigger a render, unlike updating state.

**Detailed explanation**

A ref is useful for a DOM node or a value that must persist but does not determine the rendered output, such as a timer ID or the previous value. If the UI needs to update when a value changes, use state instead.

**Example**

```jsx
import { useRef } from "react";

function SearchInput() {
  const inputRef = useRef(null);

  function focusInput() {
    inputRef.current?.focus();
  }

  return (
    <>
      <input ref={inputRef} />
      <button onClick={focusInput}>Focus search</button>
    </>
  );
}
```

React assigns the input DOM node to `inputRef.current`, allowing the handler to focus it.

### Q9. What is `useContext`, and when should context be used?

**Short answer:** `useContext` reads the value from the nearest matching context provider above the component.

**Detailed explanation**

Context is useful when many components in a subtree need the same value, such as the current theme or authenticated user summary. It avoids passing the same prop through many intermediate components.

Context is not automatically a complete state-management solution. When a provider value changes, components that consume that context may re-render. Keep context values focused and avoid placing frequently changing, unrelated data into one broad provider.

**Example**

```jsx
const ThemeContext = createContext("light");

function Page() {
  return (
    <ThemeContext.Provider value="dark">
      <Toolbar />
    </ThemeContext.Provider>
  );
}

function Toolbar() {
  const theme = useContext(ThemeContext);
  return <header className={theme}>Application toolbar</header>;
}
```

### Q10. What is the difference between `useMemo` and `useCallback`?

**Short answer:** `useMemo` caches a calculated value, while `useCallback` caches a function identity between renders when dependencies have not changed.

**Detailed explanation**

Both are performance optimizations. They can be useful when a calculation is expensive or when stable identity matters to a memoized child or dependency list. They should not be added everywhere by default because they introduce complexity and still have a cost.

**Example**

```jsx
const visibleEmployees = useMemo(
  () => employees.filter(employee => employee.active),
  [employees]
);

const handleSelect = useCallback(
  employeeId => setSelectedId(employeeId),
  []
);
```

The first caches a filtered array; the second caches a callback. If filtering is cheap and the list is small, the memoization may not be worthwhile.

### Q11. What is a custom Hook?

**Short answer:** A custom Hook is a JavaScript function whose name starts with `use` and that can call other Hooks to reuse stateful logic.

**Detailed explanation**

A custom Hook extracts behavior, not UI. It can be called by multiple components, but each call normally has independent Hook state. Shared state requires a shared owner, context, or external store.

**Example**

```jsx
function useOnlineStatus() {
  const [isOnline, setIsOnline] = useState(
    typeof navigator === "undefined" ? true : navigator.onLine
  );

  useEffect(() => {
    const goOnline = () => setIsOnline(true);
    const goOffline = () => setIsOnline(false);

    window.addEventListener("online", goOnline);
    window.addEventListener("offline", goOffline);

    return () => {
      window.removeEventListener("online", goOnline);
      window.removeEventListener("offline", goOffline);
    };
  }, []);

  return isOnline;
}

function ConnectionStatus() {
  const isOnline = useOnlineStatus();
  return <p>{isOnline ? "Connected" : "Offline"}</p>;
}
```

For server-rendered applications, initialize browser-dependent state safely so the server and initial client output match.

### Q12. Why can effects run more than once in development?

**Short answer:** React Strict Mode can intentionally repeat render and effect setup/cleanup in development to reveal impure rendering and missing cleanup.

**Detailed explanation**

This behavior helps identify code that only works when mounted once or that forgets to release external resources. It is not a reason to add flags that suppress the second effect. Instead, make setup and cleanup correct and repeatable.

**Common mistakes**
- Using an effect to calculate derived state that can be computed during render.
- Omitting dependencies and creating stale closures.
- Forgetting cleanup for subscriptions and timers.
- Using refs for values that should cause UI updates.
- Adding memoization without a measured need.

## Quick revision

- Hooks must be called in a consistent order.
- State setters schedule future renders; they do not mutate the current render's snapshot.
- Effects synchronize with external systems.
- Cleanup stops the previous synchronization.
- Refs persist values without triggering renders.
- Context shares values through a component subtree.
- Memoization is an optimization; custom Hooks reuse logic, not automatically shared state.
