# React Fundamentals — Interview Q&A

This article covers the mental model behind React: describing UI with components, rendering from data, and reconciling changes when data changes.

## Core concepts

### Q1. What is React, and why is it used?

**Short answer:** React is a JavaScript library for building user interfaces from reusable components. It lets developers describe what the UI should look like for the current data and coordinate updates when that data changes.

**Detailed explanation**

In an imperative approach, application code often finds DOM elements and changes their text, attributes, or structure directly. React encourages a declarative approach: write a component that returns the UI for the current props and state. When those values change, React renders again and commits the necessary changes.

A component can be small, such as a button, or large, such as a page. Components can be composed to build a complete application. React itself focuses on the UI layer; routing, data fetching, and other concerns may be supplied by the surrounding architecture.

**Example**

```jsx
function WelcomeMessage({ userName }) {
  return <h1>Welcome, {userName}</h1>;
}

function App() {
  return (
    <main>
      <WelcomeMessage userName="Sanjay" />
      <WelcomeMessage userName="Asha" />
    </main>
  );
}
```

The same component is reused with different inputs.

**Real-world scenario:** In an employee portal, a reusable employee card can display different employee details based on props supplied by the page.

**Common follow-up:** Is React a framework? React is generally described as a UI library; a complete application commonly combines it with routing, data-loading, and build tooling.

### Q2. What does declarative UI mean?

**Short answer:** Declarative UI means describing the desired interface for a given state instead of manually specifying every DOM operation needed to reach that interface.

**Detailed explanation**

Imagine a screen with a loading indicator. In imperative code, you might manually show the spinner, hide old content, then replace it when the request completes. In React, you model the request status as data and return the appropriate UI for that status. React handles reconciling the new output with the previous output.

This makes UI behavior easier to reason about because the rendered result is a function of the current inputs.

**Example**

```jsx
function SaveStatus({ isSaving, isSaved }) {
  if (isSaving) return <p>Saving changes...</p>;
  if (isSaved) return <p>Changes saved.</p>;
  return <p>There are unsaved changes.</p>;
}
```

The component describes each possible state. It does not manually insert or remove paragraphs from the DOM.

**Common mistake:** Declarative does not mean React automatically manages business logic. The application still owns state transitions, validation, and API behavior.

### Q3. What is JSX? Is JSX required to use React?

**Short answer:** JSX is a syntax extension that lets developers write UI descriptions using HTML-like markup inside JavaScript. JSX is not mandatory; React elements can also be created with JavaScript APIs such as `createElement`.

**Detailed explanation**

JSX is transformed by build tooling into JavaScript calls that create React elements. Expressions can be embedded inside braces. JSX attributes use JavaScript naming conventions such as `className` rather than HTML's `class`.

A component name beginning with an uppercase letter is treated as a component reference. Lowercase names are treated as built-in HTML elements.

**Example**

```jsx
function Product({ name, price, inStock }) {
  return (
    <article className="product">
      <h2>{name}</h2>
      <p>Price: {price}</p>
      {inStock ? <span>Available</span> : <span>Out of stock</span>}
    </article>
  );
}
```

The values inside braces are JavaScript expressions. The ternary expression chooses which status element is rendered.

**Common mistakes**
- Returning adjacent JSX elements without wrapping them in a parent or Fragment.
- Using `class` instead of `className`.
- Writing statements such as `if` directly inside JSX braces; use a conditional expression or calculate a value before the return.

### Q4. What is the virtual DOM?

**Short answer:** “Virtual DOM” is a common term for React's in-memory representation of the UI. React uses render results to determine what needs to be committed to the host environment, such as the browser DOM.

**Detailed explanation**

A component render produces React elements describing the intended UI. React compares the new result with the previous one and determines the necessary updates. This avoids requiring application code to manually calculate every DOM mutation.

The virtual DOM should not be understood as a guarantee that every update is faster than direct DOM code, nor does React replace the entire DOM on every render. Actual performance depends on component structure, update patterns, browser work, and the amount of UI being changed.

**Example**

```jsx
function Counter({ count }) {
  return <p>You clicked {count} times.</p>;
}
```

When `count` changes, the component returns a new element description. React determines that the text content needs updating.

**Common follow-up:** Is the virtual DOM the same as the real DOM? No. The real DOM is the browser's document tree; React elements are descriptions used by React to manage rendering.

### Q5. What is reconciliation in React?

**Short answer:** Reconciliation is the process React uses to compare a new rendered element tree with the previous one and determine which parts should be updated, preserved, or replaced.

**Detailed explanation**

React uses information such as element type, position in the tree, and keys to understand identity. If an element of the same type remains at the same position, React can often preserve its state and update its properties. If the type or identity changes, React may unmount the old component and mount a new one.

Keys are especially important for collections because they tell React which sibling item corresponds to which item after insertion, deletion, or reordering.

