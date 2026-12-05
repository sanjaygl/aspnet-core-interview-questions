# React Testing — Interview Q&A

React testing should give confidence that users can complete important tasks. Prefer tests that exercise observable behavior instead of tests that depend on component implementation details.

### Q1. What should a React component test verify?

**Short answer:** It should verify what users can observe and do: rendered content, accessible controls, interactions, and resulting UI changes.

**Detailed explanation**

A test should normally find elements by accessible role, label, or visible text. This encourages accessible markup and avoids coupling the test to internal state names or component implementation.

For example, test that clicking “Save” displays a success message rather than inspecting a private state variable called `isSaved`.

**Example using a Testing Library-style API**

```jsx
render(<LikeButton />);

await user.click(
  screen.getByRole("button", { name: "Like" })
);

expect(
  screen.getByRole("button", { name: "Liked" })
).toBeInTheDocument();
```

The test expresses a user action and checks the visible result.

### Q2. What is the difference between unit and integration testing in React?

**Short answer:** A unit test checks a small unit in isolation. An integration test checks multiple components or dependencies working together.

**Detailed explanation**

A unit test might verify a pure formatting function or a small component. An integration test might render a form, enter values, submit it, mock the network boundary, and verify the success or validation message.

Both are useful. A large suite of isolated tests can miss wiring problems between components, while only end-to-end tests can make failures slow and difficult to diagnose.

### Q3. Why should tests use user interactions instead of directly changing component state?

**Short answer:** User interactions exercise the public behavior of the component and avoid relying on internal implementation details.

**Detailed explanation**

A user cannot call a component's internal state setter. They click buttons, type into fields, and follow links. Testing through these actions verifies that event handlers, accessibility, and rendering work together.

**Example**

```jsx
render(<SearchBox />);

await user.type(
  screen.getByRole("textbox", { name: /search employees/i }),
  "Asha"
);

expect(screen.getByText("Asha")).toBeInTheDocument();
```

The test interacts through the textbox instead of reaching into component state.

### Q4. How do you test asynchronous UI?

**Short answer:** Trigger the action and wait for the expected UI to appear using asynchronous query utilities. Avoid arbitrary sleep calls.

**Detailed explanation**

Network requests, timers, and deferred UI updates do not necessarily finish immediately. A test should wait for a meaningful condition, such as a result appearing or a loading indicator disappearing.

**Example**

```jsx
render(<EmployeeList />);

expect(screen.getByText(/loading employees/i)).toBeInTheDocument();

expect(
  await screen.findByText("Asha")
).toBeInTheDocument();
```

The asynchronous query waits for the expected element within its configured timeout. A fixed `setTimeout` delay would make the test slower and more prone to flakiness.

### Q5. How do you test a component that calls an API?

**Short answer:** Mock the network boundary and verify the component's loading, success, empty, and error behavior.

**Detailed explanation**

The test should not depend on a real backend or unstable network. Mock the request or use a network interception tool so the component receives predictable responses. Test both successful and unsuccessful paths.

Avoid mocking every internal function in the component. Mocking too deep into the implementation can make tests pass even when the user-visible behavior is broken.

**Example scenario**

For an employee list:
1. Return a delayed success response and verify the loading state.
2. Return two employees and verify both appear.
3. Return an empty array and verify the empty-state message.
4. Return a server error and verify an error message and retry action.

### Q6. What is snapshot testing? What are its limitations?

**Short answer:** Snapshot testing serializes rendered output and compares it with a previously stored snapshot.

**Detailed explanation**

Snapshots can detect broad unexpected output changes, but large snapshots are difficult to review and can be updated mechanically without understanding the change. They do not prove that a user can interact with the component correctly.

Use focused assertions for important behavior. A snapshot can be supplementary, not the only test for a complex component.

### Q7. What makes React tests flaky?

**Short answer:** Common causes include unawaited asynchronous work, arbitrary timeouts, shared mutable state, test-order dependencies, and assertions tied to implementation details.

**Detailed explanation**

A test that passes only when another test runs first is not isolated. A test that sleeps for a fixed duration may fail on a slower machine. A test that asserts immediately after an async action may race with the UI update.

Keep tests independent, await user actions and asynchronous results, reset mocks between tests, and assert on stable user-visible behavior.

### Q8. What accessibility checks should be included in component tests?

**Short answer:** Verify accessible names, roles, labels, keyboard interactions, focus behavior, and meaningful announcements for important asynchronous changes.

**Detailed explanation**

A button should have an accessible name. Form controls should have labels. Dialogs should manage focus appropriately. Errors should be communicated in a way assistive technologies can discover.

Automated accessibility checks can catch common issues, but they do not replace manual keyboard navigation and testing with assistive technology.

### Q9. What is the difference between mocking and stubbing?

**Short answer:** A stub provides a controlled response or behavior. A mock can also record interactions so a test can verify that a dependency was called in a particular way.

**Detailed explanation**

For a React component, a stubbed API response might return a fixed employee list. A mock may let the test assert that submitting a form called the API with the expected payload. Prefer asserting externally meaningful behavior and avoid over-specifying implementation details.

### Q10. How would you test a form with validation?

**Short answer:** Test the empty or invalid submission, field-level validation messages, valid input, pending submission, server validation failure, and successful submission.

**Detailed explanation**

A form's important behavior is more than whether the submit handler was called. Users need clear feedback and must be able to correct invalid values. Test keyboard submission and accessible labels as well as mouse interaction.

## Quick revision

- Test observable behavior rather than private state.
- Prefer accessible roles and labels when querying elements.
- Wait for asynchronous UI rather than sleeping.
- Cover loading, success, empty, and failure states.
- Keep mocks at clear boundaries and tests independent.
- Combine component tests with integration and end-to-end coverage for critical flows.
