# React Components, JSX, Props and State — Interview Q&A

## Components and data

### Q1. What is a function component?

**Answer:** A JavaScript function that accepts props and returns a React node. Function components are the standard approach for modern React code.

### Q2. What are props?

**Answer:** Props are read-only inputs passed from a parent to a child. A component should not mutate its props; the parent owns the values it supplies.

### Q3. What is state?

**Answer:** State is data owned by a component that can change over time. Updating state schedules a render so React can display the new value.

### Q4. Props vs state — what is the difference?

**Answer:** Props are supplied by a parent; state is managed by the component itself (or by a state-owning ancestor). Both are snapshots for a particular render and should be treated as immutable.

### Q5. Why should state updates be immutable?

**Answer:** React relies on identity comparisons in many update and optimization paths. Mutating an existing object or array can hide a change and make updates harder to reason about. Create a new value instead.

```jsx
setItems(current => [...current, newItem]);
setUser(current => ({ ...current, name: "Asha" }));
```

### Q6. Why use the functional form of a state setter?

**Answer:** Use `setCount(current => current + 1)` when the next value depends on the previous value. It avoids relying on a potentially stale render snapshot when updates are queued.

### Q7. Why are keys important when rendering lists?

**Answer:** Keys give siblings stable identities so React can match items between renders. Prefer stable data IDs; array indexes can cause incorrect state preservation when items are inserted, removed, or reordered.

### Q8. Controlled vs uncontrolled form inputs?

**Answer:** A controlled input gets its value from React state and reports changes through an event handler. An uncontrolled input stores its current value in the DOM and is commonly read through a ref or form submission.

### Q9. What is component composition?

**Answer:** Composition builds complex UI by combining smaller components, often using children or named props. It is usually preferable to creating deep inheritance hierarchies.

### Q10. What is lifting state up?

**Answer:** Move shared state to the closest common ancestor of the components that need it, then pass values and callbacks down. This creates a single source of truth for that shared state.

### Q11. What is conditional rendering?

**Answer:** Returning different elements based on conditions, commonly with `if`, ternary expressions, or logical operators. Ensure conditions that can produce values such as `0` do not accidentally render unintended text.

### Q12. What is the difference between `onClick={handler}` and `onClick={handler()}`?

**Answer:** The first passes a function for React to call when the event occurs. The second calls the function during rendering and passes its return value, which is usually not intended.