**Example**

```jsx
function UserList({ users }) {
  return (
    <ul>
      {users.map(user => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```

A stable ID helps React track a user when the list order changes.

**Common mistake:** Using an array index as a key for a list that can be reordered or have items inserted or removed can associate component state with the wrong item.

### Q6. What is the difference between a React element and a React component?

**Short answer:** A component is a function or class that describes UI. An element is the description produced by JSX or `createElement` that tells React what should appear.

**Detailed explanation**

A component is reusable logic. When React renders a component, it calls the function with props and receives a React node. JSX such as `<Greeting name="Asha" />` creates an element describing that component and its props; it does not directly call the function as an ordinary JavaScript function.

**Example**

```jsx
function Greeting({ name }) {
  return <h1>Hello, {name}</h1>;
}

const greetingElement = <Greeting name="Asha" />;
```

Here, `Greeting` is the component and `greetingElement` is an element describing its use.

### Q7. Why is React based on components?

**Short answer:** Components divide an interface into small, reusable units with clear responsibilities and well-defined inputs.

**Detailed explanation**

A page can be decomposed into a header, navigation, filters, table, and pagination. Each component can own the behavior that belongs to it and receive required data through props. This improves reuse and makes it easier to test and change a specific part of the UI.

Component boundaries should follow cohesive responsibilities rather than simply splitting every few lines into another file.

**Example**

```jsx
function EmployeeRow({ employee }) {
  return (
    <tr>
      <td>{employee.name}</td>
      <td>{employee.department}</td>
    </tr>
  );
}

function EmployeeTable({ employees }) {
  return (
    <table>
      <tbody>
        {employees.map(employee => (
          <EmployeeRow key={employee.id} employee={employee} />
        ))}
      </tbody>
    </table>
  );
}
```

The row handles one employee's presentation; the table handles the collection.

### Q8. What is one-way data flow?

**Short answer:** Data usually flows from parent components to child components through props. A child communicates an event or requested change through a callback rather than directly mutating its parent's data.

**Detailed explanation**

One-way data flow makes ownership explicit. A parent can own a selected employee and pass both the selected value and a callback to a child selector. The child calls the callback when the user chooses another employee; the parent updates its state and passes the new value back down.

**Example**

```jsx
function EmployeeSelector({ selectedId, onSelect }) {
  return (
    <select
      value={selectedId}
      onChange={event => onSelect(event.target.value)}
    >
      <option value="1">Asha</option>
      <option value="2">Ravi</option>
    </select>
  );
}
```

The selector does not own the selected ID in this example. It receives the value and reports changes to its parent.

### Q9. What is the difference between client-side rendering and server-side rendering?

**Short answer:** Client-side rendering creates the UI in the browser. Server-side rendering (SSR) generates HTML on the server and sends it to the browser, where React can hydrate it to make it interactive.

**Detailed explanation**

With client-side rendering, the browser typically downloads JavaScript and builds the UI. This can work well for highly interactive applications, but initial content may depend on JavaScript loading and execution.

With SSR, the server can send meaningful HTML for the initial page. This can improve initial content availability and help crawlers that consume HTML. SSR also introduces complexity: code may execute in an environment without browser globals, and the client must render compatible output during hydration.

Neither approach is universally best. The choice depends on initial-load requirements, SEO, caching, infrastructure, and application interactivity.

### Q10. What is hydration, and what causes hydration mismatches?

**Short answer:** Hydration is the process of attaching React's client-side behavior to HTML that was already rendered on the server. A mismatch occurs when the initial client render does not match the server-rendered markup.

**Detailed explanation**

The server and client should produce the same initial UI for the same input. Mismatches can happen when rendering depends on values that differ between environments, such as the current time, random values, browser-only APIs, or locale-specific formatting.

Avoid reading browser-only globals during server rendering. If a value is only available in the browser, render a consistent initial state and update it after the component mounts when appropriate.

**Example**

```jsx
import { useEffect, useState } from "react";

function BrowserWidth() {
  const [width, setWidth] = useState(null);

  useEffect(() => {
    const updateWidth = () => setWidth(window.innerWidth);
    updateWidth();
    window.addEventListener("resize", updateWidth);

    return () => window.removeEventListener("resize", updateWidth);
  }, []);

  return <p>{width === null ? "Loading width..." : "Width: " + width + "px"}</p>;
}
```

The initial output is stable on both server and client. The browser-specific value is read after mounting.

## Quick revision

- React components describe UI from props and state.
- JSX is convenient syntax, not a requirement.
- Rendering a component does not imply that the entire DOM is replaced.
- Reconciliation compares render results and preserves identity where possible.
- Stable keys help React track collection items.
- SSR creates initial HTML on the server; hydration makes that HTML interactive on the client.
