# React Routing and Navigation — Interview Q&A

> Routing is commonly provided by a routing library. This article focuses on the React application concepts; it does not prescribe a specific router package.

### Q1. What is client-side routing?

**Answer:** It changes the visible page based on the URL without requesting a completely new HTML document for every navigation. The router coordinates URL changes and the component tree.

### Q2. What is the difference between a route and a link?

**Answer:** A route maps a URL pattern to UI or route behavior. A link represents a navigable destination and should preserve browser behaviors such as opening in a new tab when appropriate.

### Q3. What are nested routes?

**Answer:** Nested routes model parent-child page structure. A parent layout can render shared navigation and an outlet or placeholder for the active child route.

### Q4. How do route parameters differ from query parameters?

**Answer:** Route parameters are part of the path and commonly identify a resource, such as `/users/42`. Query parameters follow `?` and commonly represent optional filters, sorting, or pagination.

### Q5. How should navigation state be preserved?

**Answer:** Put shareable state in the URL when practical, such as search terms, filters, and page numbers. Keep transient UI state local when it does not need to survive reloads or be shared.

### Q6. How do you protect a route that requires authentication?

**Answer:** Check the user's authentication/authorization state before showing protected UI and redirect or render an access-denied state as appropriate. Client-side checks improve UX, but the server must enforce authorization for every protected operation.

### Q7. How do you handle a not-found route?

**Answer:** Add a catch-all route that renders a clear 404 page and provides a path back to a valid area. Avoid silently redirecting every unknown URL to the home page if it hides broken links.

### Q8. What should you consider when implementing route-based code splitting?

**Answer:** Split large route areas where it improves initial loading, show an appropriate loading fallback, handle chunk-load failures, and avoid creating excessive tiny chunks that add network overhead.
