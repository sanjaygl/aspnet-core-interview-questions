# React Rendering and Performance — Interview Q&A

### Q1. What causes a component to render?

**Answer:** Common causes include its state changing, its parent rendering, or a context value it consumes changing. A render means React calls component code to calculate the next UI; it does not necessarily mean the DOM changes.

### Q2. Does a parent render always mean every child updates the DOM?

**Answer:** No. Children may be rendered again as React evaluates the tree, but React can determine that the committed DOM does not need changes. Memoization can also skip some component renders when its comparison says props are unchanged.

### Q3. What is `React.memo`?

**Answer:** It memoizes a component based on its props, using shallow comparison by default. It can help when a component often receives the same props and rendering is expensive, but it adds comparison cost and does not block updates from the component's own state or consumed context.

### Q4. How do you avoid unnecessary re-renders?

**Answer:** Keep state close to where it is used, avoid unnecessary context-wide updates, use stable keys, split large components where it improves ownership, and profile before adding memoization.

### Q5. What is code splitting?

**Answer:** Splitting an application into smaller chunks that can be loaded when needed. Dynamic imports and `React.lazy` can defer loading a component until it is required.

### Q6. What is Suspense?

**Answer:** Suspense lets a component tree show a fallback while a supported child is not ready, such as a lazily loaded component. It is a coordination mechanism; it does not automatically make every data-fetching promise suspend.

### Q7. What is an error boundary?

**Answer:** A component boundary that catches errors thrown while rendering its descendant tree and displays fallback UI. Traditional error boundaries do not catch errors in event handlers or arbitrary asynchronous callbacks; handle those through their own error paths.

### Q8. Why are stable keys important for performance and correctness?

**Answer:** Stable keys let React preserve the identity of list items across changes. Unstable keys can cause unnecessary remounts, lost input state, or state being associated with the wrong item.

### Q9. How would you investigate a slow React screen?

**Answer:** Reproduce the issue, profile renders and commit time, inspect expensive calculations and large lists, check network and layout costs, then make one targeted change and measure again. Do not assume every extra render is a performance bug.

### Q10. What is virtualization?

**Answer:** Rendering only the visible portion of a large list instead of mounting every row. It reduces DOM and rendering work, but requires attention to row sizing, keyboard navigation, accessibility, and scroll behavior.
