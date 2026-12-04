# React Fundamentals — Interview Q&A

## Core concepts

### Q1. What is React?

**Answer:** React is a JavaScript library for building user interfaces from reusable components. Components describe what the UI should look like for the current data; React coordinates updates when that data changes.

### Q2. What does declarative UI mean?

**Answer:** You describe the desired UI for a given state rather than manually issuing DOM commands. When state changes, React renders the updated description and applies the necessary DOM updates.

### Q3. What is JSX?

**Answer:** JSX is syntax that lets JavaScript code describe UI in an HTML-like form. Tooling transforms it into JavaScript calls that create React elements. JSX is optional, but commonly used.

```jsx
function Greeting({ name }) {
  return <h1>Hello, {name}</h1>;
}
```

### Q4. What is the virtual DOM?

**Answer:** It is a common term for React's in-memory representation of UI elements. React compares render results and commits required changes to the host environment. Avoid assuming every update means a full DOM replacement.

### Q5. What is reconciliation?

**Answer:** Reconciliation is React's process for deciding how the rendered tree should change when a component produces a new result. Element types, positions, and keys help React determine whether to preserve or replace component state.

### Q6. What is the difference between a React element and a component?

**Answer:** A component is a function or class that describes UI. An element is the object-like description produced by JSX or `createElement`, representing what should appear in the UI.

### Q7. Why does React use a component tree?

**Answer:** It breaks a UI into smaller units with clear responsibilities. Parent components compose children and pass data through props, which supports reuse, isolation, and easier testing.

### Q8. What is one-way data flow?

**Answer:** Data typically flows from parent to child through props. A child communicates an event or intent through a callback rather than directly changing the parent's props.

### Q9. What is the difference between client-side rendering and server-side rendering?

**Answer:** Client-side rendering builds the UI in the browser. Server-side rendering generates initial HTML on the server and can improve initial content availability and search indexing, but requires handling server/browser differences and hydration correctly.

### Q10. What is hydration?

**Answer:** Hydration attaches React's event handling and client behavior to HTML that was already rendered on the server. The initial client render must match the server output; mismatches can cause warnings or extra work.

## Quick revision

- React describes UI; it does not require manual DOM updates for normal rendering.
- Reconciliation determines how a new render relates to the previous tree.
- Keys help React track sibling elements across list updates.
- Server rendering and hydration are related but distinct steps.
