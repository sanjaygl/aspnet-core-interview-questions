# React Components, JSX, Props and State — Interview Q&A

This article explains how React components receive data, manage changing values, handle events, and render collections and forms.

## Components and data

### Q1. What is a function component?

**Short answer:** A function component is a JavaScript function that accepts props and returns a React node describing part of the UI.

**Detailed explanation**

Modern React applications generally use function components with Hooks. A component should be written as a pure description of UI: for the same props, state, and context, it should return the same output. Side effects such as subscriptions and network synchronization belong in the appropriate effect or application data-loading mechanism, not in the render body.

Component names should start with an uppercase letter so JSX can distinguish components from HTML tags.

**Example**

```jsx
function EmployeeBadge({ employee }) {
  return (
    <span className="employee-badge">
      {employee.name} — {employee.role}
    </span>
  );
}
```

### Q2. What are props in React?

**Short answer:** Props are read-only inputs passed from a parent component to a child component.

**Detailed explanation**

Props let a parent configure a child without the child needing to know where the data came from. Props can contain strings, numbers, objects, arrays, functions, or React nodes. A child should not modify the props it receives. If a value must change, the component that owns that value should update it and pass the new value down.

**Example**

```jsx
function EmployeeCard({ name, department, onView }) {
  return (
    <article>
      <h3>{name}</h3>
      <p>{department}</p>
      <button onClick={onView}>View profile</button>
    </article>
  );
}

function EmployeePage() {
  const openProfile = () => console.log("Open employee profile");

  return (
    <EmployeeCard
      name="Asha"
      department="Engineering"
      onView={openProfile}
    />
  );
}
```

The parent supplies both data and a callback. The child uses them but does not own the parent's data.

**Common mistake:** Do not copy every prop into local state automatically. Doing so creates two sources of truth that can become inconsistent.

### Q3. What is state in React?

**Short answer:** State is data managed by a component that can change over time. Updating state schedules React to render the component again.

**Detailed explanation**

State is appropriate for values that affect what the user sees or how the component behaves, such as whether a dialog is open, which tab is selected, or the current form input.

A state setter does not change the variable in the currently executing render. Each render sees a snapshot of state. React schedules a future render with the updated value.

**Example**

```jsx
import { useState } from "react";

function ToggleDetails() {
  const [isOpen, setIsOpen] = useState(false);

  return (
    <section>
      <button onClick={() => setIsOpen(open => !open)}>
        {isOpen ? "Hide details" : "Show details"}
      </button>

      {isOpen && <p>Additional employee information.</p>}
    </section>
  );
}
```

The button asks React to update the state. The next render returns the appropriate UI.

### Q4. What is the difference between props and state?

**Short answer:** Props are inputs supplied to a component, while state is data managed by a component or another state owner. Both are read as immutable values during a render.

**Detailed explanation**

A parent can pass an employee name as a prop because the parent owns the employee data. A child might keep its own expanded/collapsed state because that UI detail belongs to the child. State can also be lifted to a parent when several components need to share it.

**Example**

```jsx
function EmployeeProfile({ name }) {
  const [showContact, setShowContact] = useState(false);

  return (
    <section>
      <h2>{name}</h2>
      <button onClick={() => setShowContact(value => !value)}>
        Toggle contact
      </button>
      {showContact && <p>Contact details are visible.</p>}
    </section>
  );
}
```

Here, `name` is a prop; `showContact` is local state.

### Q5. Why should state be updated immutably?

**Short answer:** Create a new object or array when updating state instead of mutating the existing value. This makes changes observable and keeps render behavior predictable.

**Detailed explanation**

React and common optimization patterns use object identity to determine whether values changed. If an array is mutated in place and the same reference is passed back, React may treat it as unchanged. Mutation also makes it difficult to understand which part of the application changed the data.

Use array and object spread, `map`, `filter`, or other non-mutating operations to create the next value.

**Example**

```jsx
const [employees, setEmployees] = useState([
  { id: 1, name: "Asha", active: true },
  { id: 2, name: "Ravi", active: true }
]);

function deactivateEmployee(id) {
  setEmployees(current =>
    current.map(employee =>
      employee.id === id
        ? { ...employee, active: false }
        : employee
    )
  );
}
```

The update creates a new array and a new object for the employee that changed. Unchanged employee objects can retain their references.

**Common mistake:** Avoid `employees.push(newEmployee)` followed by setting the same array reference.

### Q6. What is the difference between direct and functional state updates?

**Short answer:** A direct update supplies the next value. A functional update supplies a function that receives the previous state and calculates the next value.

**Detailed explanation**

Use the functional form when the new state depends on the previous state. React may queue updates, and the state variable captured by the current render is a snapshot. Functional updates are processed using the latest queued state.

**Example**

```jsx
function Counter() {
  const [count, setCount] = useState(0);

  function incrementThreeTimes() {
    setCount(value => value + 1);
    setCount(value => value + 1);
    setCount(value => value + 1);
  }

  return (
    <>
      <p>{count}</p>
      <button onClick={incrementThreeTimes}>Add 3</button>
    </>
  );
}
```

Using `setCount(count + 1)` three times in the same handler would calculate all three updates from the same render snapshot. The functional form correctly applies each update to the previous queued result.

