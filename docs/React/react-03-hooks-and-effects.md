# React Hooks and Effects — Interview Q&A

## Built-in Hooks

### Q1. What are Hooks?

**Answer:** Hooks let function components use React features such as state, context, refs, and effects. They must be called at the top level of a function component or custom Hook, not conditionally or inside loops.

### Q2. What are the Rules of Hooks?

**Answer:** Call Hooks only at the top level and only from React function components or custom Hooks. Consistent call order lets React associate Hook state with the correct call between renders.

### Q3. What does `useState` do?

**Answer:** It declares component state and returns the current render's value plus a setter. Calling the setter schedules a render; it does not mutate the value captured by the current render.

### Q4. What does `useEffect` do?

**Answer:** It synchronizes a component with an external system after rendering, such as a subscription, browser API, or network connection. It is not a general-purpose place for deriving values that can be calculated during render.

### Q5. What is the dependency array in `useEffect`?

**Answer:** It declares the reactive values used by the effect. React re-runs the effect when a dependency changes by identity comparison. Include every reactive value referenced by the effect and follow the Hooks lint guidance.

### Q6. What is effect cleanup?

**Answer:** An effect may return a cleanup function. React calls it before the effect runs again and when the component is removed. Use it to unsubscribe, clear timers, or abort work.

```jsx
useEffect(() => {
  const controller = new AbortController();
  loadData({ signal: controller.signal });
  return () => controller.abort();
}, []);
```

### Q7. `useEffect` vs `useLayoutEffect`?

**Answer:** `useEffect` is generally preferred for synchronization that does not need to block painting. `useLayoutEffect` runs after DOM mutations but before the browser paints, useful for layout measurement or synchronous visual adjustments; overuse can hurt responsiveness.

### Q8. What does `useRef` do?

**Answer:** It stores a mutable value that persists across renders without causing a render when changed. It is useful for DOM references and values such as timer IDs that do not determine the rendered output.

### Q9. What does `useContext` do?

**Answer:** It reads a value from the nearest matching context provider above the component. Context is useful for values shared across a subtree, but changing a provider value can re-render consumers.

### Q10. `useMemo` vs `useCallback`?

**Answer:** `useMemo` caches a calculated value; `useCallback` caches a function identity. Both are performance tools, not correctness requirements. Add them when profiling or stable identity requirements justify the complexity.

### Q11. What is a custom Hook?

**Answer:** A reusable function whose name starts with `use` and which may call other Hooks. It shares stateful logic between components, not a single shared state instance; each caller gets its own Hook state unless it uses a shared external owner.

### Q12. Why can an effect run more than once in development?

**Answer:** Strict Mode may intentionally re-run rendering and effect setup/cleanup in development to expose impure rendering and missing cleanup. Effects should be safe to set up and clean up repeatedly.
