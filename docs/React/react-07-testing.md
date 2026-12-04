# React Testing — Interview Q&A

### Q1. What should a React component test verify?

**Answer:** Verify observable behavior: what users see and can do. Prefer assertions on accessible roles, labels, text, and interactions rather than internal state or implementation details.

### Q2. Unit vs integration testing for React?

**Answer:** A unit test isolates a small piece of logic or component. An integration test verifies multiple components and dependencies working together, such as a form interacting with validation and a mocked API.

### Q3. Why test through user interactions?

**Answer:** It exercises the same public behavior users rely on and avoids coupling tests to component internals. It also catches issues that direct state manipulation can miss.

### Q4. How do you test asynchronous UI?

**Answer:** Trigger the interaction, then wait for the expected UI state using async query utilities. Avoid arbitrary sleeps because they make tests slow and flaky.

### Q5. How do you test API-dependent components?

**Answer:** Mock the network boundary, return success and failure responses, and assert loading, success, empty, and error states. Keep the mock close to the transport boundary rather than mocking every component detail.

### Q6. What is snapshot testing?

**Answer:** It records a serialized output and compares later output against it. Snapshots can detect broad changes but are not a substitute for meaningful assertions about behavior.

### Q7. What makes a React test flaky?

**Answer:** Common causes include unawaited async work, arbitrary timeouts, shared mutable state, dependence on test order, and assertions tied to implementation details.

### Q8. What accessibility checks belong in component tests?

**Answer:** Check accessible names, roles, labels, keyboard interactions, focus behavior, and error announcements where relevant. Automated checks help, but do not replace manual keyboard and assistive-technology testing.