### Q7. Why are keys important when rendering lists?

**Short answer:** Keys give React stable identities for sibling elements so it can match items between renders.

**Detailed explanation**

When a list changes, React needs to know which item was added, removed, or moved. A stable key based on the data's identity helps React preserve the correct component state and avoid unnecessary remounts.

Array indexes are only safe in limited cases where the list is static and items never move or get inserted or removed.

**Example**

```jsx
function EmployeeList({ employees }) {
  return (
    <ul>
      {employees.map(employee => (
        <li key={employee.id}>
          {employee.name}
        </li>
      ))}
    </ul>
  );
}
```

Use a stable database or domain identifier where possible. Keys need to be unique among siblings, not globally across the whole application.

### Q8. What is the difference between controlled and uncontrolled components?

**Short answer:** A controlled form element gets its current value from React state. An uncontrolled element keeps its current value in the DOM and can be read using a ref or form submission.

**Detailed explanation**

Controlled inputs are useful when the UI must respond to each value change, such as live validation, dependent fields, or conditional UI. Uncontrolled inputs can be simpler for forms where the value is only needed on submission.

Do not mix the two approaches for the same input by switching between an undefined value and a defined value during its lifetime.

**Controlled example**

```jsx
function SearchBox() {
  const [query, setQuery] = useState("");

  return (
    <label>
      Search employees
      <input
        value={query}
        onChange={event => setQuery(event.target.value)}
      />
    </label>
  );
}
```

The state is the source of truth for the input value.

**Uncontrolled example**

```jsx
import { useRef } from "react";

function QuickNoteForm() {
  const noteRef = useRef(null);

  function handleSubmit(event) {
    event.preventDefault();
    console.log(noteRef.current.value);
  }

  return (
    <form onSubmit={handleSubmit}>
      <input ref={noteRef} defaultValue="" />
      <button type="submit">Save</button>
    </form>
  );
}
```

The DOM holds the current input value until submission.

### Q9. What is component composition?

**Short answer:** Composition means building larger UI from smaller components by passing components or content through props, often using the special `children` prop.

**Detailed explanation**

Composition keeps components flexible without requiring inheritance. A reusable panel can own its border and spacing while allowing the caller to decide which content appears inside it.

**Example**

```jsx
function Panel({ title, children }) {
  return (
    <section className="panel">
      <h2>{title}</h2>
      <div>{children}</div>
    </section>
  );
}

function EmployeeSummary() {
  return (
    <Panel title="Employee summary">
      <p>Total employees: 125</p>
      <button>View employees</button>
    </Panel>
  );
}
```

The panel owns layout; the caller owns the content.

### Q10. What does lifting state up mean?

**Short answer:** Lifting state up means moving shared state to the closest common parent of the components that need it.

**Detailed explanation**

If two sibling components must show the same selected department, keeping separate state in each can lead to disagreement. The parent can own the selected department and pass the value and update callback to both children.

**Example**

```jsx
function DepartmentPage() {
  const [department, setDepartment] = useState("Engineering");

  return (
    <>
      <DepartmentPicker
        value={department}
        onChange={setDepartment}
      />
      <DepartmentSummary department={department} />
    </>
  );
}

function DepartmentPicker({ value, onChange }) {
  return (
    <select value={value} onChange={event => onChange(event.target.value)}>
      <option>Engineering</option>
      <option>Finance</option>
    </select>
  );
}

function DepartmentSummary({ department }) {
  return <p>Selected department: {department}</p>;
}
```

Both children reflect the same parent-owned value.

### Q11. How does conditional rendering work?

**Short answer:** Conditional rendering returns different React elements depending on a JavaScript condition.

**Detailed explanation**

Use ordinary JavaScript control flow, ternaries, or logical operators to decide what to render. Remember that the `&&` operator returns the left operand when it is falsy. If the left operand is `0`, React can render the number zero.

**Example**

```jsx
function EmployeeCount({ count }) {
  return (
    <section>
      {count > 0
        ? <p>{count} employees found.</p>
        : <p>No employees found.</p>}
    </section>
  );
}
```

A ternary is clear when there are two UI branches. For more complex conditions, calculate a variable before the return or use early returns.

### Q12. What is the difference between `onClick={handler}` and `onClick={handler()}`?

**Short answer:** The first passes a function to React for later execution. The second executes the function immediately during rendering.

**Detailed explanation**

Event props expect a function. Passing the function reference means React can call it when the event happens. Calling the function while rendering may trigger side effects or state updates during render and pass its return value instead of a handler.

**Example**

```jsx
function SaveButton() {
  function saveRecord() {
    console.log("Record saved");
  }

  return <button onClick={saveRecord}>Save</button>;
}
```

If arguments are needed, use an arrow function: `onClick={() => saveRecord(record.id)}`.

## Quick revision

- Props configure a component; state represents changing data owned by a state owner.
- Treat props and state as immutable snapshots.
- Use functional updates when the next state depends on the previous state.
- Use stable keys for dynamic lists.
- Controlled inputs keep their value in React state; uncontrolled inputs keep it in the DOM.
- Lift shared state to the closest common owner and use composition to make components reusable.
